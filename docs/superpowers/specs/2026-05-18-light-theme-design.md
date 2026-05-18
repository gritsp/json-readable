# Light Theme Design

## Overview

Add a light theme (GitHub Light palette) to the JSON Formatter, toggled by a pill switch in the header. Theme preference is persisted in `localStorage` and defaults to the OS system preference on first visit.

## Color Tokens

All hardcoded color values in the CSS are replaced with CSS custom properties on `html`. Two variable sets are defined:

### Dark (default — existing Catppuccin Mocha)

```css
html {
  --bg:            #1e1e2e;
  --bg-surface:    #181825;
  --border:        #313244;
  --text:          #cdd6f4;
  --text-muted:    #6c7086;
  --text-dim:      #a6adc8;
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

### Light (GitHub Light)

```css
html[data-theme="light"] {
  --bg:            #ffffff;
  --bg-surface:    #f6f8fa;
  --border:        #d0d7de;
  --text:          #1f2328;
  --text-muted:    #8c959f;
  --text-dim:      #57606a;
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

Button accent colors (Format, Minify, Copy) keep their fixed values — they read well on both themes and swapping them adds complexity for no gain.

## Toggle UI

A pill toggle button is added as the rightmost item in the `.controls` div in the header.

```html
<button class="btn-theme" id="theme-toggle" onclick="toggleTheme()" aria-label="Toggle theme">
  <span class="theme-icon">☀</span>
  <span class="theme-knob"></span>
  <span class="theme-icon">🌙</span>
</button>
```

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

The knob slides right in light mode to indicate the active state.

## JS Logic

Two additions to the existing `<script>` block:

### Theme init IIFE (placed in `<head>`, after `<style>`, before `</head>` — runs before body renders to prevent flash)

```js
(function () {
  const saved = localStorage.getItem('theme');
  const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches;
  const theme = saved ?? (prefersDark ? 'dark' : 'light');
  if (theme === 'light') document.documentElement.dataset.theme = 'light';
})();
```

### Toggle function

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

No changes needed to `format()`, `highlight()`, `minify()`, or any other existing functions — they use CSS classes that automatically pick up the new variables.

## Files Changed

- `index.html` — only file in this project; all changes are contained within it.

## Out of Scope

- Per-theme button accent colors (Format/Minify/Copy stay fixed)
- Auto-switching on OS theme change at runtime (system preference is only read on first load)
