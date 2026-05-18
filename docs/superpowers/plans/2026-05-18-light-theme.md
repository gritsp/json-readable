# Light Theme Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a GitHub Light theme with a pill toggle to the JSON Formatter, persisted in `localStorage` and defaulting to the OS system preference on first visit.

**Architecture:** All changes are confined to `index.html`. CSS custom properties on `html` define both themes. A `data-theme="light"` attribute on `html` activates light overrides. A `<script>` IIFE in `<head>` reads localStorage/system preference before body render to prevent flash.

**Tech Stack:** Vanilla HTML/CSS/JS — no build tools, no dependencies, no test framework. Verification is manual browser testing.

---

## Files

- Modify: `index.html` (only file; all CSS, HTML, and JS changes happen here)

---

### Task 1: Replace hardcoded colors with CSS custom properties (dark theme)

Introduce CSS variables for all theme-sensitive colors. The visual result must be identical to the current dark theme.

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add the dark-theme variable block**

Inside `<style>`, immediately after the `* { box-sizing: border-box; margin: 0; padding: 0; }` reset rule, insert:

```css
html {
  --bg:            #1e1e2e;
  --bg-surface:    #181825;
  --border:        #313244;
  --text:          #cdd6f4;
  --text-muted:    #6c7086;
  --text-dim:      #a6adc8;
  --accent:        #cba6f7;
  --btn-clear-bg:  #313244;
  --select-bg:     #313244;
  --select-border: #45475a;
  --syn-key:       #89b4fa;
  --syn-string:    #a6e3a1;
  --syn-number:    #fab387;
  --syn-bool:      #cba6f7;
  --syn-null:      #f38ba8;
}
```

- [ ] **Step 2: Replace hardcoded colors throughout the existing CSS rules**

Apply these substitutions to every rule in `<style>` (button accent colors `.btn-format`, `.btn-minify`, `.btn-copy` are left unchanged per spec):

| Rule | Property | Old value | New value |
|---|---|---|---|
| `body` | `background` | `#1e1e2e` | `var(--bg)` |
| `body` | `color` | `#cdd6f4` | `var(--text)` |
| `header` | `background` | `#181825` | `var(--bg-surface)` |
| `header` | `border-bottom` | `1px solid #313244` | `1px solid var(--border)` |
| `header h1` | `color` | `#cba6f7` | `var(--accent)` |
| `.btn-clear` | `background` | `#313244` | `var(--btn-clear-bg)` |
| `.btn-clear` | `color` | `#cdd6f4` | `var(--text)` |
| `.indent-label` | `color` | `#a6adc8` | `var(--text-dim)` |
| `select` | `background` | `#313244` | `var(--select-bg)` |
| `select` | `color` | `#cdd6f4` | `var(--text)` |
| `select` | `border` | `1px solid #45475a` | `1px solid var(--select-border)` |
| `.panel + .panel` | `border-left` | `1px solid #313244` | `1px solid var(--border)` |
| `.panel-label` | `color` | `#6c7086` | `var(--text-muted)` |
| `.panel-label` | `background` | `#181825` | `var(--bg-surface)` |
| `.panel-label` | `border-bottom` | `1px solid #313244` | `1px solid var(--border)` |
| `textarea` | `background` | `#1e1e2e` | `var(--bg)` |
| `textarea` | `color` | `#cdd6f4` | `var(--text)` |
| `#output` | *(no color props — already inherits)* | — | — |
| `#status` | `background` | `#181825` | `var(--bg-surface)` |
| `#status` | `border-top` | `1px solid #313244` | `1px solid var(--border)` |
| `.json-key` | `color` | `#89b4fa` | `var(--syn-key)` |
| `.json-string` | `color` | `#a6e3a1` | `var(--syn-string)` |
| `.json-number` | `color` | `#fab387` | `var(--syn-number)` |
| `.json-bool` | `color` | `#cba6f7` | `var(--syn-bool)` |
| `.json-null` | `color` | `#f38ba8` | `var(--syn-null)` |
| `.json-bracket` | `color` | `#cdd6f4` | `var(--text)` |

`.status-ok` (`#a6e3a1`) and `.status-error` (`#f38ba8`) are left with fixed values — readable on both themes.

- [ ] **Step 3: Verify visually**

