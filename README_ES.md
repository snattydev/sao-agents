# SAO Agents

[English](README.md) / [Español](README_ES.md)

> **Proyecto personal de aprendizaje** — personalidad de agentes de IA + orquestación multi-agente.
> Acá conviven dos cosas: los **packs portables de personalidad** (`profiles/`) y las **notas de arquitectura** de la flota de la que salieron (`docs/`).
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
| **Packs de SOUL** portables que podés meter en Hermes (o cualquier runtime con system prompt) | Un producto multi-tenant hosteado |
| Notas de arquitectura de una flota real de un solo usuario | Una promesa de que los 12 agentes corren siempre |
| Docs EN + ES + **SOULs JP experimentales** para el núcleo de cinco | Ops JP verificadas en producción |
| Material de estudio sobre *personalidad > modelo fijo* | Lock-in a una marca de LLM |

## Dos capas

El repo separa lo **portable** de lo **operativo**:

| Capa | Ruta | Qué responde |
|------|------|--------------|
| **Packs** | [`profiles/<agente>/SOUL.md`](profiles/) | "Dame esta personalidad." Copiar y pegar, agnóstico del runtime. |
| **Arquitectura** | [`docs/`](docs/) | "¿Cómo corría esto en la práctica?" Forma de la config, delegación, crons, el SOUL del host. |

Si solo querés que los agentes hablen en personaje, quedate en `profiles/`. Si querés saber cómo estaba cableada la flota, leé `docs/`.

## Empezá acá (núcleo run-first)

Si solo vas a instalar unos pocos agentes, arrancá por estos cinco — el **núcleo de identidad** que el autor usa a diario:

| | Agente | Rol | SOUL |
|--|--------|-----|------|
| 1 | **Shinon** | Host y orquestadora | [`profiles/shinon/SOUL.md`](profiles/shinon/SOUL.md) · [JP](profiles/shinon/SOUL.ja.md) |
| 2 | **Asuna** | Organización / orden del conocimiento | [`profiles/asuna/SOUL.md`](profiles/asuna/SOUL.md) · [JP](profiles/asuna/SOUL.ja.md) |
| 3 | **Eugeo** | Compañero de estudio e investigación | [`profiles/eugeo/SOUL.md`](profiles/eugeo/SOUL.md) · [JP](profiles/eugeo/SOUL.ja.md) |
| 4 | **Leafa** | Contenido y creatividad | [`profiles/leafa/SOUL.md`](profiles/leafa/SOUL.md) · [JP](profiles/leafa/SOUL.ja.md) |
| 5 | **Silica** | Finanzas (registrar, no operar) | [`profiles/silica/SOUL.md`](profiles/silica/SOUL.md) · [JP](profiles/silica/SOUL.ja.md) |

Los archivos japoneses son **traducciones experimentales de personalidad** (para que el agente *hable* japonés). Todavía no son una superficie de producto localizada.

## Roster de diseño completo

La tabla más amplia es la **party conceptual** — SOULs útiles incluso si nunca corrés todos los perfiles:

| | Agente | Rol | Pista de cómputo | Estado en el runtime |
|--|--------|-----|------------------|----------------------|
| | Shinon | Host y orquestadora | Liviano | Activa (`default`) |
| | Asuna | Organización | Liviano | A demanda |
| | Eugeo | Estudio | Liviano + visión | A demanda |
| | Leafa | Contenido | Liviano | A demanda |
| | Silica | Datos de finanzas | Liviano | A demanda |
| | Kirito | Ingeniería | Pesado | Inline + rutas `model_map` |
| | Yui | Review y QA | Análisis pesado | Rutas `model_map` |
| | Alice | Social / comunidad | Liviano | Blueprint |
| | Lisbeth | Tooling | Liviano–medio | Blueprint |
| | Argo | Viajes e investigación | Liviano | Blueprint |
| | Yuna | Música | Liviano | Blueprint |
| | Agil | Hábitos de fitness | Liviano | Blueprint |

"Estado en el runtime" describe el setup del autor, no un requisito. En tu fork cada fila es simplemente un SOUL que podés cargar.

