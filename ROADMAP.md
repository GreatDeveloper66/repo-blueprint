# ROADMAP — Repo Blueprint

## Now (finish what's in flight)

- [x] Commit the project hub docs
- [ ] Unit tests for `analyzeFile()` with one fixture per language (JS, TS, Java, Python)
- [ ] Fix file name on Windows (`path.basename`)
- [ ] Pick a non-conflicting keybinding (for example `Ctrl+Alt+B`), or drop it
- [ ] Fix webview HTML (stray `>`, unclosed `stat-grid`) and escape names
- [ ] Fix TS function regex matching `if`/`for`/`while`; add Python variable name capture
- [ ] Tidy CHANGELOG headings and README release notes (add 1.0.2)
- [ ] Ship the fixes above as 1.0.3

## Next (repo-level scanning, the core of the product)

- [ ] `repo-blueprint.scanWorkspace` command: find supported files with `vscode.workspace.findFiles`, honoring `.gitignore` and excluding `node_modules`, `dist`, `out`, `build`
- [ ] Aggregate totals: files per language, lines, functions, imports, exports
- [ ] Largest files / most functions table
- [ ] Progress notification and cancellation for large repos
- [ ] Repository summary panel (separate from the single-file panel)

## Then

- [ ] Dependency summary from `package.json`, `pom.xml`, `requirements.txt`
- [ ] Folder tree / structure overview in a tree view
- [ ] Settings: include/exclude globs, languages to analyze
- [ ] Refresh on save or editor change (optional setting)
- [ ] Export summary as Markdown

## Hardening (before calling it done or publishing the repo-level version)

- [ ] Replace or supplement regexes with a real parser for TS/JS (TypeScript compiler API) where accuracy matters
- [ ] Tests for scanner and aggregation; integration test in the extension host
- [ ] GitHub Actions CI: lint, test, package
- [ ] Webview Content Security Policy
- [ ] Performance check on a large repo
- [ ] README screenshots and GIF for the repo-level view; Marketplace listing refresh

## Later

- [ ] Structural block diagram generation
- [ ] README.md generation and other repo admin automation
- [ ] AI-powered code summaries (API key in `SecretStorage`)
- [ ] More languages (C#, Go, etc.)
