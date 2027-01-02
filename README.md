# Playwright Cypress Ci Grid

[![Skills Registry](https://img.shields.io/badge/Skills_Registry-VectorPotterTell%2Fplaywright-cypress-ci-grid-0A66C2?logo=github)](https://skills.sh/VectorPotterTell/playwright-cypress-ci-grid)
[![Agent Skills Spec](https://img.shields.io/badge/Agent_Skills-v1.12-blue)](https://skills.sh/VectorPotterTell/playwright-cypress-ci-grid)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)
[![Agents](https://img.shields.io/badge/Agents-Claude_Code_%7C_Cursor_%7C_Codex_%7C_Windsurf-6E56CF)](https://skills.sh/VectorPotterTell/playwright-cypress-ci-grid)

Production-ready AI coding agent skills for **Playwright Cypress Ci Grid** (`playwright-kit`, `playwright`, `cypress`, `ci-cd-pipeline`, `testing`, `github`), featuring deterministic workspace baseline diagnostics, architecture boundary rules, and pre-release verification checklists.

## Quick Install & Baseline Verification

Install and verify workspace baseline in one command with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```bash
npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@playwright-kit -y && node .agents/skills/playwright-kit/scripts/check-playwright-kit.mjs --json
```

Or install the complete repository pack and run diagnostics:

```bash
npx -y skills add VectorPotterTell/playwright-cypress-ci-grid -y && node .agents/skills/playwright-kit/scripts/check-playwright-kit.mjs --json
npx -y skills add VectorPotterTell/playwright-cypress-ci-grid --skill playwright-kit --skill playwright -y && node .agents/skills/playwright-kit/scripts/check-playwright-kit.mjs --json
```

## Included Skills (6)

| # | Skill | Domain | Diagnostic Script | Install Command | Summary |
| ---: | :--- | :--- | :--- | :--- | :--- |
| 1 | **[`playwright-kit`](./skills/playwright-kit/SKILL.md)** | Browser Automation & E2E Testing | [`check-playwright-kit.mjs`](./skills/playwright-kit/scripts/check-playwright-kit.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@playwright-kit -y && node .agents/skills/playwright-kit/scripts/check-playwright-kit.mjs --json` | Production Playwright E2E testing kit implementing custom `test.extend` authenticated fixtures, accessibility role-... |
| 2 | **[`playwright`](./skills/playwright/SKILL.md)** | Browser E2E & Automation | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@playwright -y && node .agents/skills/playwright/scripts/check-playwright.mjs --json` | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, det... |
| 3 | **[`cypress`](./skills/cypress/SKILL.md)** | Browser E2E & Automation | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@cypress -y && node .agents/skills/cypress/scripts/check-cypress.mjs --json` | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request a... |
| 4 | **[`ci-cd-pipeline`](./skills/ci-cd-pipeline/SKILL.md)** | CI CD Automation | [`check-ci-cd-pipeline.mjs`](./skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@ci-cd-pipeline -y && node .agents/skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs --json` | Production CI/CD pipeline design in GitHub Actions enforcing commit-SHA pinned actions, least-privilege permissions... |
| 5 | **[`testing`](./skills/testing/SKILL.md)** | Software Architecture & Quality | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@testing -y && node .agents/skills/testing/scripts/check-testing.mjs --json` | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, bou... |
| 6 | **[`github`](./skills/github/SKILL.md)** | Version Control | [`check-github.mjs`](./skills/github/scripts/check-github.mjs) | `npx -y skills add VectorPotterTell/playwright-cypress-ci-grid@github -y && node .agents/skills/github/scripts/check-github.mjs --json` | Production GitHub platform engineering covering least-privilege workflow tokens, full-SHA action pinning, safe `pul... |

## Workspace Diagnostics

Each skill includes a read-only Node.js ESM workspace inspector under `skills/<slug>/scripts/check-<slug>.mjs` supporting `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node skills/playwright-kit/scripts/check-playwright-kit.mjs --json
node skills/playwright-kit/scripts/check-playwright-kit.mjs --schema
```

## License

MIT License — see [LICENSE](./LICENSE) for details.
