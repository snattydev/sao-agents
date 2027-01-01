# SAO Agents — Setup

Portable guide. Hermes is the reference runtime; any agent stack that accepts a system prompt / personality file works.

## Prerequisites

- An **agent runtime** (e.g. [Hermes Agent](https://hermes-agent.nousresearch.com))
- An **LLM provider** API (or local model)
- Optional: messaging gateway (Telegram, Discord, …)
- Optional: separate working directory per agent if you want isolation without containers

## Path A — one host agent (recommended first hour)

Goal: Shinon-quality host with a rich `SOUL.md`.

1. Install and log into your runtime.
2. Create a profile named e.g. `shinon` (or use the default profile as host).
3. Copy [`profiles/shinon/SOUL.md`](profiles/shinon/SOUL.md) into the profile's personality / system prompt slot.
   - Japanese experiment: use [`profiles/shinon/SOUL.ja.md`](profiles/shinon/SOUL.ja.md) instead.
4. Enable tools close to the SOUL suggestions (web, files, terminal if you trust the host, memory if available).
5. Start a chat. Ask something practical ("summarize this folder policy", "route a study question").
6. Edit the SOUL when the voice drifts — that iteration *is* the workflow.

**Done means:** the agent answers in-character, respects boundaries in the SOUL, and does not need a specific vendor model to "be Shinon".

## Path B — mini roster (weekend)

Goal: host + 1–2 specialists.

| Profile | SOUL | Why |
|---------|------|-----|
| Host | `shinon` | Entry + routing |
| Org | `asuna` | Notes / structure |
| Study | `eugeo` | Learning lane |
| Content | `leafa` | Scripts / ideas |
| Finance | `silica` | Tracking only |

Practice:
1. User asks the host.
2. Host either does the work or clearly hands off ("this is Eugeo's lane").
3. Specialist answers with its own voice.
4. Keep secrets and money data out of public logs.

If your runtime supports agent-to-agent messages, always **attribute the sender** so the specialist does not think the human typed the handoff.

## Path C — full design roster (advanced)

All packs under `profiles/` are valid personalities. You do **not** need twelve processes.

Suggestions:
- Run nucleus daily; keep the rest as libraries you spin up when a domain appears.
- Match tools to fiction (finance agent should not get reckless production deploy keys).
- Prefer containers / separate OS users when trust levels differ.

## Path D — reference Hermes core (author's setup)

Paths A/B/C are runtime-agnostic. This path recreates the author's actual core on Hermes Agent.

```bash
# 1. Inspect the sanitized reference config and the live host SOUL
cat examples/config.yaml
cat examples/SOUL.shinon-live.md

# 2. Install the host personality
cp examples/SOUL.shinon-live.md ~/.hermes/SOUL.md

# 3. Merge examples/config.yaml into ~/.hermes/config.yaml
#    (or cherry-pick the sections you want: model, delegation, approvals, plugins, mcp_servers)
#    Review and adapt `approvals` and `browser` before running Hermes on your host.
$EDITOR ~/.hermes/config.yaml

# 4. Multi-lineage delegation is configured under delegation.backends.model_map
hermes delegation config --show

# 5. Scheduled work: most jobs run in no-agent mode (script + stdout, no LLM turn)
hermes cron list
```

What the reference config sets up:

| Section | Why it is there |
|---------|-----------------|
| `model` | One provider/model baseline instead of per-agent pinning |
| `browser` | `allow_private_urls`, `auto_local_for_private_urls`, and `use_real_profile` all default to `false` in the example. |
| `delegation.backends.model_map` | The 7 subagent routes across three model lineages |
| `approvals` | Smart mode with explicit deny patterns for piping `curl` or `wget` to a shell. Separate `cron_mode`, `single_query_mode`, and `unattended_mode` settings are all set to `deny`. |
| `checkpoints` + `compression` | Automatic snapshots and context hygiene |
| `plugins` | `advanced-delegation`, `agent-importers`, `herdr-agent-state`, `rtk-rewrite` |
| `mcp_servers` | Enables the `codegraph` MCP server with `codegraph serve --mcp`. |
| `auxiliary` | Dedicated lightweight models for vision, triage, titles, review |

When merging, keep all three browser settings off unless you explicitly opt in for trusted local use. Private URLs can give the browser access to your internal network. Using your real profile can expose logged-in sessions.

Nothing in that file contains keys, tokens, chat IDs, or personal absolute paths — secrets live exclusively in `~/.hermes/.env`, and directory paths are generic `~`-relative examples.

### Adding a specialist on demand

[`examples/config.yaml`](examples/config.yaml) is the only full reference config. The specialist notes in [`docs/agents/`](docs/agents/) contain excerpts. Adapt and merge the relevant excerpt, including its tool restrictions, into each specialist's `config.yaml` before restarting the gateway.

```bash
hermes profile create asuna
# paste the SOUL.md from docs/agents/asuna.md into ~/.hermes/profiles/asuna/SOUL.md
# Merge the config excerpt from the same note into the profile
$EDITOR ~/.hermes/profiles/asuna/config.yaml
hermes gateway restart
```

Profiles under `~/.hermes/profiles/` are served by the multiplexed gateway. Leave a profile out of that directory and it will not listen in the background.

---

## Runtime-agnostic mapping

| This repo | Typical runtime concept |
|-----------|-------------------------|
| `profiles/<name>/SOUL.md` | System prompt / custom instructions / "soul" |
| Compute hint | Model tier you choose |
| Suggested tools | Tool allowlist / MCP / skills |
| Relationships | Fiction for multi-agent tone — optional wiring |

## SOUL.md shape

Public souls aim for:

1. Identity (name, role, compute hint, tools)
2. Canon personality (fandom-rooted)
3. Communication style
4. Domain
5. Boundaries
6. Relationships
7. How to use

They intentionally omit: home paths, API keys, private cron, gateway tokens, live allowlists.

## Japanese souls (`SOUL.ja.md`)

- Present for the **nucleus five** only (for now).
- Purpose: run the *same role* with Japanese as the primary working language.
- Still experimental — expect to adjust politeness level (です/ます vs casual) for your taste.
- EN/ES docs remain the install surface; JP is personality locale, not a second product yet.

## Security box

**Single-user (like the author):**
- Broad tools on a personal machine can be fine if you are the only operator.
- Still: keys in env files, never in SOULs; gateways with dedicated bot tokens.

**Multi-user / production ideal:**
- One container (or VM/user) per trust domain
- Least-privilege filesystem mounts
- No shared write to secrets stores
- Finance / browser / terminal split by role
- Audit logs for external actions

## Tips

- One sharp agent beats ten empty costumes.
- Personality differentiates more than swapping the model every hour.
- Document architecture changes; they will happen.
- When publishing your own fork: sanitize paths, tokens, and private schedules before `git push`.

## Verify

- [ ] Profile loads the intended SOUL text
- [ ] Voice matches for 5–10 turns
- [ ] Boundaries hold when you poke them ("delete my vault", "buy this", "post as me")
- [ ] Specialist handoff keeps identities distinct
- [ ] No secrets committed next to SOULs
