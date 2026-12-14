# rtovar-aios · tu sistema operativo de IA

Una carpeta donde tu agente de IA sabe quién eres, recuerda lo que importa y sabe hacer lo que le enseñes. Funciona con [OpenCode](https://opencode.ai) (gratis, de código abierto), Codex y Claude Code.

> **¿Ya usas Claude Code, Codex u otro agente?** No necesitas clonar esta plantilla. Crea una carpeta vacía y, dentro de ella, instala [rtovardev/skills](https://github.com/rtovardev/skills) con `npx skills@latest add rtovardev/skills`. Abre ahí tu agente y escribe `/setup-aios` (en Codex, `$setup-aios`): te entrevista y arma tu sistema a tu medida. Esta plantilla es la del taller, lista para empezar con OpenCode gratis.

## Qué es un sistema operativo de IA

Un chat empieza de cero cada vez. Este sistema acumula, en tres capas de texto plano:

| Capa | Dónde vive | Qué hace |
|---|---|---|
| Contexto | `AGENTS.md` | Quién eres, qué estudias y cómo quieres que trabaje. El agente lo lee siempre. |
| Memoria | `memory/` | Lo que sobrevive al cerrar la ventana: una wiki con un índice. |
| Capacidades | `.agents/skills/` | Tareas que le enseñaste una vez y repite igual. Ver [SKILLS.md](SKILLS.md). |

Y se conecta a tus apps (calendario, correo, GitHub) a través de un gateway de herramientas, [Composio](https://composio.dev).

Todo es texto: lo lees, lo editas y te lo llevas. Ninguna herramienta es dueña de tu sistema.

## Empezar en 10 minutos

### 1. Instala OpenCode

Usa la versión 1 (1.19.3). La versión 2 cambió la configuración y todavía no se instala con gestores de paquetes en Windows.

```bash
# macOS o Linux
curl -fsSL https://opencode.ai/install | bash

# Windows (PowerShell, con Node.js instalado)
npm i -g opencode-ai@1.19.3
```

Comprueba con `opencode --version`. OpenCode trae modelos gratuitos que no piden cuenta ni tarjeta; la plantilla ya elige uno en `opencode.json`. Los modelos gratuitos cambian: si el agente da error o no responde, escribe `/models` y elige otro que diga «free».

### 2. Clona la plantilla

En GitHub también puedes usar **Use this template** y crear tu copia en un repo privado.

```bash
git clone https://github.com/rtovardev/rtovar-aios.git mi-sistema
cd mi-sistema
opencode
```

Sin git: botón verde **Code → Download ZIP**, descomprime y abre OpenCode dentro de la carpeta. Lo importante es abrir el agente **dentro** de la carpeta: ahí ve todo.

### 3. Deja que te entreviste

```
/conoceme
```

Una pregunta a la vez. Al terminar, `AGENTS.md` tiene tus datos, hay una carpeta por materia y tu memoria tiene su primera página.

### 4. Conecta tus apps (opcional)

```
/conectar
```

Te guía paso a paso para conectar tu calendario, correo o GitHub a través de Composio.

## Siguiente nivel: instala skills reales

Esta plantilla trae solo 3 skills base para arrancar (`conoceme`, `guardar-en-memoria` y `conectar`), sin copias desactualizadas de terceros. Cuando quieras ampliar lo que hace tu agente, instala skills mantenidas directamente desde sus repositorios:

```bash
# Productividad más allá del código (align, /finish, recap-session, /tend-skills)
npx skills@latest add rtovardev/skills

# Si programas: código, pruebas y arquitectura
npx skills@latest add mattpocock/skills
```

Ver [SKILLS.md](SKILLS.md) para el detalle de las skills incluidas y las recomendadas. Si buscas los materiales de los talleres, están en [rtovardev/talleres](https://github.com/rtovardev/talleres).

### Para que crezca contigo

- **Hoy:** mete material tuyo (los PDF de una materia en `universidad/`). Un sistema vacío es una carpeta bonita.
- **Esta semana:** úsalo para una entrega real y pídele «guarda esto en memoria» cuando salga una decisión o dato que importe conservar.
- **Cuando quieras más capacidades:** instala las skills que uses de `rtovardev/skills` o `mattpocock/skills`.

## Seguridad

- Los permisos de `opencode.json` piden tu aprobación antes de editar archivos, correr comandos o usar herramientas externas. No abras OpenCode con `--yolo`.
- Antes de aprobar una acción externa, lee su nombre. Si dice SEND, CREATE, UPDATE o DELETE, piénsalo dos veces.
- Tu clave de Composio va en una variable de entorno (`COMPOSIO_CONSUMER_KEY`), nunca en un archivo del repo.
- Si vas a subir tu sistema a GitHub, hazlo en un repo **privado**: tu memoria es tuya.

## Otros harnesses

| Harness | Contexto | Skills | Comandos |
|---|---|---|---|
| OpenCode 1 | `AGENTS.md` + `memory/index.md` (por `opencode.json`) | `.agents/skills/` | `.opencode/commands/` (`/conoceme`, `/conectar`) |
| Codex | `AGENTS.md` | `.agents/skills/` | `$conoceme` o `/skills` |
| Claude Code | `CLAUDE.md` → `@AGENTS.md` | `.claude/skills/` (enlace a `.agents/skills/`) | `/conoceme` |

En Windows, git puede clonar el enlace `.claude/skills` como un archivo de texto. Solo afecta a Claude Code: copia la carpeta `.agents/skills` a `.claude/skills`.

## Estructura

```
mi-sistema/
├── AGENTS.md            contexto que el agente lee siempre
├── CLAUDE.md            puente para Claude Code
├── opencode.json        modelo, permisos y Composio
├── SKILLS.md            catálogo de skills
├── memory/              index.md + wiki/
├── universidad/         una carpeta por materia
├── proyectos/           uno por carpeta, con NOTAS.md
├── entregables/         lo terminado
├── .agents/skills/      las 3 skills base
└── .opencode/commands/  los /comandos de OpenCode
```

## Dudas y comentarios

Es un proyecto abierto y lo mantengo yo. Si algo no te funciona o tienes una idea, [abre un issue](https://github.com/rtovardev/rtovar-aios/issues). Quita antes tus datos privados: los issues son públicos. Cada cambio que proponga la comunidad lo reviso y lo fusiono a mano.

## Licencia

MIT.
