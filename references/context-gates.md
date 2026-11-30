# Context Gates

The orchestrator must pass these gates before any agent is dispatched. A missing
gate is a stop condition, not a warning.

## Default paths

These defaults target the ECCSA workspace. Change them when the skill is used
elsewhere.

| Thing | Default |
|---|---|
| Apps root | `D:\OpenCodeProyects\ECCSAWebApps` |
| Obsidian vault | `D:\OpenCodeProyects\ECCSAWebApps\_orquestador` |
| Skills catalog | `C:\Users\ECCSAia\.config\opencode\SKILLS.md` |
| Skills lock | `D:\OpenCodeProyects\ECCSAWebApps\skills-lock.json` |
| Global skills | `C:\Users\ECCSAia\.config\opencode\skills` |
| Compatibility skills | `C:\Users\ECCSAia\.claude\skills`, `C:\Users\ECCSAia\.agents\skills` |

## Gate 1 — Obsidian context

Read, in order:

1. `_orquestador/_CLAUDE.md`
2. `_orquestador/REGLAS_ORQUESTADOR.md`
3. `_orquestador/INVENTARIO_GLOBAL.md`
4. `_orquestador/inventarios/proyectos.md`
5. `_orquestador/inventarios/tecnologias.md`
6. `_orquestador/inventarios/software_instalado.md` when tooling matters
7. `_orquestador/agentes/instrucciones_desarrollo.md`
8. `_orquestador/agentes/instrucciones_revision.md`
9. `_orquestador/agentes/protocolos.md`
10. `_orquestador/proyectos/<app>.md` for every app in scope
11. `AGENTS.md` in the root of every repo in scope

The `_CLAUDE.md` manual is the source of truth for vault behavior. It requires
self-contained notes and says to read live state before acting.

### Context Pack output

Fill `templates/context-pack.md`. It must contain:

- task and success criteria
- tier and why
- repos and branches
- apps, packages, containers, ports, health endpoints
- shared databases and migration rules
- test/build commands
- standards and restrictions
- known risks and recent changes
- exact files/notes read
- unresolved context

Every agent receives this pack. Do not paste the whole vault into a prompt.

## Gate 2 — Skill inventory

Read the catalog and the lock file. Then map the task to existing skills.

Minimum mapping:

| Task signal | Skills to load |
|---|---|
| UI, layout, visual polish | `impeccable`, `frontend-design`, `apple-design` |
| Bug, failure, unexpected behavior | `systematic-debugging` |
| New behavior or bugfix | `test-driven-development` |
| Before claiming completion | `verification-before-completion` |
| Reviewing a diff | `requesting-code-review`, `receiving-code-review` |
| Multi-agent decomposition | `dispatching-parallel-agents` |
| Isolated branch work | `using-git-worktrees` |
| Vault search / context | `obsidian-find`, `obsidian-world` |
| Vault writeback | `obsidian-log`, `obsidian-decide`, `obsidian-project` |
| Codebase understanding | `codebase-map` |
| OpenCode configuration | `opencode` |

Rules:

- Load a skill before applying its technique.
- Do not create a duplicate skill.
- Record which skills were loaded in the Context Pack.
- If a skill is missing, name the gap; do not pretend it was used.

## Gate 3 — App inventory

For every repo, fill this card:

```text
Repo:
Path:
Deploy branch:
GHCR package:
Container:
Host port -> container port:
Health endpoint:
Database:
Migrations:
Test command:
Build command:
Generated files (do not edit by hand):
Deployment restrictions:
```

Sources:

- `AGENTS.md` at the workspace root
- `INVENTARIO.md`
- `_orquestador/INVENTARIO_GLOBAL.md`
- `_orquestador/inventarios/proyectos.md`
- `_orquestador/proyectos/<app>.md`
- `ReglasUpdate<App>.md`
- repo `AGENTS.md`

Never assume a branch, package name or port. The app inventory has historical
entries; verify the live branch with `git` before editing.

## Gate 4 — Writeback readiness

Before dispatch, decide who writes Obsidian:

- Fix: coordinator.
- Common: coordinator.
- Complex: coordinator or dedicated documenter.
- Subagents never write the vault.

The writeback targets are defined in `references/obsidian-writeback.md`.

## Missing-context rules

| Missing | Action |
|---|---|
| Vault absent | Stop for ECCSA work |
| Project ficha absent | Create minimal ficha first; do not parallelize |
| Skills catalog absent | Stop; the orchestrator cannot route safely |
| App inventory absent | Stop; create repo card first |
| Branch unclear | Stop; verify origin and deployed branch |
| Tests unknown | Record as unknown; verify manually or add tests |

## Context Pack checklist

- [ ] All vault files read
- [ ] Project ficha read
- [ ] Repo `AGENTS.md` read
- [ ] Skills catalog and lock read
- [ ] Relevant skills loaded
- [ ] Repo card complete
- [ ] Tier chosen
- [ ] Agent count and models chosen
- [ ] Writer limit chosen
- [ ] Writeback owner chosen
- [ ] Unknowns listed
