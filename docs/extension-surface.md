# Extension surface — Repo Blueprint

What the extension exposes to VS Code and users. Sources of truth, in order of trust when they disagree: **the code** (`package.json` `contributes`, `src/`), then tests, then this doc.

_Current as of version 1.0.2 (2026-12-09)._

## Commands

| Command ID | Title | Handler | Behavior |
|---|---|---|---|
| `repo-blueprint.showStats` | Show File Stats | `src/extension.ts` | Analyzes the active editor's document with `analyzeFile(content, fileName, languageId)` and opens or updates the stats panel. Shows an info message if no editor is open. |

## Keybindings

| Key | Mac | Command | When |
|---|---|---|---|
| `ctrl+shift+f` | `cmd+shift+f` | `repo-blueprint.showStats` | `editorIsOpen` |

Note: this overrides VS Code's built-in "Search: Find in Files" (see STATUS Known issues).

## Settings

None.

## Menus, views, status bar

None. The only UI is the webview panel.

## Activation events

`activationEvents` is empty; VS Code activates the extension implicitly on the contributed command (VS Code 1.74+ behavior).

## Webview panel

| Property | Value |
|---|---|
| View type | `fileStatsPanel` |
| Initial title | `File Stats`, then `Stats: <fileName>` |
| Column | `ViewColumn.Two` |
| Options | `enableScripts: false` |
| Lifecycle | Singleton (`StatsPanel.currentPanel`); re-running the command reveals and updates it |

Webview message types: none (scripts disabled, no `postMessage`).

## Data shape: `FileStats` (`src/fileAnalyzer.ts`)

| Field | Type | Notes |
|---|---|---|
| `fileName` | string | Last `/` segment of the document path |
| `language` | string | VS Code `languageId` |
| `totalLines` | number | `content.split("\n").length` |
| `codeLines` | number | total minus blank |
| `blankLines` | number | whitespace-only lines |
| `functionCount` | number | regex matches |
| `importCount` | number | number of extracted import names |
| `variableCount` | number | top-level declarations |
| `exportCount` | number | regex matches |
| `functionNames` | string[] | |
| `variableNames` | string[] | always empty for Python today |
| `importNames` | string[] | local names; wildcards marked `(wildcard)` |

Supported `languageId`s: `javascript`, `typescript`, `java`, `python`. Any other language returns zeros and empty lists.

## Exported functions

- `analyzeFile(content, fileName, language): FileStats`
- `getMatches(text, pattern): string[]`

## External APIs

None.

## Packaging

- `main`: `./dist/extension.js`; `icon`: `images/smaller-repo-blueprint.png`; publisher `GreatDeveloper`; engine `vscode ^1.118.0`.
- `.vscodeignore` excludes `src/`, sources maps, config and test files from the `.vsix`.
