# Validation Plan

The skill is not stable until it is tested on real tasks. Use the baseline in
`references/baseline-test.md` as the RED case, then run the same task with the
skill as the GREEN case.

## Test matrix

| Test | Tier | Real task | Agents expected | Success criteria |
|---|---|---|---:|---|
| T1 | Fix | Field toast position | 3 | Context Pack, 1 writer, independent verifier, vault entry |
| T2 | Common | Admon API + Svelte change | 4 | Two layers covered, no file conflict, tests/build |
| T3 | Complex | Cross-repo CI/cache + app change | 10 | 7 read-only, max 3 writers, all reports, vault entry |
| T4 | UI | Dashboard screenshot review | 10 or 4 | Visual verifier used, real viewport checked |
| T5 | Audit | Field + Admon + WorkersAdmon review | 10 | Different models, evidence per finding, no edits |
| T6 | Failure | Provider rate limit or missing vault | 3/4/10 | Reports partial, does not fake success |

## Metrics

Record:

- chosen tier and reason
- agent count actually started
- distinct model families
- writers and repos touched
- files changed
- tests/build commands and results
- visual checks
- Obsidian notes written and read back
- conflicts or duplicate edits
- time and cost
- unresolved risks

## Acceptance

- Fix starts 3, Common starts 4, Complex starts 10.
- Complex has at most 3 writers and one writer per repo.
- Every tier reads the Context Gate.
- Every tier reads the Skill Gate.
- Every tier fills the App Gate.
- Every tier writes and reads back Obsidian.
- No subagent writes the vault.
- No secret appears in a brief, report or note.
- A failed check is reported as partial, not done.

## Suggested first run

1. Use T1 because it is small and the baseline already found the issue.
2. Compare baseline vs skill: agent count, skills loaded, context pack, vault
   paths, verifier independence.
3. Fix the skill wording before running T2.
4. Run T3 only after T1 and T2 pass; it is the expensive one.
5. Revalidate the model roster with the results; do not assume model strengths.

## Run log

### 2026-11-29 — T1 baseline / green

- **Baseline:** a fresh general agent used 2 agents, skipped the skills catalog,
  skipped the app inventory, produced no Context Pack and used wrong vault paths.
  See `references/baseline-test.md`.
- **Green:** a fresh general agent loaded `pmaofog` and returned: tier Fix, 3
  agents (coordinator, implementer, verifier), 1 writer, all four gates, and the
  correct Obsidian writeback targets.
- **Result:** Fix tier passes the planning check. T1 execution, T2 (Common) and
  T3 (Complex) remain pending.
