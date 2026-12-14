---
name: repo-audit
description: Audit a web project (Node/Express, Next.js, React) for the things a reviewer checks first: tests, CI, secrets, authorization, docs. Use when asked to audit, review or "make this repo reviewer-ready". Works read-only first, then fixes on a branch.
---

# Repo audit

Goal: find what a technical reviewer would flag in a repository, fix it on a branch, and report honestly what is and is not done. Never invent features, numbers or results.

## 1. Inventory (read-only)

- Files: tests (`__tests__`, `*.test.*`, `*.spec.*`), CI (`.github/workflows`), docs (`README`, `ARCHITECTURE`, `SECURITY`, `LICENSE`), `.env.example`.
- Secrets: any tracked `.env*`; also `git log --all --oneline -- .env` for history.
- Scripts in `package.json`: lint, typecheck, test, build.

## 2. Run the checks

`npm ci`, then lint, `tsc --noEmit`, tests, build, `npm audit --omit=dev`. Record the real output: counts of errors, passing tests, vulnerabilities by severity.

## 3. Authorization review (the part tools do not catch)

1. Registration: can the request body set `role` or any privileged field? Only an allowlist of non-privileged roles may be accepted.
2. Every route that takes an id (`:id`, `:projectId`, `:roomId`): is ownership checked against the authenticated user, or only authentication? List each handler and mark checked / not checked.
3. Mass assignment: `Model.findByIdAndUpdate(id, req.body)` lets clients change `owner`/`projectId`. Strip protected fields.
4. Client-side admin gates are UX only; confirm the API enforces the same rule.
5. Secrets and tokens: where is the JWT stored, how long does it live, is the signing secret required at startup?

## 4. Fix on a branch

- One branch (`chore/quality-ci-docs`), one commit per concern: fixes, tests, CI, docs.
- For every security fix add a test that fails without it.
- CI: install, lint, typecheck, test, build. Do not hide failing checks with `continue-on-error` (audit may be non-blocking, say so).
- Docs describe only what the code does. After writing, re-verify each claim against the code.

## 5. Report

A table of what was found, what was fixed, and what is left (for example dependency upgrades that may break the app). Say which checks ran locally and which only run in CI. Do not push to `main` or open public changes without the owner's approval.
