---
pepper_context: v1
version: 3
created: 2026-11-28
updated: 2026-11-29
heat: medium
status: approved
---

# Candid

## Purpose
Candid is a coding-agent plugin for configurable code review, based on Kim Scott's Radical Candor. Tone is Harsh or Constructive. Project standards live in `.candid/Technical.md` and are enforced on review. It ships to Claude Code and Codex CLI from the same `skills/` files.
Winning: a tool the owner uses daily and trusts. Review quality comes before docs and adoption work when they compete for time.

## Users
- Solo developers reviewing their own changes before commit or PR
- Teams that share `Technical.md` as the review baseline
- Agents that run Candid skills unattended (`candid-loop`, `candid-improve`)

## Stack and commands
| Task | Command |
|---|---|
| Install docs | `cd docs && npm install` |
| Install scripts | `cd scripts && npm install` |
| Docs dev | `cd docs && npm run dev` |
| Docs build | `cd docs && npm run build` |
| Validate manifests | `cd scripts && npm run validate-manifests` |
| Bump version (release) | `cd scripts && npm run bump` |

- Skills and commands are Markdown specs: `skills/<name>/SKILL.md`, `commands/<name>.md`, `agents/code-reviewer.md`.
- Plugin manifests: `.claude-plugin/`, `.codex-plugin/`, `.agents/plugins/marketplace.json`.
- Docs site: Next.js + Nextra in `docs/`. Release tooling: TypeScript via `tsx` in `scripts/`.
- Templates: `templates/`. Example configs: `examples/`. Config fixtures: `tests/config-validation/`.
- Target branch: `stable`.

## Conventions
- Follow `.candid/Technical.md`. Config is `.candid/config.json` (tone harsh, autoCommit on, decision register on).
- Changes are small PRs into `stable`, one concern per PR.
- Release steps are in `RELEASE.md`. Do not improvise them.

## Constraints
- Claude Code and Codex parity: both distributions install from the same `skills/` files. A change must work in both.
- Skill token budget: keep `SKILL.md` files lean (past passes cut ~1,770 lines).
- Docs site stays in sync: new skills or commands need docs pages and a homepage mention.
- Analytics is Fathom only. The `/privacy` page discloses it.

## Never do
- Hand-edit version numbers. `scripts/bump-version.ts` updates all manifests, CHANGELOG, and the homepage badge together.
- Push to `stable` directly. Only `bump-version.ts` does that, as part of a release. Feature work goes through PRs.
- Edit one distribution only. Keep `.claude-plugin/` and `.codex-plugin/` in step.
- Hand-edit generated docs data. `docs` copies `CHANGELOG.md` and `plugin.json` at build time (`prebuild-data`). Edit the source files.

## Verification
- Skill edits: dogfood `/candid-review` on real changes and judge the output.
- `cd scripts && npm run validate-manifests` passes.
- `cd docs && npm run build` passes. The ship config also asks for this.
- Config changes: walk `tests/config-validation/TESTING-GUIDE.md` against the fixtures.
- No automated test runner and no CI yet. A GitHub Action is planned (see Open items).

## Working agreements
- Review quality wins over docs-site and marketing work when they compete.
- Proceed on clear tasks. Ask only on ambiguity or irreversible steps.
- Version bumps run after merge with `bump-version.ts`. PR titles may name the version (for example "v1.22.0").

## Open items
- [ ] Add a GitHub Action on PRs to `stable` that runs `validate-manifests` and the docs build (open since 2026-11-28, source: asked)
- [ ] Gitignore `docs/app/docs/resources/changelog/page.mdx`; `npm run build` regenerates it from `CHANGELOG.md` (open since 2026-11-28, source: asked)
- [ ] Fix `.claudeignore`: it excludes `docs/`, `tests/` and `scripts/`, which agents need for verification (open since 2026-11-29, source: asked, conflict)
- [ ] Fix or remove `docs` `lint` script: `next lint` was removed in Next 16 and no ESLint config exists. Unverified, `node_modules` not installed (open since 2026-11-29, source: docs/package.json)

## Decisions
| # | Date | Decision | Answer | Source |
|---|------|----------|--------|--------|
| 1 | 2026-11-28 | Win condition | Owner's own daily tool | asked |
| 2 | 2026-11-28 | Users | Solo devs, teams, agent-driven loops | asked |
| 3 | 2026-11-28 | Verification | validate-manifests, docs build, config fixtures | asked |
| 4 | 2026-11-28 | Never do | Hand-edit versions, direct stable push, one-distribution edits, generated docs data | asked |
| 5 | 2026-11-28 | Stable push rule | Only `bump-version.ts` may push to stable | conflict card |
| 6 | 2026-11-28 | Version bumps | Run `bump-version.ts` after merge | asked |
| 7 | 2026-11-28 | Constraints | Parity, token budget, docs sync, Fathom only | asked |
| 8 | 2026-11-28 | Agent behavior | Proceed, small PRs | asked |
| 9 | 2026-11-28 | Daily tool vs docs/adoption | Review quality first. Closes the soft-conflict open item | asked |
| 10 | 2026-11-28 | CI | Add GitHub Action: validate-manifests + docs build | asked |
| 11 | 2026-11-28 | Generated changelog page | Gitignore it | asked |
| 12 | 2026-11-28 | Stable push rule | Re-affirmed: only `bump-version.ts` pushes to stable (same as #5) | asked |
| 13 | 2026-11-29 | Skill quality check | Dogfood `/candid-review` on real changes | asked |
| 14 | 2026-11-29 | `.claudeignore` conflict | Out of date; remove the ignores (open item) | conflict card |
| 15 | 2026-11-29 | Docs lint | No working lint; fix or remove the script (open item) | asked |
| 16 | 2026-11-29 | Delivery | Commit v3, AGENTS.md to PR #83. Project config skipped (defaults) | asked |
