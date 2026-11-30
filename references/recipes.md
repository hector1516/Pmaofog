# Recipes

## Fix — 3 agents

**Use when:** one repo, one small behavior, no migration, no contract change.

| Role | Model | Permission |
|---|---|---|
| Coordinator | `opencode-go/qwen4-max` | context, integration, writeback |
| Implementer | `opencode-go/deepseek-v4.1-flash` | write, one repo |
| Verifier | `opencode-go/claude-haiku-5-5` | read-only |

Flow:

1. Coordinator builds the Context Pack.
2. Implementer reproduces the issue and applies the smallest fix.
3. Verifier runs the real tests/build and reviews the diff.
4. Coordinator integrates and writes Obsidian.
5. If the issue is already fixed, stop and document the evidence.

Example real task: Field toast positioning. The baseline test already showed why
the Repo Gate matters: the toast component was mounted in `fcfd38d`, and the
residual issue was a CSS position, not the missing component.

## Common — 4 agents

**Use when:** one repo, several files or two layers, feature or normal UI.

| Role | Model | Permission |
|---|---|---|
| Coordinator | `opencode-go/qwen4-max` | context, integration, writeback |
| Main implementer | `opencode-go/kimi-k2.7-code` | write, primary path |
| Specialist | `opencode-go/deepseek-v4-pro` | read-only or separate worktree |
| Verifier | `opencode-go/claude-haiku-5-5` | read-only |

Examples:

- Svelte page + FastAPI endpoint.
- UI change + accessibility review.
- SQL query + API response shape.
- Worker change + tests.

The specialist should not edit the same files as the main implementer. If both
must write, use separate worktrees and let the coordinator merge.

## Complex — 10 agents

**Use when:** 2+ repos, SQL migration, CI/Docker/Arcane, security, visual UI,
contract change, or high risk.

### Read-only (7)

1. Coordinator — `qwen4-max`
2. Obsidian context — `deepseek-v4.1-flash`
3. Skills and standards — `claude-haiku-5-5`
4. Frontend scout — `glm-5.3-flash`
5. Backend/SQL scout — `deepseek-v4-pro`
6. Infra/CI scout — `qwen3.8-max`
9. Visual verifier — `gemini-4-argon` (only if visual input exists)
10. Test/security verifier — `grok-4.7`

### Writers (max 3)

7. Frontend implementer — `kimi-k2.7-code`
8. Backend implementer — `deepseek-v4.1-flash`
11. Documenter — `claude-haiku-5-5` (optional; vault only)

If there is no frontend, replace slot 7 with a second backend specialist or a
migration reviewer. If there is no backend, replace slot 8 with a test author.
The count stays at 10; the roles adapt.

## UI recipe

Use when screenshots, responsive behavior, PWA or accessibility matter.

| Role | Model |
|---|---|
| Coordinator | `qwen4-max` |
| Frontend implementer | `kimi-k2.7-code` |
| Visual verifier | `gemini-4-argon` |
| Accessibility verifier | `grok-4.7` |

Rules:

- Check the real viewport, not only the code.
- Capture before/after when possible.
- Check iPhone/PWA safe areas when the app is mobile.
- Do not edit generated CSS (`app.css` in Field/Admon/Mailbox/Dashboard) by hand.
- Send the generated-CSS rule in the brief.

## Backend/SQL recipe

| Role | Model |
|---|---|
| Coordinator | `qwen4-max` |
| Implementer | `deepseek-v4.1-flash` |
| SQL/API reviewer | `deepseek-v4-pro` |
| Verifier | `claude-haiku-5-5` |

Rules:

- Read the schema and current query before changing it.
- Check SQL Server 2014 limitations.
- Test against `ECCSA_Admon_Pruebas` first when a migration is involved.
- Never expose credentials.
- Record the migration and rollback in the vault.

## Infra/CI recipe

| Role | Model |
|---|---|
| Coordinator | `qwen4-max` |
| Implementer | `deepseek-v4.1-flash` |
| Infra reviewer | `qwen3.8-max` |
| Verifier | `deepseek-v4-pro` |

Rules:

- No `docker pull` on the server.
- Do not touch Arcane-owned containers.
- Build in CI, not on the server.
- Verify the workflow YAML before pushing.
- Document the digest and deployment state only when verified.

## Audit recipe

| Role | Model |
|---|---|
| Coordinator | `qwen4-max` |
| Code auditor | `grok-4.7` |
| Architecture auditor | `deepseek-v4-pro` |
| Standards auditor | `claude-haiku-5-5` |

Auditors are read-only. The coordinator writes one synthesis with severity,
evidence and a recommended next action.

## Launching in parallel

In OpenCode, multiple `subagent` calls in one response run concurrently:

```text
subagent(agent: "general", model: "opencode-go/qwen4-max", ...)
subagent(agent: "general", model: "opencode-go/deepseek-v4.1-flash", ...)
subagent(agent: "general", model: "opencode-go/claude-haiku-5-5", ...)
```

For the 10-agent tier, issue all calls in the same response. Use
`background: true` only when the coordinator has other work to do; otherwise
foreground is easier to integrate.

## Escalation

- Fix fails twice: move to Common.
- Common reveals a second repo: move to Complex.
- Complex reveals a provider limit: retry, report, and keep the required count.
- Any tier finds missing vault context: stop and create it first.

## Do not

- Do not use 10 agents for a one-line fix.
- Do not use 3 agents for a cross-repo migration.
- Do not let the implementer verify itself.
- Do not let scouts write.
- Do not let subagents write Obsidian.
- Do not use a vision model without visual input.
