# SAO Agents — Roadmap

> Living document. ~~Strikethrough~~ = direction changed as I learned.

## Phase 1: Foundation
- [x] Profile-based architecture (containers remain production ideal)
- [x] SOUL.md for the design roster
- [x] Gateways for profiles that need them (author setup)
- [x] Public docs pass (disclaimer, EN/ES, sanitized setup)

## Phase 2: Showcase clarity
- [x] Nucleus vs full roster made explicit in README
- [x] Richer public SOULs (vault lore + sanitized role packs)
- [x] Experimental `SOUL.ja.md` for nucleus five (personality locale)
- [x] SETUP paths A/B/C
- [x] Sanitized reference `config.yaml` and the live host SOUL in `examples/`
- [x] Per-agent deep dives in `docs/agents/`
- [x] Bilingual root docs with parity (EN/ES)
- [x] [Hermes-specific command cheatsheet](docs/hermes-cheatsheet.md) (optional, runtime-agnostic core preserved)
- [ ] Short sanitized demo GIF / screenshots

## Phase 3: Consolidation (what actually runs)
- [x] Single live core instead of one agent per domain
- [x] `advanced-delegation` `model_map` with 7 routes across 3 model lineages
- [x] Lineage separation — writer, auditor, and reviewer on different models
- [x] Deterministic work moved to `no-agent` crons (no LLM turn burned on shell work)
- [x] Specialist profiles kept as `SOUL.md` + `config.yaml` pairs, created only when a lane is needed
- [x] Smart approvals, checkpoints, context compression, skill curation, `codegraph` MCP
- [x] ~~Twelve always-on agent daemons~~ — replaced by one core + routes + on-demand specialists

## Phase 4: i18n depth
- [ ] JP README skeleton if souls prove useful in real chats
- [ ] Expand JP souls beyond nucleus **after** smoke tests
- [ ] Keep EN/ES parity on root docs

## Phase 5: Content (after repo story)
- [ ] Video series outlines with content owner (Leafa lane in author fleet)
- [ ] Teaser + install walkthrough filmed from a **clean demo tree** (no home doxxing)

## Phase 6: Stretch
- [ ] ~~VPS required for availability~~ → local always-on can be enough single-user
- [ ] Klein relay / multi-host — only if a real second device story appears
- [ ] Container isolation as default for any multi-user fork

## What I keep learning
- Personality files beat model brand loyalty for "this feels like someone"
- Roster completeness is a design artifact; runtime completeness is optional
- Most "agents" are really a scoped task — a subagent route is cheaper than a second personality
- Public docs must lag private ops on purpose (sanitize down, never dump live)

> **Note on local layout:** the author parks the on-demand specialist profiles outside the always-served profile directory. That is a personal operational choice and is deliberately not published here — this repository ships personas, never a directory layout.
