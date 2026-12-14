# Skills

Cada skill es una carpeta en `.agents/skills/` con un `SKILL.md`. El agente lee la `description` de cada una y decide cuál usar; no hace falta nombrarlas. Las que tienen comando también se pueden llamar con `/nombre`.

## Skills incluidas

Esta plantilla trae solo las 3 skills base para configurar el sistema, guardar memoria y conectar tus apps:

| Skill | Para qué | Pídela con |
|---|---|---|
| `conoceme` | Te entrevista y deja `AGENTS.md`, carpetas y memoria configurados. | `/conoceme`, «empecemos», «entrevístame» |
| `guardar-en-memoria` | Escribe una página de memoria y la enlaza en el índice. | «guarda esto en memoria», «acuérdate de esto» |
| `conectar` | Conecta tus apps (Calendar, Gmail, GitHub…) por Composio, paso a paso. | `/conectar`, «conecta mi calendario» |

## Para instalar después

Cuando quieras añadir capacidades reales sin arrastrar copias desactualizadas, instala directamente desde los repositorios originales. **Antes de instalar una skill ajena, léela: es texto que tu agente va a obedecer.**

### 1. Productividad más allá del código — [rtovardev/skills](https://github.com/rtovardev/skills)

Skills para acordar trabajo, cerrarlo, recapitular sesiones y documentar lo que vale la pena, y para mantener limpios tu memoria y tu set de skills (`align`, `/finish`, `recap-session`, `document-work`, `/tend-aios`, `/tend-skills`):

```bash
npx skills@latest add rtovardev/skills
```

### 2. Código y arquitectura — [mattpocock/skills](https://github.com/mattpocock/skills)

Si programas, skills para planificar, modelar dominio, investigar y desarrollar software:

```bash
npx skills@latest add mattpocock/skills
```

Puedes instalar una sola skill pasando `--skill <nombre>`, por ejemplo:

```bash
npx skills@latest add rtovardev/skills --skill align
```
