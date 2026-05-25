# Red Theme Design

**Date:** 2026-05-25  
**Status:** Approved

---

## Overview

Add a third "Deep Crimson" colour theme to the JSON Formatter, alongside the existing Dark (Catppuccin Mocha) and Light themes. The theme toggle becomes a 3-state labelled cycle button (dot + name) instead of the current sliding knob pill.

---

## Decisions Made

| Question | Decision |
|---|---|
| Palette direction | Deep Crimson — very dark red/maroon bg, warm rosy text, red/coral accents |
| Theme access | 3-way cycle: Dark → Red → Light → Dark |
| Action button colours | Unchanged (Format=purple, Minify=blue, Copy=green) |
| Toggle UI | Labelled cycle button: coloured dot + theme name, click to advance |

---

## Section 1 — CSS

### New red theme block

Add `html[data-theme="red"]` alongside the existing `html[data-theme="light"]` block:

```css
html[data-theme="red"] {
  --bg:            #1a0a0a;
  --bg-surface:    #110606;
  --border:        #3a1a1a;
  --text:          #cfa6a6;
  --text-muted:    #7c3f3f;
  --text-dim:      #a67070;
  --accent:        #e06c75;
  --btn-clear-bg:  #3a1a1a;
  --select-bg:     #3a1a1a;
  --select-border: #5a2a2a;
  --syn-key:       #e06c75;
  --syn-string:    #98c379;
  --syn-number:    #e5c07b;
  --syn-bool:      #c678dd;
  --syn-null:      #be5046;
}
```

### Toggle button CSS changes

- **Remove** `.theme-icon`, `.theme-knob`, and `html[data-theme="light"] .theme-knob` rules — no longer used.
- **Add** `.theme-dot` rule:

```css
.theme-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  display: inline-block;
  flex-shrink: 0;
}
```

- **Update** `.btn-theme` gap from `2px` to `6px`.

---

## Section 2 — JavaScript

### Theme array

Add at the top of the `<script>` block (before any function definitions):

```js
const THEMES = [
  { id: 'dark',  label: 'Dark',  dot: '#6c7086' },
  { id: 'red',   label: 'Red',   dot: '#e06c75' },
  { id: 'light', label: 'Light', dot: '#8250df' },
];
```

### `applyTheme(id)` — new function

Single source of truth for theme switching. Replaces the ad-hoc logic currently spread across `toggleTheme()` and the load-sync IIFE.

```js
function applyTheme(id) {
  const theme = THEMES.find(t => t.id === id) || THEMES[0];
  if (id === 'dark') delete document.documentElement.dataset.theme;
  else document.documentElement.dataset.theme = id;
  try { localStorage.setItem('theme', id); } catch (_) {}
  const btn = document.getElementById('theme-toggle');
  btn.innerHTML = `<span class="theme-dot" style="background:${theme.dot}"></span>${theme.label}`;
  btn.setAttribute('aria-label', `${theme.label} theme`);
}
```

### `toggleTheme()` — simplified

```js
function toggleTheme() {
  const cur = localStorage.getItem('theme') || 'dark';
  const idx = THEMES.findIndex(t => t.id === cur);
  applyTheme(THEMES[(idx + 1) % THEMES.length].id);
}
```

### Early-load `<script>` in `<head>`

Update to handle the third state (no logic change needed — any non-`dark` value sets `dataset.theme`):

```js
(function () {
  try {
    const saved = localStorage.getItem('theme');
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
    const theme = saved ?? (prefersDark ? 'dark' : 'light');
    if (theme !== 'dark') document.documentElement.dataset.theme = theme;
  } catch (_) {}
})();
```

### Load-sync IIFE at bottom of `<script>`

Replace the existing sync IIFE with a single `applyTheme()` call to initialise the button correctly:

```js
(function () {
  try {
    const saved = localStorage.getItem('theme') || 'dark';
    applyTheme(saved);
  } catch (_) {
    applyTheme('dark');
  }
})();
```

---

## Section 3 — HTML

### Toggle button

Replace the existing `<button class="btn-theme" ...>` with:

```html
<button class="btn-theme" id="theme-toggle" onclick="toggleTheme()" aria-label="Dark theme">
  <span class="theme-dot" style="background:#6c7086"></span>Dark
</button>
```

The inner content is overwritten on load by `applyTheme()`, so the inline values are just safe fallbacks for the brief moment before the script runs.

---

## Files Changed

| File | Change |
|---|---|
| `index.html` | CSS vars block, toggle CSS rules, button HTML, JS theme array + functions |

No new files. No build steps. Single-file app stays single-file.

---

## Out of Scope

- Action button colours do **not** change in the red theme (Format, Minify, Copy keep their existing purple/blue/green)
- No additional themes beyond the three defined
- No system preference detection for red (system only returns dark/light)