Mirá [`AGENTS.md`](AGENTS.md) para los resúmenes de personalidad y [`profiles/*/SOUL.md`](profiles/) para los packs completos. Las notas por agente (extractos de config, ejemplos de chat, evolución) viven en [`docs/agents/`](docs/agents/).

> **Nota de seguridad:** El setup del autor es **de un solo usuario** — los agentes corren en una estación personal con herramientas amplias. Para multi-usuario o producción, conviene aislar en contenedores, acotar credenciales y usar filesystems de mínimo privilegio. Ver [`ARCHITECTURE.md`](ARCHITECTURE.md).

## Stack (referencia del autor)

| Pieza | Elección |
|-------|----------|
| Runtime | Perfiles nativos de [Hermes Agent](https://hermes-agent.nousresearch.com) (otros runtimes sirven si aceptan un system prompt) |
| Unidad de diseño | Un perfil por agente + `SOUL.md` |
| Mensajería | Gateways opcionales (Telegram, etc.) |
| Modelos | **Cambiá libre** — este repo es sobre personalidad y arquitectura, no sobre un provider fijo |
| Delegación | `advanced-delegation` `model_map`, 7 rutas en 3 linajes de modelos |

## Inicio rápido

1. Instalá o abrí un runtime de agentes (Hermes es lo recomendado para la historia de perfiles; cualquier agente con system prompt sirve).
2. Elegí un SOUL del núcleo — empezá por Shinon.
3. Creá un perfil con nombre; pegá o montá `SOUL.md` como personalidad / system prompt.
4. Conectá herramientas acordes al rol (mirá las "suggested tools" de cada SOUL).
5. Probá la voz. Iterá el SOUL — ese archivo *es* el producto.
6. Opcional: sumá un segundo especialista (Asuna o Eugeo) y practicá los handoffs.

Caminos detallados: [`SETUP.md`](SETUP.md).

### Experimento japonés

```text
profiles/<agente>/SOUL.ja.md   # solo el núcleo de cinco por ahora
```

Cargá `SOUL.ja.md` en vez de `SOUL.md` cuando quieras que el agente opere principalmente en japonés. Vas a tener que ajustar el balance keigo / casual a tu gusto.

## Comunicación entre agentes (panorama)

- El usuario le habla al **host** (Shinon) o abre un especialista directamente.
- El host rutea el trabajo de dominio al soul que corresponde.
- Los especialistas mantienen su propia memoria y sesión, salvo que cablees storage compartido.
- Mantené atribuidos los mensajes entre agentes (quién habla) para que la identidad no se colapse en "el usuario".

Cuando el host delega a un subagente, la ruta decide qué modelo responde — escritor, auditor y reviewer están a propósito en linajes distintos para que los puntos ciegos de un modelo no revisen su propio trabajo. Ver [`ARCHITECTURE.md`](ARCHITECTURE.md).

Acá no se documentan interioridades privadas de operación, a propósito.

## Mapa de docs

| Archivo | Qué |
|---------|-----|
| [`SETUP.md`](SETUP.md) | Paths de instalación A/B/C + seguridad |
| [Comandos de Hermes (EN)](docs/hermes-cheatsheet.md) | Guía opcional de perfiles, delegación y mensajería |
| [`AGENTS.md`](AGENTS.md) | Resúmenes del roster |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Evolución del diseño + modelo de delegación |
| [`ROADMAP.md`](ROADMAP.md) | Roadmap vivo |
| [`docs/agents/`](docs/agents/) | Notas profundas por agente + extractos de config |
| [`examples/`](examples/) | `config.yaml` de referencia sanitizado y el SOUL del host |
| `profiles/*/SOUL.md` | Personalidades listas para copiar |
| `profiles/*/SOUL.ja.md` | Experimento JP (núcleo) |

## Roadmap

Ver [`ROADMAP.md`](ROADMAP.md). Corto: SOULs públicos más ricos, install más claro, i18n cuidadoso — videos y demos después de que el repo cuente bien la historia.

---

> 私が後ろにいる — 君は落ちない.
