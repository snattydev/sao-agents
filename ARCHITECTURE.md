# SAO Agents — Architecture

> The architecture has evolved as I've learned. What follows is the current design thinking, with ~~strikethrough~~ marking concepts that have shifted along the way. This repo documents the journey, not a fixed destination.

---

## Design Philosophy

Each agent is a **profile** — an independent identity with its own personality (`SOUL.md`), tool access, and memory. Profiles are the unit of deployment: create one per agent, configure its tools, and let its personality drive the interaction.

The design evolves on three axes:
- **Isolation** — from full native access (single-user) to containerized (production)
- **Model assignment** — from multi-model routing per agent to a simpler unified provider
- **Roster size** — from 12 agents to a smaller active set and back as needs change

---

## Current Architecture

```
┌─────────────────────────────────────────────┐
│                 User                         │
│        (Terminal / Telegram)                 │
└──────────────────┬──────────────────────────┘
                   │
            ┌──────▼──────┐
            │   Shinon    │
            │ (Orchestr.) │
            └──────┬──────┘
                   │
          ┌────────┼────────┐
          │        │        │
    ┌─────▼──┐ ┌──▼───┐ ┌──▼────┐ ┌──▼────┐
    │ Asuna  │ │Eugeo │ │Leafa  │ │Silica │
    │(Organ.)│ │(Study)│ │(Content)│ │(Finance)│
    └────────┘ └──────┘ └───────┘ └───────┘
         design roster also includes Kirito, Alice, Lisbeth, Argo, Yui, Yuna, Agil…
```

### Profiles

Each agent is a standalone profile. Shinon (the default profile) serves as the host and orchestrator — the entry point for the user and the coordinator of the ecosystem. Other agents are independent profiles that can be interacted with directly or through delegation.

### Gateways

Agents can be reached through messaging gateways. Each gateway-connected agent has its own bot identity and can hold independent conversations. Currently Telegram is the active gateway; other platforms follow the same pattern.

### Storage

Each profile has its own isolated storage for sessions, memories, and configuration. ~~Some agents were designed to run in containers with mounted vaults~~ — the container pattern represents the production ideal but isn't currently in use for daily operation.

---

## Architecture Evolution

The architecture has gone through several phases as I've learned what works:

| Phase | Model Strategy | Roster | Isolation |
|:------|:--------------|:-------|:----------|
| **Initial** | ~~Multi-model routing per agent (GO + ZEN + FreeLLMAPI)~~ | Full 12-agent roster | ~~Containerized~~ |
| **Consolidation** | ~~Unified ZEN-only provider~~ | Reduced to 3-4 active | Native profiles |
| **Delegation** | ~~Full agent per role~~ → one core that dispatches scoped subagents | 1 live core + specialists on demand | Native profiles |
| **Current** | One host + `model_map` routes across three lineages, deterministic work moved to `no-agent` crons | 1 core, 4 specialists on demand, 7 blueprints | Native (single-user); containers documented as the production ideal |

Key shifts:
- ~~Complex per-agent model routing was replaced by a simpler unified provider strategy~~ — reduced cognitive overhead and maintenance
- ~~The roster was slimmed down as I learned which agents actually added value vs. which were overkill~~
- ~~Every domain role needs its own always-on agent~~ — most of that work is a scoped task for a subagent, not a second personality
- Containerization remains the aspirational deployment model for production use, but native profiles work well for a single-user setup

---

## Multi-lineage delegation (`model_map`)

The current host does not spawn a second full agent for every task. It runs **one live core** and delegates scoped work to subagents whose model is chosen by route. The `advanced-delegation` plugin provides a `model_map` backend with seven routes across three model lineages:

| Route | Reasoning | What it is for |
|-------|-----------|----------------|
| `scout` | low | Read-only recon at volume: map files, symbols, call flow. Edits nothing. |
| `worker` | medium | One coherent change inside an explicit file scope. Default route. |
| `verifier` | low | Runs the exact commands it is given; reports exit codes and raw output. |
| `bug-researcher` | high | Reproduces first, then root-causes a defect. Returns evidence, never a fix. |
| `security-audit` | high | Adversarial read-only audit: trust boundaries, secrets, injection, authz. |
| `review-lite` | medium | Cheap routine diff review: naming, dead code, missing tests. |
| `reviewer` | high | Independent review of a critical diff, on a lineage different from the writer. |

