# DECISIONS — Repo Blueprint

Newest first. Dates before 2026-12-09 are rebuilt from git history; correct if wrong.

## 2026-12-09 — Single-repo project hub

Tracking docs (CLAUDE.md, STATUS.md, ROADMAP.md, DECISIONS.md, docs/) live in the repo root. One code repo, so no separate hub repo is needed.

## 2026-09-01 — Rebrand File Stats Panel to Repo Blueprint, restart versions at 1.0.0

The extension's goal grew from single-file stats to repository-level insight. The package name, command IDs (`repo-blueprint.*`), README and repo URL were renamed, and the version restarted at 1.0.0 under the new identity. Prior history (as File Stats Panel, up to 2.1.0) is kept in CHANGELOG.

## By 2026-05-06 — Regex-based analysis instead of a parser

Per-language regex tables in `fileAnalyzer.ts` give fast, dependency-free counts across four languages. Trade-off: counts are approximate (top-level declarations, indentation assumptions, false positives on control-flow statements). Revisit when accuracy matters more (see ROADMAP Hardening).

## By 2026-05-01 — Webview panel with scripts disabled

Stats render as static HTML in a `WebviewPanel` in column two, using VS Code theme CSS variables. Scripts are disabled for the MVP, so there is no webview message protocol yet.

## By 2026-05-01 — webpack bundling

The project uses the `yo code` webpack template: a single bundled `dist/extension.js`, smaller `.vsix`, with `vscode` as an external.
