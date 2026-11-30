# Pmaofog

**Pro Max Agent Orchestrator for OpenCode Go**

A public OpenCode skill for running **3, 4, or 10 different AI models in parallel**
without losing repository context, Obsidian documentation, or safety.

`Pmaofog` is the skill ID. The display name is
`Pro Max Agent Orchestrator for OpenCode Go`.

## What it does

| Tier | Use it for | Agents | Writers |
|---|---|---:|---:|
| **Fix** | One repo, one small behavior, no migration or contract change | 3 | 1 |
| **Common** | One repo, several files or two layers, normal feature/UI | 4 | 1–2 |
| **Complex** | 2+ repos, SQL migration, CI/Docker/Arcane, security, visual UI, high risk | 10 | max 3 |

Every tier must pass four gates:

1. **Context Gate** — read the Obsidian vault before dispatching.
2. **Skill Gate** — read the global skills catalog and load the relevant skills.
3. **App Gate** — confirm repo, branch, container, package, health, database and
   restrictions.
4. **Writeback Gate** — document the result in Obsidian before calling it done.

The skill is a **router and contract**. It does not replace the implementation,
debugging or verification skills; it makes them work together.

## Why it exists

Most multi-agent failures are not model failures. They are context failures:

- an agent edits the wrong branch;
- two agents write the same file;
- the panel never reads the existing project notes;
- nobody documents the decision;
- a “done” report hides that tests never ran.

`Pmaofog` makes those failures explicit and blocks the dispatch until the
context is complete.

## Install

OpenCode discovers skills in `~/.config/opencode/skills/<skill-id>/SKILL.md`.

### PowerShell

```powershell
git clone https://github.com/hector1516/Pmaofog.git "$HOME\.config\opencode\skills\pmaofog"
```

### Bash

```bash
git clone https://github.com/hector1516/Pmaofog.git "$HOME/.config/opencode/skills/pmaofog"
```

Then restart or reload OpenCode. The skill ID is `pmaofog`.

You can also copy this repository into any source listed in the `skills` array of
`opencode.json` or `opencode.jsonc`.

## Use

Mention it explicitly when you want it:

```text
@pmaofog fix the toast positioning in Field and document it in Obsidian
```

Or let OpenCode advertise it through its description and load it by ID.

The skill expects the ECCSA workspace defaults:

| Variable | Default |
|---|---|
| Apps root | `D:\OpenCodeProyects\ECCSAWebApps` |
| Obsidian vault | `D:\OpenCodeProyects\ECCSAWebApps\_orquestador` |
| Skills catalog | `C:\Users\ECCSAia\.config\opencode\SKILLS.md` |

Change those paths in `references/context-gates.md` when using another machine
or workspace.

## Repository layout

```text
Pmaofog/
├── SKILL.md
├── README.md
├── LICENSE
├── references/
│   ├── baseline-test.md
│   ├── context-gates.md
│   ├── model-roster.md
│   ├── obsidian-writeback.md
│   └── recipes.md
├── templates/
│   ├── agent-brief.md
│   ├── agent-report.md
│   ├── context-pack.md
│   └── vault-entry.md
└── tests/
    └── test-plan.md
```

## Model support

The default roster uses models available through the `opencode-go` provider in
OpenCode. The full list, context windows, prices and role notes are in
`references/model-roster.md`.

The skill does not require a specific provider. Replace model IDs with any
enabled provider/model pair that supports tool use.

## Safety

- Read-only scouts never edit.
- At most three writers in the complex tier.
- One writer per repository; use worktrees when two writers share a repo.
- No agent commits or pushes; the coordinator does after integration.
- No secrets in briefs, reports or Obsidian notes.
- No `docker pull`, `docker run/rm/restart/cp`, or `docker compose up` against
  Arcane-owned containers.
- A failed or partial task is documented as partial, never as success.

## Documentation

- [`SKILL.md`](SKILL.md) — contract and workflow.
- [`references/context-gates.md`](references/context-gates.md) — exact context to read.
- [`references/model-roster.md`](references/model-roster.md) — model roles and costs.
- [`references/recipes.md`](references/recipes.md) — 3/4/10 recipes.
- [`references/obsidian-writeback.md`](references/obsidian-writeback.md) — note formats.
- [`references/baseline-test.md`](references/baseline-test.md) — what failed before the skill.
- [`tests/test-plan.md`](tests/test-plan.md) — validation plan.

## Status

Early version. The baseline and the Fix-tier green check are documented in
`tests/test-plan.md`; the full 3/4/10 validation plan is in that file too. The
skill should be tested against real ECCSA tasks before being treated as stable.

## License

MIT. See [`LICENSE`](LICENSE).
