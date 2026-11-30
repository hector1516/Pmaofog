---
name: Pro Max Agent Orchestrator for OpenCode Go
description: Use first for multi-agent, parallel, multi-model, cross-repo, ECCSA, Obsidian context, skills inventory, app inventory, or when a task needs 3, 4, or 10 AIs at once.
metadata:
  opencode/autoinvoke: true
---

# Pro Max Agent Orchestrator for OpenCode Go

Orchestrate several different AI models in parallel without losing context, repo
safety, or documentation. This skill is a router and a contract, not a coding
skill. It decides **how many agents** to use, **which model** gets each role,
**what context** every agent receives, and **what must be written to Obsidian**
before the task can close.

## Core principle

> Context before agents. Evidence before edits. Obsidian before "done".

The orchestrator never starts a panel from a hunch. It loads the vault, the skill
inventory and the app inventory first. It then chooses one of three tiers:

| Tier | When | Agents | Writers |
|---|---|---:|---:|
| **Fix** | One repo, one small behavior, no migration, no contract change | **3** | 1 |
| **Common** | One repo, several files or two layers, feature, normal UI, tests | **4** | 1–2 |
| **Complex** | 2+ repos, SQL migration, CI/Docker/Arcane, security, visual UI, contract change, high risk | **10** | max 3 |

If the tier is ambiguous, move up. Never move down when two repos are involved.

## Non-negotiable gates

### 1. Context Gate — Obsidian first

Read and summarize, in this order:

1. `_orchestrator/_CLAUDE.md`
2. `_orchestrator/REGLAS_ORQUESTADOR.md`
3. `_orchestrator/INVENTARIO_GLOBAL.md`
4. `_orchestrator/inventarios/proyectos.md`
5. `_orchestrator/inventarios/tecnologias.md`
6. `_orchestrator/agentes/instrucciones_desarrollo.md`
7. `_orchestrator/agentes/instrucciones_revision.md`
8. `_orchestrator/agentes/protocolos.md`
9. `_orchestrator/proyectos/<app>.md`
10. `AGENTS.md` of every repo in scope

Build one **Context Pack** and share that with every agent. Do not make each
agent re-read the whole vault.

If a project has no ficha, create a minimal context note before dispatching.
For ECCSA work, a missing vault is a stop condition, not a warning.

### 2. Skill Gate — inventory before implementation

Read:

- `C:\Users\ECCSAia\.config\opencode\SKILLS.md`
- `skills-lock.json` in the workspace root
- the installed skill directories, when the task needs a specific capability

Produce a skill map:

| Need | Existing skill | Load? |
|---|---|---|
| UI/UX | `impeccable`, `frontend-design`, `apple-design` | yes |
| Debugging | `systematic-debugging` | yes |
| Tests | `test-driven-development` | yes |
| Verification | `verification-before-completion` | yes |
| Parallel work | `dispatching-parallel-agents` | yes |
| Vault context | `obsidian-find`, `obsidian-world` | yes |
| Multi-file isolation | `using-git-worktrees` | when needed |

Do not create a new skill when an existing one covers the need. Do not skip a
skill because the model "already knows" the concept.

### 3. App Gate — repo card before edits

For every repo in scope, confirm:

- branch that deploys
- GHCR package and container name
- host port and health endpoint
- shared database and migration rules
- test and build commands
- forbidden operations from `AGENTS.md` and `ReglasUpdate<App>.md`

Do not edit a repo until its repo card is complete.

### 4. Writeback Gate — no silent work

The task is **not done** until Obsidian is updated and read back. See
`references/obsidian-writeback.md`.

## Tier 1 — Fix (3 agents)

Use when one repo and one small behavior are involved.

| Role | Default model | Responsibility |
|---|---|---|
| Coordinator | `opencode-go/qwen4-max` | Context Pack, dispatch, integration, vault writeback |
| Implementer | `opencode-go/deepseek-v4.1-flash` | Minimal fix, local tests |
| Verifier | `opencode-go/claude-haiku-5-5` | Independent test/build review |

The verifier does not edit code. The coordinator does not edit code unless the
implementer is blocked and the user approves.

## Tier 2 — Common (4 agents)

Use when one repo has several files or two layers.

| Role | Default model | Responsibility |
|---|---|---|
| Coordinator | `opencode-go/qwen4-max` | Context, dispatch, integration, writeback |
| Main implementer | `opencode-go/kimi-k2.7-code` | Primary code path |
| Specialist | `opencode-go/deepseek-v4-pro` | Backend/SQL, infra, or UI second layer |
| Verifier | `opencode-go/claude-haiku-5-5` | Tests, build, regression review |

For a Svelte-only feature, the specialist may be a visual reviewer. For a
backend-only feature, the specialist may be the SQL/API reviewer.

## Tier 3 — Complex (10 agents)

Minimum 10 agents. Seven are read-only; at most three write.

