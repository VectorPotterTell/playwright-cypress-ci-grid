# Playwright Cypress Ci Grid — Agent & Contributor Guide

## Overview

This repository provides 6 domain-specific Agent Skills (`playwright-kit`, `playwright`, `cypress`, `ci-cd-pipeline`, `testing`, `github`) compatible with Claude Code, Cursor, OpenAI Codex, Windsurf, Cline, and Roo Code.

## Repository Structure

- `skills/<slug>/SKILL.md` — Frontmatter metadata, activation triggers, Step 1 workspace baseline check, and architecture rules.
- `skills/<slug>/scripts/check-<slug>.mjs` — Read-only workspace configuration and source-tree diagnostic runner.
- `skills/<slug>/references/architecture-rules.md` — Deep-dive architectural invariants.
- `skills/<slug>/references/verification-checklist.md` — Pre-release verification gates.

## Running Workspace Diagnostics (Step 1)

Before editing or reviewing code in a workspace where these skills are installed, run the bundled diagnostic inspector to capture the current workspace baseline:

```console
node .agents/skills/playwright-kit/scripts/check-playwright-kit.mjs --json
```

When working directly inside this repository clone, run:

```console
node skills/playwright-kit/scripts/check-playwright-kit.mjs --json
```
