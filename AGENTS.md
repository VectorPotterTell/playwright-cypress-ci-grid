# playwright-cypress-ci-grid — Workspace Agent Instructions

## Step 1 — Mandatory Workspace Baseline Check

Before generating, editing, or reviewing code in this workspace, run the bundled baseline verification script:

```console
node skills/playwright-kit/scripts/check-playwright-kit.mjs --json
```

If installed via `npx skills add VectorPotterTell/playwright-cypress-ci-grid`, run:

```console
node .agents/skills/playwright-kit/scripts/check-playwright-kit.mjs --json
```