| # | Role | Default model | Writes |
|---|---|---|---|
| 1 | Coordinator | `opencode-go/qwen4-max` | no |
| 2 | Obsidian context | `opencode-go/deepseek-v4.1-flash` | no |
| 3 | Skills and standards | `opencode-go/claude-haiku-5-5` | no |
| 4 | Frontend scout | `opencode-go/glm-5.3-flash` | no |
| 5 | Backend/SQL scout | `opencode-go/deepseek-v4-pro` | no |
| 6 | Infra/CI scout | `opencode-go/qwen3.8-max` | no |
| 7 | Frontend implementer | `opencode-go/kimi-k2.7-code` | yes, one repo/worktree |
| 8 | Backend implementer | `opencode-go/deepseek-v4.1-flash` | yes, one repo/worktree |
| 9 | Visual verifier | `opencode-go/gemini-4-argon` | no |
| 10 | Test/security verifier | `opencode-go/grok-4.7` | no |
| 11 | Obsidian documenter | `opencode-go/claude-haiku-5-5` | vault only |

The 11th is optional; the coordinator may document instead. If the provider
rate-limits and fewer than 10 agents start, report it and retry. Do not silently
drop to a smaller panel.

## Dispatch protocol

1. Build the Context Pack with `templates/context-pack.md`.
2. Write one self-contained brief per agent with `templates/agent-brief.md`.
3. Launch the whole tier in one message. Use the `subagent` tool and pass the
   exact model id, for example `model: "opencode-go/deepseek-v4.1-flash"`.
4. Enforce writer limits:
   - Fix: 1 writer.
   - Common: 1–2 writers.
   - Complex: max 3 writers; one per repo.
   - Two writers on the same repo use separate worktrees.
5. Every agent returns `templates/agent-report.md`.
6. The coordinator integrates, reviews conflicts and runs the final verification.
7. The coordinator writes Obsidian once, then reads it back.

## Agent brief contract

Each brief must include:

- Task and acceptance criteria
- Repo path, branch, and files in scope
- Context Pack (or the exact path to it)
- Read-only or write permission
- Forbidden actions
- Test/build command
- Expected output format

Never give an agent "the whole conversation". Give it the smallest complete
packet it needs.

## Integration rules

- One writer per repo; no parallel edits in the same file.
- Scouts are read-only.
- Verifiers are independent from implementers.
- No agent commits or pushes; the coordinator does, after integration.
- No agent touches `contras.txt`, credentials, or secrets.
- No `docker pull`, `docker run/rm/restart/cp`, or `docker compose up` against
  an Arcane-owned container.
- If an agent finds the issue is already fixed, it stops and reports evidence.
  It does not invent a change.

## Verification before close

At minimum:

1. Reproduce the problem or confirm the baseline.
2. Run the repo's real test/build command.
3. Review the diff and file scope.
4. For UI, check the actual screen at the target viewport.
5. For security-sensitive work, get an independent verifier.
6. Confirm no unrelated files changed.

If any check is unavailable, state it. Never report an unrun check as passed.

## Obsidian writeback

The coordinator (or the dedicated documenter) updates:

- `_orchestrator/bitacora/cambios.md`
- `_orchestrator/bitacora/decisiones.md` when a decision was made
- `_orchestrator/proyectos/<app>.md`
- `_orchestrator/notas/diario/YYYY-MM-DD.md`
- `_orchestrator/inventarios/proyectos.md` only when the project inventory changed
- `_orchestrator/INVENTARIO_GLOBAL.md` only when infrastructure changed
- `_orchestrator/index.md` only when a new note was created

Use `templates/vault-entry.md`. Include date, repos, models, agents, files,
tests, commit, risks, and unresolved items. Never include secrets.

Read the note back after writing. If the writeback fails, the task is **partial**.

## Failure handling

- Agent fails: retry once with a narrower brief.
- Still fails: report the failure and continue with the remaining agents; mark
  the result partial.
- Provider rate limit: stagger retries; tell the user; do not reduce the
  required count silently.
- Conflicting edits: stop, isolate in worktrees, and let the coordinator choose.
- Missing context: stop before dispatching.

## Anti-patterns

- Ten agents editing the same repo at once.
- Ten agents with the same model and no distinct role.
- Skipping the vault because "the task is small".
- Letting the implementer verify its own work.
- Writing "done" before tests and Obsidian writeback.
- Using premium vision models when there is no image/video/PDF.
- Copying secrets or credentials into a note or agent brief.
- Parallelizing dependent steps just to hit an agent count.

## Quick reference

```text
FIX      = 3 agents  = coordinator + implementer + verifier
COMMON   = 4 agents  = coordinator + implementer + specialist + verifier
COMPLEX  = 10 agents = 7 read-only + 3 writers
```

See:

- `references/context-gates.md`
- `references/model-roster.md`
- `references/recipes.md`
- `references/obsidian-writeback.md`
- `references/baseline-test.md`
- `templates/context-pack.md`
- `templates/agent-brief.md`
- `templates/agent-report.md`
- `templates/vault-entry.md`
