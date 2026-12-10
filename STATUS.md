# STATUS — Repo Blueprint

_Last updated: 2026-12-09 (end of session)_

## Where I left off

Stopped 2026-12-09 after setting up the project hub. All docs are committed and pushed (`master` at `5e9c520`, up to date with origin); the Claude Project instructions are set. No code changes yet. Version 1.0.2 is live on the Marketplace (released 2026-09-08). The extension still analyzes one file at a time; no repository-level scanning exists yet. Next session starts the bug-fix work for 1.0.3.

## Next step

1. Create branch `fix/1.0.3-bugs`.
2. Add real unit tests for `analyzeFile()` (one fixture per language) so the regex fixes below can be checked.
3. Fix the quick bugs in Known issues (Windows file name, keybinding clash, webview HTML).
4. Release the fixes as 1.0.3 (bump version, CHANGELOG, README release notes, `vsce publish`).
5. Start the first repo-level feature on a branch: `feature/workspace-scan`, a command that walks the workspace, runs `analyzeFile` on each supported file, and shows totals.

## Open branches

| Repo | Branch | Ahead/behind master | Pushed | Purpose | Action |
|---|---|---|---|---|---|
| repo-blueprint | `master` | — | Yes, up to date with `origin/master` | Main line | — |

No feature branches exist locally or on the remote.

## Repo at a glance

| Repo | Main branch | Last change | Deployed? |
|---|---|---|---|
| repo-blueprint | `master` | 2026-12-09 project hub docs | Yes, Marketplace 1.0.2 (released 2026-09-08) |

## What works

- Command **Show File Stats** (`repo-blueprint.showStats`) from the Command Palette or `Ctrl+Shift+F` (`Cmd+Shift+F` on Mac).
- Single-file analysis for JavaScript, TypeScript, Java, Python: total/code/blank lines, function, variable (top-level), import and export counts, function names, variable names, import names.
- Side panel webview in column two that reuses one panel and updates on each run.
- Production webpack build and `.vsix` packaging.

## Not built yet

- Repository / workspace-level scanning (the core of the product name).
- Structure diagrams, README generation, AI summaries.
- Settings, tree views, status bar items, auto-refresh on save or editor change.
- Real tests (only the scaffold sample test exists).
- CI (no GitHub Actions workflow).

## Known issues

- **File name on Windows:** `extension.ts` splits the path on `/` only, so on Windows the panel title shows the full path. Use `path.basename` or `vscode.workspace.asRelativePath`.
- **Keybinding clash:** `Ctrl+Shift+F` overrides VS Code's built-in "Search: Find in Files".
- **Webview HTML:** stray `>` after the variables card (`</div>>`), and the `stat-grid` div is never closed, so the Import Names card renders outside the grid.
- **Regex accuracy:** the TypeScript function pattern also matches `if (...) {`, `for (...) {`, `while`, etc., inflating function counts and names. Python `variableNames` is always empty (its pattern has no capture group). Java patterns assume 4-space indentation.
- **Unsupported languages** show 0 rather than N/A (counts are never negative, so the N/A branches in the panel never fire).
- Names are inserted into the webview HTML without escaping (low risk because scripts are disabled, but should be escaped).
- `tsconfig.json` loads both `mocha` and `jest` types; jest is unused.
- `extension.ts` still holds the commented-out scaffold code; `vsc-extension-quickstart.md` is generator boilerplate.
- CHANGELOG has stray heading suffixes (`### Added[4]`, `### Changed[2]`), and README release notes stop at 1.0.1.

## Session log

- 2026-12-09: Project hub set up (CLAUDE.md, STATUS.md, ROADMAP.md, DECISIONS.md, docs/extension-surface.md, .gitattributes) pushed, and synced to the Claude Project. Confirmed 1.0.2 is live on the Marketplace; Project instructions set. Bug fixes deferred to next session.
- 2026-09-08: v1.0.2 released to the Marketplace, added Repo Blueprint icon.
- 2026-09-01: Rebranded File Stats Panel to Repo Blueprint, v1.0.0/1.0.1. (from git history)
- 2026-08-21: Import name extraction, File Stats Panel v2.1.0. (from git history)
- 2026-05-01 to 2026-06-12: Initial build: analyzer, stats panel, variable/export counts, SonarQube cleanup. (from git history)