Open `index.html` in a browser. Confirm the page looks exactly as before — dark background, purple title, colored syntax highlighting. Paste some JSON and format it to confirm syntax colors are unchanged.

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "refactor: replace hardcoded colors with CSS custom properties"
```

---

### Task 2: Add GitHub Light variable overrides

Add the `html[data-theme="light"]` override block so the light theme is fully defined in CSS.

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add the light-theme override block**

Immediately after the closing `}` of the `html { … }` variable block from Task 1, insert:

```css
html[data-theme="light"] {
  --bg:            #ffffff;
  --bg-surface:    #f6f8fa;
  --border:        #d0d7de;
  --text:          #1f2328;
  --text-muted:    #8c959f;
  --text-dim:      #57606a;
  --accent:        #8250df;
  --btn-clear-bg:  #f6f8fa;
  --select-bg:     #f6f8fa;
  --select-border: #d0d7de;
  --syn-key:       #0550ae;
  --syn-string:    #1a7f37;
  --syn-number:    #953800;
  --syn-bool:      #8250df;
  --syn-null:      #cf222e;
}
```

- [ ] **Step 2: Verify light theme colors in DevTools**

Open `index.html` in a browser. Open DevTools, select the `<html>` element, and in the Styles panel add `data-theme: light` as an attribute (or run `document.documentElement.dataset.theme = 'light'` in the console). Confirm:
- Background switches to white/light grey
- Title color changes to purple (`#8250df`)
- Syntax colors update (keys become dark blue, strings dark green, etc.)
- Paste JSON and format — confirm highlighted output uses light-theme colors

Remove the attribute afterward (`delete document.documentElement.dataset.theme`).

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: add GitHub Light CSS variable overrides"
```

---

### Task 3: Add theme toggle button (HTML + CSS)

Add the pill toggle to the header and style it.

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add the toggle button HTML**

In the `<div class="controls">` block, add the button as the last child (after the Clear button):

```html
<button class="btn-theme" id="theme-toggle" onclick="toggleTheme()" aria-label="Toggle theme">
  <span class="theme-icon">☀</span>
  <span class="theme-knob"></span>
  <span class="theme-icon">🌙</span>
</button>
```

- [ ] **Step 2: Add the toggle CSS**

Inside `<style>`, after the existing `button:hover { opacity: 0.85; }` rule, add:

```css
.btn-theme {
  display: flex;
  align-items: center;
  gap: 4px;
  padding: 3px 6px;
  background: var(--btn-clear-bg);
  border: 1px solid var(--border);
  border-radius: 20px;
  color: var(--text);
  cursor: pointer;
  font-size: 11px;
}

.theme-icon { line-height: 1; }

.theme-knob {
  width: 12px;
  height: 12px;
  background: var(--text);
  border-radius: 50%;
  transition: transform 0.2s;
}

html[data-theme="light"] .theme-knob {
  transform: translateX(2px);
}
```

- [ ] **Step 3: Verify toggle appearance**

Open `index.html` in a browser. Confirm:
- Pill toggle appears at the right end of the header controls
- It shows ☀ · 🌙 with a round knob between the icons
- The pill blends with the other controls (same border style as the Clear button)
- `button:hover { opacity: 0.85; }` still applies on hover

- [ ] **Step 4: Commit**

```bash
git add index.html
git commit -m "feat: add theme toggle pill button to header"
```

---

### Task 4: Add JS theme init and toggle logic

Wire up theme persistence and the toggle function.

**Files:**
- Modify: `index.html`

- [ ] **Step 1: Add the theme init IIFE in `<head>`**

After the closing `</style>` tag (still inside `<head>`, before `</head>`), insert:

```html
<script>
  (function () {
    const saved = localStorage.getItem('theme');
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const theme = saved ?? (prefersDark ? 'dark' : 'light');
    if (theme === 'light') document.documentElement.dataset.theme = 'light';
  })();
</script>
```

This runs before the body renders, preventing a flash of the wrong theme on load.

- [ ] **Step 2: Add `toggleTheme()` to the existing `<script>` block**

Inside the existing `<script>` block at the bottom of `<body>`, add after the existing variable declarations (`const inputEl`, `outputEl`, etc.):

```js
function toggleTheme() {
  const isLight = document.documentElement.dataset.theme === 'light';
  if (isLight) {
    delete document.documentElement.dataset.theme;
    localStorage.setItem('theme', 'dark');
  } else {
    document.documentElement.dataset.theme = 'light';
    localStorage.setItem('theme', 'light');
  }
}
```

- [ ] **Step 3: Verify toggle interaction**

Open `index.html` in a browser. Test:
1. Click the toggle — theme switches between dark and light instantly
2. In light mode, the knob shifts slightly right; in dark mode it sits left
3. Reload the page — theme stays as last set
4. Open DevTools → Application → Local Storage → confirm `theme` key is set to `"light"` or `"dark"`

- [ ] **Step 4: Verify system preference default**

Test first-visit behaviour:
1. Run `localStorage.removeItem('theme')` in the console
2. In OS settings, switch to Light appearance
3. Reload — page should open in light theme
4. Switch OS to Dark appearance, clear localStorage again, reload — page should open in dark theme

- [ ] **Step 5: Verify formatter still works in both themes**

In light mode: paste `{"key": "value", "num": 42, "flag": true, "nothing": null}` and click Format. Confirm syntax highlighting renders correctly (blue keys, green strings, orange numbers, purple booleans, red null).

Repeat in dark mode.

- [ ] **Step 6: Commit**

```bash
git add index.html
git commit -m "feat: add theme persistence with localStorage and system preference"
```
