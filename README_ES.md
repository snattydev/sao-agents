# SAO Agents

[English](README.md) / [Español](README_ES.md)

> **Proyecto personal de aprendizaje** — personalidad de agentes de IA + orquestación multi-agente.
> Puede haber un proyecto integrador público más adelante; este repo es el pack de personalidades + notas de arquitectura.
>
> **Copyright** — *Sword Art Online* es propiedad de Reki Kawahara, A-1 Pictures y Aniplex.
> Fan-made, no comercial. No afiliado ni respaldado por los titulares.

![status](https://img.shields.io/badge/status-showcase-7ED3C1?style=flat-square)
![platform](https://img.shields.io/badge/platform-Hermes%20profiles%20%2B%20any%20runtime-31748f?style=flat-square)
![i18n](https://img.shields.io/badge/i18n-EN%20%7C%20ES%20%7C%20JP%20experimental-blue?style=flat-square)

> Ecosistema de **agentes con personalidad**, inspirado en *Sword Art Online*.
> Cada agente vive en un `SOUL.md` — personalidad como configuración: rol, voz, límites, dominio.

## Qué es esto

| Es | No es |
|----|-------|
| Packs **SOUL** portables para Hermes (o cualquier runtime con system prompt) | Producto multi-tenant hosteado |
| Notas de arquitectura de una flota real mono-usuario | Promesa de que los 12 corren siempre |
| Docs EN + ES + **SOULs JP experimentales** del núcleo | Producto JP completo verificado |
| Material para *personalidad > pin de modelo* | Lock-in a un proveedor de LLM |

## Empezá acá (núcleo run-first)

Si solo instalás unos pocos, estos cinco son el **núcleo de identidad** del setup del autor:

| | Agente | Rol | SOUL |
|--|--------|-----|------|
| 1 | **Shinon** | Host y orquestadora | [`profiles/shinon/SOUL.md`](profiles/shinon/SOUL.md) · [JP](profiles/shinon/SOUL.ja.md) |
| 2 | **Asuna** | Organización / orden del conocimiento | [`profiles/asuna/SOUL.md`](profiles/asuna/SOUL.md) · [JP](profiles/asuna/SOUL.ja.md) |
| 3 | **Eugeo** | Study buddy | [`profiles/eugeo/SOUL.md`](profiles/eugeo/SOUL.md) · [JP](profiles/eugeo/SOUL.ja.md) |
| 4 | **Leafa** | Contenido y creatividad | [`profiles/leafa/SOUL.md`](profiles/leafa/SOUL.md) · [JP](profiles/leafa/SOUL.ja.md) |
| 5 | **Silica** | Finanzas (registrar, no operar compras) | [`profiles/silica/SOUL.md`](profiles/silica/SOUL.md) · [JP](profiles/silica/SOUL.ja.md) |

Los archivos japoneses son **traducciones experimentales de personalidad** (para que el agente *hable* en japonés). Todavía no son una superficie de producto localizada completa.

## Roster de diseño completo

La tabla ancha es la **party conceptual** — SOULs útiles aunque no corras todos:

| | Agente | Rol | Compute |
|--|--------|-----|---------|
| | Shinon | Host y orquestación | Liviano |
| | Kirito | Ingeniería | Pesado |
| | Asuna | Organización | Liviano |
| | Eugeo | Estudio | Liviano + visión |
| | Leafa | Contenido | Liviano |
| | Alice | Social / comunidad | Liviano |
| | Lisbeth | Tooling | Liviano–medio |
| | Silica | Datos financieros | Liviano |
| | Argo | Viajes e investigación | Liviano |
| | Yui | Review y QA | Análisis pesado |
| | Yuna | Música | Liviano |
| | Agil | Hábitos / salud (tono coach) | Liviano |

Ver [`AGENTS.md`](AGENTS.md) y [`profiles/*/SOUL.md`](profiles/).

> **Nota de seguridad:** el setup del autor es **mono-usuario** — agentes en workstation personal con tools amplias. En multi-usuario o producción: contenedores, credenciales acotadas, least privilege. Ver [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Stack de referencia

| Pieza | Elección |
|-------|----------|
| Runtime | [Hermes Agent](https://hermes-agent.nousresearch.com) (u otro con system prompt) |
| Unidad de diseño | Un profile por agente + `SOUL.md` |
| Mensajería | Gateways opcionales |
| Modelos | **Cambiá libremente** — el repo es personalidad/arquitectura, no un pin de vendor |

## Quick start

1. Runtime de agentes (Hermes recomendado para la historia de profiles).
2. Elegí un SOUL del núcleo — empezá por Shinon.
3. Creá un profile; montá o pegá `SOUL.md` como personalidad / system prompt.
4. Tools según el rol (cada SOUL sugiere un set).
5. Smoke-test de voz. Iterá el SOUL — ese archivo *es* el producto.
6. Opcional: sumá un especialista (Asuna o Eugeo) y practicá handoffs.

Detalle: [`SETUP.md`](SETUP.md).

### Experimento japonés

```text
profiles/<agente>/SOUL.ja.md   # solo núcleo por ahora
```

Cargá `SOUL.ja.md` cuando quieras que el agente opere principalmente en japonés. Esperá tunear keigo / casual vos.

## Comunicación entre agentes (alto nivel)

- El usuario habla con el **host** (Shinon) o abre un especialista directo.
- El host rutea por dominio.
- Cada especialista tiene sesión/memoria propia salvo que compartas storage.
- Mensajes cross-agent con atribución (quién habla) para no colapsar identidad en "el usuario".

No documentamos internals privados de ops a propósito.

## Mapa de docs

| Archivo | Qué |
|---------|-----|
| [`SETUP.md`](SETUP.md) | Paths A/B/C + seguridad |
| [`AGENTS.md`](AGENTS.md) | Resúmenes del roster |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Evolución de diseño |
| [`ROADMAP.md`](ROADMAP.md) | Roadmap vivo |
| `profiles/*/SOUL.md` | Personalidades listadas para copiar |
| `profiles/*/SOUL.ja.md` | Experimento JP (núcleo) |

## Roadmap

Ver [`ROADMAP.md`](ROADMAP.md). Corto: SOULs públicos más ricos, install claro, i18n cuidadoso — videos después de que el repo cuente bien la historia.

---

> 私が後ろにいる — 君は落ちない.