The point of separate lineages is **lineage separation, not model worship**. If the writer is DeepSeek, the auditor is GLM and the reviewer is Qwen. A single model reviewing its own output has blind spots that a second model may not share.

```
host (default)
   |
   +-- model_map --> scout / worker / verifier      (fast tier)
   +-- model_map --> bug-researcher / security-audit (audit tier)
   +-- model_map --> review-lite / reviewer          (independent tier)
```

Each subagent receives a structured brief (`ROLE`, `GOAL`, `DONE WHEN`, `SCOPE`, `INPUTS`, `CONSTRAINTS`, `REPORT`, `STOP IF`) and returns a structured report (`STATUS`, `DID`, `RESULT`, `CHANGED`, `EVIDENCE`, `COVERAGE`, `NOT DONE`, `NEEDS`). The brief/report contract is what keeps delegation from becoming a vague chat between agents.

A sanitized reference `config.yaml` with the full route table lives in [`examples/config.yaml`](examples/config.yaml).

---

## Deterministic crons (`no-agent` mode)

Not every scheduled task deserves an LLM turn. Hermes can run a cron job in `no-agent` mode: it executes a script and delivers stdout, with no model in the loop. In the author's setup that covers session summaries, vault reindexing, and periodic health checks — work that is deterministic and would only burn tokens if an agent narrated it.

The scheduler state lives in `~/.hermes/cron/jobs.json`. A job can be toggled between `no-agent` and agent mode, and `hermes cron doctor` reports broken jobs.

---

## What the host actually is

`default` is not a privileged "boss agent" — it is the profile the gateway serves. It handles ordinary work inline and escalates only when a task benefits from a fresh context, a narrower scope, or a different model lineage. The host's own personality lives in [`examples/SOUL.shinon-live.md`](examples/SOUL.shinon-live.md).

Four specialist profiles (**Asuna**, **Eugeo**, **Leafa**, **Silica**) exist as complete `SOUL.md` + `config.yaml` pairs but are not part of the always-on core. They are created with `hermes profile create <name>` when a dedicated lane is wanted, which keeps the gateway lean. The remaining personas in this repo are drop-in blueprints only.

---

## Container Vision (Production Ideal)

For a production or multi-user deployment, each agent would run in its own container:

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  Agent A     │  │  Agent B     │  │  Agent C     │
│ ┌──────────┐ │  │ ┌──────────┐ │  │ ┌──────────┐ │
│ │ SOUL.md  │ │  │ │ SOUL.md  │ │  │ │ SOUL.md  │ │
│ │ Config   │ │  │ │ Config   │ │  │ │ Config   │ │
│ │ Sessions │ │  │ │ Sessions │ │  │ │ Sessions │ │
│ │ Tools    │ │  │ │ Tools    │ │  │ │ Tools    │ │
│ └──────────┘ │  │ └──────────┘ │  │ └──────────┘ │
└──────────────┘  └──────────────┘  └──────────────┘
```

Each container has:
- Its own filesystem (scoped to what the agent needs)
- Limited network access (based on role — web agents browse, finance agents don't)
- Dedicated credentials (bot tokens, API keys)
- Independent session and memory storage

This pattern keeps agents isolated: if one is compromised or malfunctions, the others aren't affected. In my current single-user setup, this level of isolation isn't necessary — agents run directly on my workstation.

---

## SOUL.md Engine

The `SOUL.md` file is the heart of each agent. It defines:

1. **Canon personality** — character traits from the SAO Fandom wiki
2. **Communication style** — tone, dialect, catchphrases, speaking patterns
3. **Role boundaries** — what the agent does and doesn't handle
4. **Relationship dynamics** — how it interacts with other agents
5. **Domain** — the area it specializes in

The runtime reads `SOUL.md` at session start and uses it as the system prompt. This makes personality both portable (copy the file, get the same agent) and iterable (edit the file, change the behavior).

---

## Principles

1. **Canon personality** — drawn from the SAO Fandom wiki, not Wikipedia
2. **Tool restriction narrativa** — toolsets reflect the fictional role
3. **Consistent voice** — all agents in this roster use Argentine voseo
4. **SOUL.md as source of truth** — personality, instructions, relationships all live in one file
5. **Evolution over rigidity** — the architecture has changed multiple times and will keep changing. That's by design.


---

## Japanese experiment

Nucleus agents ship optional `SOUL.ja.md` files: same role boundaries, Japanese as primary working language. This is a **personality locale**, not a second architecture. EN/ES remain the documentation languages until a dedicated JP doc pass exists.
