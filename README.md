# JSON Formatter

A zero-dependency, single-file HTML tool for reading and formatting JSON in the browser.

## Usage

Open `json-formatter.html` directly in any browser — no server or install required.

## Features

- **Format** — pretty-prints JSON with configurable indentation (2 spaces, 4 spaces, or tabs)
- **Minify** — collapses JSON to a single line
- **Syntax highlighting** — keys, strings, numbers, booleans, and null are color-coded
- **Auto-format on paste** — instantly formats when you paste into the input panel
- **Double-encoded JSON** — automatically unwraps stringified JSON (e.g. `"{\"key\":\"value\"}"`)
- **Copy** — copies formatted output to clipboard
- **Clear** — resets both panels
- **Keyboard shortcut** — `Cmd+Enter` / `Ctrl+Enter` to format
- **Status bar** — shows key count, layer count (for nested encoded JSON), or parse errors

## Tip

If you're using the VS Code built-in browser preview, keyboard editing (Backspace, Delete, etc.) works correctly — key events are scoped to the input panel.

