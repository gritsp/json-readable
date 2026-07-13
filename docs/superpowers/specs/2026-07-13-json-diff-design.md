# Structural JSON Diff — Design

**Date:** 2026-07-13
**Status:** Approved

## Summary

Add a structural (semantic) diff feature to the single-file JSON formatter. The
user compares two JSON documents (A and B) and sees a flat, path-based list of
differences — added, removed, and changed keys — that ignores whitespace and
key-order noise.

## Goals

- Compare two JSON documents by structure/value, not by text.
- Present differences as a compact, color-coded path list.
- Fit the existing single-file, zero-dependency architecture and Catppuccin-based
  theming (dark/light/red).

## Non-goals (v1)

- Text/line-based diff (git-style).
- Side-by-side highlighted tree view.
- Smart array matching (keyed-by-id / LCS). Arrays compare positionally in v1.

## UI / Layout

A new **Diff** button in the header toggles between two modes:

- **Format mode** (existing): single Input textarea → Output panel. Unchanged.
- **Diff mode**: the panels area shows **two input textareas side by side**
  (labelled *Input A* and *Input B*), with a **third, scrollable results panel
  stacked below** them.

Requirements:

- The results panel reuses `#output`'s styling treatment (`overflow: auto`,
  monospace, padding). It MUST NOT render into `#status` (which is
  `min-height: 28px` and would overflow).
- Toggling **Diff** again (or a **Format** button) restores Format mode.
- Mode switching only changes which panels are visible; input contents are
  preserved where practical.

## Diff Algorithm — `diffJson(a, b)`

1. **Independent unwrap.** Each side is run through the existing `deepParse`
   (unwrap double-encoded JSON strings, up to 10 layers) before comparison. This
   matches `format()`'s behavior so two semantically-identical-but-differently-
   wrapped payloads do not show spurious diffs. (Note: `minify()` deliberately
   does *not* use `deepParse`; diff intentionally does, matching `format()`.)
2. **Recursive walk** producing a flat array of change records:
   `{ type: 'add' | 'remove' | 'change', path, oldVal, newVal }`.
3. **Objects**: compared by key.
   - Key in B but not A → `add`.
   - Key in A but not B → `remove`.
   - Key in both, values differ → recurse or `change`.
4. **Arrays**: compared **positionally by index** (v1 rule). Extra indices in B
   are `add`, extra in A are `remove`, differing elements at the same index are
   compared/recursed. Path notation: `tags[2]`.
5. **Type changes** (e.g. `30 → "30"`, object → array, array → scalar) are
   reported as a single `change` at that path (no attempt to recurse across
   mismatched types).
6. **Leaf equality**: primitives compared with strict equality after type check.
   `null` is a value, not "absent".
7. **Path format**: dot for object keys (`user.age`), bracket for array indices
   (`tags[2]`), combined (`user.roles[0]`). Root-level path shown as the key
   itself.

## Results Rendering

- One line per change record, in a fixed order (grouped or in traversal order —
  traversal order is acceptable for v1).
- Prefix + color, using **existing CSS custom properties only** (no hardcoded
  hex), so it works across dark/light/red themes:
  - `+ path: <value>` → add → `--syn-string` (green)
  - `- path: <value>` → remove → `--syn-null` (red)
  - `~ path: <old> → <new>` → change → `--syn-number` (orange)
- **HTML escaping (required, correctness):** every value and path segment is
  HTML-escaped (`&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`) before being inserted
  via `innerHTML`, mirroring `highlight()`. A string value can contain `<`, which
  would otherwise break rendering and allow HTML injection.
- **Value display:** scalars shown via `JSON.stringify(value)` (so strings keep
  their quotes). Whole added/removed subtrees (objects/arrays) shown via compact
  `JSON.stringify(value)`, **truncated** with an ellipsis if longer than a set
  limit (e.g. 80 chars).

## Status Bar

- Success summary: `Valid • 3 changed, 1 added, 1 removed`.
- No differences: `No differences — A and B are structurally equal`.
- Uses existing `setStatus(msg, ok)` and `status-ok` / `status-error` classes.

## Error Handling

- If a side is invalid JSON, report **which side** failed:
  `Error in A: <parser message>` (and likewise for B; if both fail, report A).
- If either side is empty: `Paste JSON into both A and B to compare.`
- Errors clear the results panel and use `status-error`.

## Testing

Manual (no test harness exists; open `index.html` in a browser):

- Identical objects (differently formatted / reordered keys) → No differences.
- Added key, removed key, changed scalar value.
- Nested object change (`user.address.city`).
- Array element change by index; array length differences.
- Type change (`30` vs `"30"`; object vs array).
- Double-encoded JSON on one side only → unwrapped, compared equal to plain.
- Value containing `<script>`/`<`/`&` → rendered escaped, not executed.
- Invalid JSON in A only, in B only, in both → correct side reported.
- Empty A and/or B.

## Future extensions (out of scope)

- Side-by-side highlighted tree view.
- Smart array matching (keyed-by-id, LCS).
- Copy-diff-as-text / export.
