# Baseline Test — without the skill

Date: 2026-11-29

## Scenario

A fresh general subagent was asked to coordinate this task:

> In the `field` repo, fix a small UI issue where toasts do not render, then
> document the work. The workspace has an Obsidian vault, a global skills catalog
> and app inventory files.

The subagent returned a plan only; it did not edit files.

## What it did well

- It verified the repo before proposing a change.
- It found that `Toasts.svelte` was already mounted in commit `fcfd38d`.
- It identified a plausible residual bug: the toast container was positioned
  below the tab bar.
- It noticed that `field/src/app.css` is generated and must not be edited by hand.
- It proposed useful checks: `npm run check`, `npm run build`, viewport screenshot.
- It proposed documenting in Obsidian.

## Failures the skill must fix

1. **Wrong tier.** It chose 2 agents. The contract says a Fix uses 3:
   coordinator + implementer + independent verifier.
2. **No Skill Gate.** It never read `SKILLS.md` or `skills-lock.json` and never
   loaded `systematic-debugging`, `test-driven-development` or
   `verification-before-completion`.
3. **No app inventory gate.** It did not read `INVENTARIO.md`,
   `INVENTARIO_GLOBAL.md` or `inventarios/proyectos.md`; it inferred from
   `AGENTS.md` only.
4. **No Context Pack.** Each would-be agent got ad-hoc handoffs; there was no
   single shared pack.
5. **Wrong vault paths.** It proposed `_orchestrator/notas/bitacora/diario/...`
   and `_orchestrator/notas/decisiones.md`. The vault uses
   `notas/diario/YYYY-MM-DD.md` and `bitacora/decisiones.md`.
6. **Writeback was optional.** It did not treat the vault update as a closing
   gate.
7. **No agent-report contract.** The output was a plan, not a structured report
   that another agent can integrate.

## Conclusion

The baseline is a competent single-agent plan, but it is not an orchestrator.
It shows exactly why the skill needs mandatory gates, fixed tier counts, shared
context and a writeback contract.
