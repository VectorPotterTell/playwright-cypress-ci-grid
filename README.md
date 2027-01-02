# Playwright Cypress Ci Grid

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-VectorPotterTell%2Fplaywright-cypress-ci-grid-0A66C2?logo=github)](https://skills.sh/VectorPotterTell/playwright-cypress-ci-grid)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/VectorPotterTell/playwright-cypress-ci-grid)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/VectorPotterTell/playwright-cypress-ci-grid)

Production-ready AI coding agent skills for **Playwright Cypress Ci Grid** (`ci-cd-pipeline`, `cypress`, `github`, `playwright`, `playwright-kit`, `testing`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install any skill with the [`skills`](https://www.npmjs.com/package/skills) CLI and run the bundled workspace baseline inspector:

```bash
npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@ci-cd-pipeline -y
node .agents/skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs --json
```

Or install the complete repository pack:

```bash
npx -y skills add VectorPotterTell/playwright-cypress-ci-grid -y
node .agents/skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs --json
```

## Included Skills (6)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`ci-cd-pipeline`](./skills/ci-cd-pipeline/SKILL.md)** | CI CD Automation | [`check-ci-cd-pipeline.mjs`](./skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@ci-cd-pipeline -y` | Production CI/CD pipeline design in GitHub Actions enforcing commit-SHA pinned actions, least-privilege permissions... |
| 2 | **[`cypress`](./skills/cypress/SKILL.md)** | Browser E2E & Automation | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@cypress -y` | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request a... |
| 3 | **[`github`](./skills/github/SKILL.md)** | Version Control | [`check-github.mjs`](./skills/github/scripts/check-github.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@github -y` | Production GitHub platform engineering covering least-privilege workflow tokens, full-SHA action pinning, safe `pul... |
| 4 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@playwright -y` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 5 | **[`playwright-kit`](./skills/playwright-kit/SKILL.md)** | Browser Automation & E2E Testing | [`check-playwright-kit.mjs`](./skills/playwright-kit/scripts/check-playwright-kit.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@playwright-kit -y` | Production Playwright E2E testing kit implementing custom `test.extend` authenticated fixtures, accessibility role-... |
| 6 | **[`testing`](./skills/testing/SKILL.md)** | Software Architecture & Quality | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@testing -y` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs --json
node skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
