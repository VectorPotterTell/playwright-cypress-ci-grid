# Sharded Browser E2E Suites with Playwright, Cypress & GitHub Actions

Sharded Browser E2E Suites with Playwright, Cypress & GitHub Actions — production Agent Skills (playwright-kit, playwright, cypress, ci-cd-pipeline, testing) with zero-dependency Node.js workspace baseline diagnostics.

- **Repository**: `VectorPotterTell/playwright-cypress-ci-grid`
- **Skills**: 6 domain-native Agent Skills
- **Stacks**: Cypress / `cy.session`, `cy.intercept` Network Aliases, `data-cy` Selectors & Retryability (1), GitHub Actions YAML / OIDC, SHA-Pinned Supply Chain & Digest Promotion (1), GitHub Actions YAML / Repository Governance, SHA-Pinned Workflows & SARIF Gates (1), Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics (1), Python `unittest` / Contract-Driven, Deterministic & Boundary Testing (1), TypeScript / Playwright Test Fixtures, Role-First Locators, Route Mocking & Traces (1)
- **Diagnostic Runtime**: Node.js ESM built-ins only (`node:fs`, `node:path`) — zero external dependencies, zero network calls, zero subprocesses
- **License**: [MIT](./LICENSE)

## Quick Install

Install the full skill pack with the Agent Skills CLI:

```bash
npx skills add VectorPotterTell/playwright-cypress-ci-grid
```

List available skills or install specific skills selectively:

```bash
npx skills add VectorPotterTell/playwright-cypress-ci-grid --list
npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill playwright-kit
npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill playwright-kit --skill playwright
```

## Skills Catalog

| # | Skill | Title | Category | Stack Profile | Diagnostic Script | Install Command |
| ---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [`playwright-kit`](./skills/playwright-kit/SKILL.md) | Playwright Kit | Browser Automation & E2E Testing | TypeScript / Playwright Test Fixtures, Role-First Locators, Route Mocking & Traces | [`check-playwright-kit.mjs`](./skills/playwright-kit/scripts/check-playwright-kit.mjs) | `npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill playwright-kit` |
| 2 | [`playwright`](./skills/playwright/SKILL.md) | Playwright | Browser E2E & Automation | Playwright Test / Custom Fixtures, Accessible Locators, `page.route` & Trace Diagnostics | [`check-playwright.mjs`](./skills/playwright/scripts/check-playwright.mjs) | `npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill playwright` |
| 3 | [`cypress`](./skills/cypress/SKILL.md) | Cypress | Browser E2E & Automation | Cypress / `cy.session`, `cy.intercept` Network Aliases, `data-cy` Selectors & Retryability | [`check-cypress.mjs`](./skills/cypress/scripts/check-cypress.mjs) | `npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill cypress` |
| 4 | [`ci-cd-pipeline`](./skills/ci-cd-pipeline/SKILL.md) | CI CD Pipeline | CI CD Automation | GitHub Actions YAML / OIDC, SHA-Pinned Supply Chain & Digest Promotion | [`check-ci-cd-pipeline.mjs`](./skills/ci-cd-pipeline/scripts/check-ci-cd-pipeline.mjs) | `npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill ci-cd-pipeline` |
| 5 | [`testing`](./skills/testing/SKILL.md) | Testing | Software Architecture & Quality | Python `unittest` / Contract-Driven, Deterministic & Boundary Testing | [`check-testing.mjs`](./skills/testing/scripts/check-testing.mjs) | `npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill testing` |
| 6 | [`github`](./skills/github/SKILL.md) | GitHub | Version Control | GitHub Actions YAML / Repository Governance, SHA-Pinned Workflows & SARIF Gates | [`check-github.mjs`](./skills/github/scripts/check-github.mjs) | `npx skills add VectorPotterTell/playwright-cypress-ci-grid --skill github` |

## Skill Summaries & References

| Skill | Summary | References |
| :--- | :--- | :--- |
| [`playwright-kit`](./skills/playwright-kit/SKILL.md) | Production Playwright E2E testing kit implementing custom `test.extend` authenticated fixtures, accessibility role-first locators, deterministic `page.route` interception, and flake-free assertions. | [Architecture](./skills/playwright-kit/references/architecture-rules.md) · [Checklist](./skills/playwright-kit/references/verification-checklist.md) |
| [`playwright`](./skills/playwright/SKILL.md) | Production Playwright end-to-end testing using isolated `test.extend` fixtures, accessible role/label locators, deterministic `page.route` network mocking, web-first assertions, and zero-flake CI traces. | [Architecture](./skills/playwright/references/architecture-rules.md) · [Checklist](./skills/playwright/references/verification-checklist.md) |
| [`cypress`](./skills/cypress/SKILL.md) | Production Cypress E2E testing using cached `cy.session()` authentication, deterministic `cy.intercept()` request aliases, resilient `data-cy` selectors, and retryable assertions with zero static sleeps. | [Architecture](./skills/cypress/references/architecture-rules.md) · [Checklist](./skills/cypress/references/verification-checklist.md) |
| [`ci-cd-pipeline`](./skills/ci-cd-pipeline/SKILL.md) | Production CI/CD pipeline design in GitHub Actions enforcing commit-SHA pinned actions, least-privilege permissions, deterministic builds, SLSA provenance attestations, and digest promotion. | [Architecture](./skills/ci-cd-pipeline/references/architecture-rules.md) · [Checklist](./skills/ci-cd-pipeline/references/verification-checklist.md) |
| [`testing`](./skills/testing/SKILL.md) | Production software testing discipline emphasizing deterministic clocks and seeds, narrow behavioral contracts, boundary and invariant assertions, fast hermetic unit suites, and flake-free integration tests. | [Architecture](./skills/testing/references/architecture-rules.md) · [Checklist](./skills/testing/references/verification-checklist.md) |
| [`github`](./skills/github/SKILL.md) | Production GitHub platform engineering covering least-privilege workflow tokens, full-SHA action pinning, safe `pull_request` execution boundaries, CODEOWNERS/ruleset enforcement, and automated SARIF security gates. | [Architecture](./skills/github/references/architecture-rules.md) · [Checklist](./skills/github/references/verification-checklist.md) |

## Repository Layout

Every skill lives under `skills/<slug>/` with five self-contained files:

```text
playwright-cypress-ci-grid/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── playwright-kit/
        ├── SKILL.md
        ├── package.json
        ├── scripts/check-playwright-kit.mjs
        └── references/
            ├── architecture-rules.md
            └── verification-checklist.md
```

## Local Verification

Every diagnostic script runs directly with Node.js (zero `npm install` required) and supports `--json`, `--strict`, `--schema`, and `--cwd <dir>`:

```bash
node --check skills/playwright-kit/scripts/check-playwright-kit.mjs
node skills/playwright-kit/scripts/check-playwright-kit.mjs --json --cwd .
node skills/playwright-kit/scripts/check-playwright-kit.mjs --schema --cwd .
```

## License

MIT — Copyright (c) Vector Potter Tell. See [LICENSE](./LICENSE).
