# Per-agent deep dives

Deeper notes for the personas the author actually wired up. Each file covers identity, model/resource settings where relevant, a sanitized `SOUL.md`, config excerpts, chat examples, and how the role evolved.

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

The `SOUL.md` blocks in these files are **sanitized copies**, not byte-identical dumps of a live configuration: personal names, local paths, and academic-document references are generalized. Five personas derive from profiles that actually exist on the author's machine (`shinon`, `asuna`, `eugeo`, `leafa`, `silica`); the rest are hand-written blueprints that were never deployed as standalone profiles.

Where a persona was retired into a delegation route (Kirito → `worker`/`scout`, Yui → `reviewer`/`security-audit`), the note explains that mapping instead of pretending the profile still runs.
