# CLAUDE.md — Repo Blueprint

## What this is

Repo Blueprint is a VS Code extension that analyzes code and shows structural statistics in a webview side panel. The long-term goal is repository-level insight (whole-workspace scans, structure diagrams, generated READMEs, AI summaries). Today it is a **prototype that analyzes the single file in the active editor**: line counts, function/variable/import/export counts, and lists of function, variable, and import names, for JavaScript, TypeScript, Java, and Python.

It was previously published under the name **File Stats Panel** and was rebranded to Repo Blueprint on 2026-09-01 (version numbering restarted at 1.0.0).

- Repo: https://github.com/GreatDeveloper66/repo-blueprint (single repo, default branch `master`)
- Local folder: `C:\Users\ashaf\Coding\VSExtensions\repo-blueprint`
- Publisher ID: `GreatDeveloper`, extension ID `GreatDeveloper.repo-blueprint`
- Goal: portfolio piece and published extension

## Stack

- TypeScript 5.9 (strict), Node 22, VS Code API `^1.118.0`
- Bundled with webpack 5 + ts-loader into `dist/extension.js`
- Lint: ESLint 9 + typescript-eslint
- Tests: `@vscode/test-cli` + `@vscode/test-electron` (Mocha `suite`/`test`); compiled to `out/` by `tsc`

## Structure

```
src/
  extension.ts      activate(): registers repo-blueprint.showStats, reads active editor, calls analyzeFile, opens StatsPanel
  fileAnalyzer.ts   FileStats interface, per-language regex tables, analyzeFile() — all analysis logic lives here
  statsPanel.ts     StatsPanel singleton webview (title "Stats: <file>"), renders FileStats as static HTML (scripts disabled)
  test/extension.test.ts   placeholder sample test only
images/             marketplace icon + README screenshot
docs/               project docs (extension-surface.md)
dist/               webpack output (git-ignored)
```

## Commands (PowerShell, from the repo folder)

```powershell
npm install              # install dependencies
npm run compile          # webpack dev build -> dist/
npm run watch            # webpack watch (F5 in VS Code launches the Extension Development Host)
npm run lint             # eslint src
npm test                 # compile-tests + compile + lint, then vscode-test
npm run package          # production webpack build
npx @vscode/vsce package # build repo-blueprint-<version>.vsix
npx @vscode/vsce publish # publish to the Marketplace (needs Adam's PAT; never stored in the repo)
```

## Conventions

- Analysis logic stays in `fileAnalyzer.ts`, pure and free of `vscode` imports, so it can be unit-tested without the extension host. The panel only renders `FileStats`.
- Adding a stat means: field on `FileStats`, pattern table entry per language, value in `analyzeFile`, card in `statsPanel.ts`, and an update to `docs/extension-surface.md` if the surface changes.
- Version bumps touch `package.json`, `package-lock.json`, `CHANGELOG.md` and the README release notes together.
- Command IDs use the `repo-blueprint.` prefix.
- Line endings are LF in the repo (`.gitattributes`).

## Off-limits

- `node_modules/`, `dist/`, `out/`, `.vscode-test/`, `*.vsix`: generated, never edit by hand or commit.
- `LICENSE.md`: leave as is.

## Secrets

- Never commit or paste into docs: the VSCE / Azure DevOps Personal Access Token, `.env` values, any API keys added later (for example for AI summaries), personal emails or phone numbers.
- Future API keys go in VS Code `SecretStorage`, not in settings or source.

## How to work with Adam

- Before proposing any new service, endpoint, command, component, or module, search the code for an existing one. Don't build duplicates.
- If unsure whether something exists, ask before building it.
- Match existing contracts rather than inventing new ones. If a contract change is needed, say what else it breaks.
- Say plainly when something is a simplification.
- Test the backend or core logic first and confirm the output before changing the UI that uses it.
- Environment: Windows, PowerShell, Node through nvm-windows. Give Windows commands and paths.

## Session routine

- Start of a session: read STATUS.md.
- When Adam says he's stopping: update "Where I left off", "Next step", the open-branches table, and add one session-log line. Then re-sync STATUS.md to the Claude Project.
- Branch created or merged: update the open-branches table. One branch per feature, merged within days, deleted after merging.
- Contract change (commands, settings, keybindings, views, webview messages): update `docs/extension-surface.md` (and this file) in the same session.
- Real choice between alternatives: add it to DECISIONS.md.
