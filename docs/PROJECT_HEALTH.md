# Project Health

This document records the repository improvement pass applied on 2026-12-18.

## Detected Surface

- Node.js / JavaScript (VitePress static site)
- Docker / nginx runtime
- GitHub Actions

## Automation Present

- Security policy: `SECURITY.md`.
- EditorConfig: `.editorconfig`.
- Pull request template with quality checklist and `release-drafter` config.
- Workflows: `validate.yml` (secrets scan + install/build/audit), `security.yml` (gitleaks), `sast.yml` (Semgrep, non-blocking), `deploy.yml` (Docker image to GHCR), `release-drafter.yml`.
- Dependency updates: Dependabot config and auto-merge workflow were removed in PR #27; no automated dependency updater is active.

## Available Root Commands

- `npm run docs:build` — builds the VitePress site into `docs/.vitepress/dist`
- `npm run docs:dev` — local dev server on port 5173
- `npm run docs:preview` — previews the production build

## Follow-ups

- Keep dependency versions reviewed manually until an update automation is reintroduced.
- Keep runtime secrets out of git; validation scans pull requests for secret files and leaks.
- Use `.editorconfig` to reduce formatting churn across editors and agents.
- Revisit `fail-semgrep` in `sast.yml` after triaging current findings.
