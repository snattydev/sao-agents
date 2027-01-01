# Per-agent deep dives

Deeper notes for current profiles, retired profiles, and design blueprints. Each file covers identity, model/resource settings where relevant, a `SOUL.md` block, config excerpts, chat examples, and how the role evolved.

The model and provider names in these notes and the [example config](../examples/config.yaml) reflect a snapshot of the author's runtime. The adapters are provider-agnostic, so you can use models your runtime supports.

These are **notes**, not installers. For copy-ready personalities use [`profiles/`](../profiles/). For the install paths use [`SETUP.md`](../SETUP.md).

| Agent | Note | Role |
|-------|------|------|
| Shinon | [shinon.md](agents/shinon.md) | Live host & orchestrator |
| Asuna | [asuna.md](agents/asuna.md) | Organization (on demand) |
| Eugeo | [eugeo.md](agents/eugeo.md) | Study & research (on demand) |
| Leafa | [leafa.md](agents/leafa.md) | Content & creativity (on demand) |
| Silica | [silica.md](agents/silica.md) | Finance tracking (on demand) |
| Kirito | [kirito.md](agents/kirito.md) | Engineering blueprint → inline + `model_map` |
| Yui | [yui.md](agents/yui.md) | Review & QA blueprint → `model_map` routes |
| Alice | [alice.md](agents/alice.md) | Social & community blueprint |
| Lisbeth | [lisbeth.md](agents/lisbeth.md) | Tooling & DevOps blueprint |
| Argo | [argo.md](agents/argo.md) | Travel & research blueprint |
| Yuna | [yuna.md](agents/yuna.md) | Music & playlists blueprint |
| Agil | [agil.md](agents/agil.md) | Fitness & health blueprint |
| Klein | [klein.md](agents/klein.md) | Mobile relay concept (deferred) |

## A note on provenance

Five `SOUL.md` blocks are **sanitized copies** of the author's current profiles (`shinon`, `asuna`, `eugeo`, `leafa`, `silica`). Personal names, local paths, and academic-document references are generalized. The remaining blocks are hand-written blueprints.

Kirito and Yui both ran as standalone profiles before retirement. Shinon now handles engineering inline with routes such as `worker` and `scout`. Yui's review work moved to routes such as `reviewer` and `security-audit`.
