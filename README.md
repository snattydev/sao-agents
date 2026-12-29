# SAO Agents

[English](README.md) / [Español](README_ES.md)

> **Personal learning project** — AI agent personality + multi-agent orchestration.
> Two things live here: **portable personality packs** (`profiles/`) and the **architecture notes** for the fleet they came from (`docs/`).
>
> **Copyright** — *Sword Art Online* is property of Reki Kawahara, A-1 Pictures, and Aniplex.
> Fan-made, non-commercial learning exercise. Not affiliated with or endorsed by the copyright holders.

![status](https://img.shields.io/badge/status-showcase-7ED3C1?style=flat-square)
![platform](https://img.shields.io/badge/platform-Hermes%20profiles%20%2B%20any%20runtime-31748f?style=flat-square)
![i18n](https://img.shields.io/badge/i18n-EN%20%7C%20ES%20%7C%20JP%20experimental-blue?style=flat-square)

> An ecosystem of **AI agents with personality**, inspired by *Sword Art Online*.
> Each agent is shaped by a `SOUL.md` — personality-as-config: role, voice, boundaries, domain.

## What this repo is

| Is | Is not |
|----|--------|
| Portable **SOUL** packs you can drop into Hermes (or any runtime with a system prompt) | A hosted multi-tenant product |
| Architecture notes from a real single-user fleet | A promise that all 12 agents are always running |
| EN docs + ES docs + **experimental JP souls** for the core five | Verified production JP ops |
| Teaching material for *personality > model pin* | Vendor lock-in to one LLM brand |

## Two layers

The repo separates the **portable** from the **operational**:

| Layer | Path | What it answers |
|-------|------|-----------------|
| **Packs** | [`profiles/<agent>/SOUL.md`](profiles/) | "Give me this personality." Copy-paste, runtime-agnostic. |
| **Architecture** | [`docs/`](docs/) | "How did this actually run?" Config shapes, delegation, crons, the live host's own SOUL. |

If you only want agents to talk in character, stay in `profiles/`. If you want to know how the fleet was wired, read `docs/`.

## Start here (run-first nucleus)

If you only install a few agents, start with these five — the **identity nucleus** used daily in the author's setup:

| | Agent | Role | SOUL |
|--|-------|------|------|
| 1 | **Shinon** | Host & orchestrator | [`profiles/shinon/SOUL.md`](profiles/shinon/SOUL.md) · [JP](profiles/shinon/SOUL.ja.md) |
| 2 | **Asuna** | Organization / knowledge order | [`profiles/asuna/SOUL.md`](profiles/asuna/SOUL.md) · [JP](profiles/asuna/SOUL.ja.md) |
| 3 | **Eugeo** | Study & research buddy | [`profiles/eugeo/SOUL.md`](profiles/eugeo/SOUL.md) · [JP](profiles/eugeo/SOUL.ja.md) |
| 4 | **Leafa** | Content & creativity | [`profiles/leafa/SOUL.md`](profiles/leafa/SOUL.md) · [JP](profiles/leafa/SOUL.ja.md) |
| 5 | **Silica** | Finance tracking (record, don't transact) | [`profiles/silica/SOUL.md`](profiles/silica/SOUL.md) · [JP](profiles/silica/SOUL.ja.md) |

Japanese files are **experimental personality translations** (so the agent *speaks* Japanese). They are not a full localized product surface yet.

## Full design roster

The wider table is the **conceptual party** — useful SOULs even if you never run every profile:

| | Agent | Role | Compute hint | Runtime status |
|--|-------|------|--------------|----------------|
| | Shinon | Host & orchestrator | Lightweight | Live (`default`) |
| | Asuna | Organization | Lightweight | On demand |
| | Eugeo | Study | Lightweight + vision | On demand |
| | Leafa | Content | Lightweight | On demand |
| | Silica | Finance data | Lightweight | On demand |
| | Kirito | Engineering | Heavy | Inline + `model_map` routes |
| | Yui | Review & QA | Heavy analysis | `model_map` routes |
| | Alice | Social / community | Lightweight | Blueprint |
| | Lisbeth | Tooling | Lightweight–medium | Blueprint |
| | Argo | Travel & research | Lightweight | Blueprint |
| | Yuna | Music | Lightweight | Blueprint |
| | Agil | Fitness habits | Lightweight | Blueprint |

"Runtime status" describes the author's own setup, not a requirement. In your fork every row is simply a SOUL you can load.

See [`AGENTS.md`](AGENTS.md) for personality summaries and [`profiles/*/SOUL.md`](profiles/) for the full packs. Deeper per-agent notes (config excerpts, chat examples, evolution) live in [`docs/agents/`](docs/agents/).

> **Security note:** The author's setup is **single-user** — agents run on a personal workstation with broad tools. For multi-user or production, prefer container isolation, scoped credentials, and least-privilege filesystems. See [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Stack (author's reference)

| Piece | Choice |
|-------|--------|
| Runtime | [Hermes Agent](https://hermes-agent.nousresearch.com) native profiles (other runtimes work if they accept a system prompt) |
| Design unit | One profile per agent + `SOUL.md` |
| Messaging | Optional gateways (Telegram, etc.) |
| Models | **Swap freely** — this repo is about personality/architecture, not a pinned provider |
| Delegation | `advanced-delegation` `model_map`, 7 routes across 3 model lineages |

## Quick start

1. Install / open an agent runtime (Hermes recommended for the profile story; any system-prompt agent works).
2. Pick a nucleus SOUL — start with Shinon.
3. Create a named profile; paste or mount `SOUL.md` as the personality / system prompt.
4. Attach tools that match the role (see each SOUL's suggested tools).
5. Smoke-test voice. Iterate the SOUL — that file *is* the product.
6. Optional: add a second specialist (Asuna or Eugeo) and practice handoffs.

Detailed paths: [`SETUP.md`](SETUP.md).

### Japanese experiment

```text
profiles/<agent>/SOUL.ja.md   # core five only for now
```

Load `SOUL.ja.md` instead of `SOUL.md` when you want the agent to operate primarily in Japanese. Expect to tune keigo / casual balance yourself.

## Agent communication (high level)

- User talks to the **host** (Shinon) or opens a specialist directly.
- Host routes domain work to the matching soul.
- Specialists keep their own memory/session unless you wire shared storage.
- Keep cross-agent messages attributed (who is speaking) so identity does not collapse into "the user".

When the host delegates to a subagent, the route decides which model answers — writer, auditor, and reviewer deliberately sit on different lineages so a single model's blind spots don't review its own work. See [`ARCHITECTURE.md`](ARCHITECTURE.md).

No private ops internals are documented here on purpose.

## Docs map

| File | What |
|------|------|
| [`SETUP.md`](SETUP.md) | Install paths A/B/C + security |
| [Hermes command cheatsheet](docs/hermes-cheatsheet.md) | Optional profile, delegation and gateway commands |
| [`AGENTS.md`](AGENTS.md) | Roster summaries |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Design evolution + delegation model |
| [`ROADMAP.md`](ROADMAP.md) | Living roadmap |
| [`docs/agents/`](docs/agents/) | Per-agent deep dives + config excerpts |
| [`examples/`](examples/) | Sanitized reference `config.yaml` and the live host SOUL |
| `profiles/*/SOUL.md` | Copy-ready personalities |
| `profiles/*/SOUL.ja.md` | JP experiment (nucleus) |

## Roadmap

See [`ROADMAP.md`](ROADMAP.md). Short version: richer public souls, clearer install story, careful i18n — videos and demos come after the repo story is solid.

---

> 私が後ろにいる — 君は落ちない.
