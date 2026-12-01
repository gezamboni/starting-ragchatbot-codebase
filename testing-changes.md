# testing_feature changes: dark/light theme toggle

## frontend/index.html
- Added a round icon button (`#themeToggle`, sun and moon SVGs) as the first child of `<body>`. It is fixed at the top-right.
- The button has `aria-label` and `aria-pressed`, updated by JS.
- Added an inline script in `<head>` that applies the saved theme (`localStorage`) to `<html data-theme>` before first paint, so there is no flash.
- Bumped the cache-busting query on `style.css` and `script.js` to `?v=10`.

## frontend/style.css
- Added a `[data-theme="light"]` block that overrides the CSS variables:
  - light backgrounds and surfaces
  - dark slate text
  - darker blue primary (#1d4ed8) for contrast
  - adjusted borders, focus ring and welcome colors
- Added new variables `--code-bg`, `--error-text`, `--success-text` and `--toggle-color`, with dark defaults in `:root`.
- Replaced hardcoded code-block background and error/success text colors with these variables, so they work in both themes.
- Added `.theme-toggle` styles: hover, `:focus-visible` ring, an icon rotate/fade animation, and `prefers-reduced-motion` support.
- Added a `.theme-transition` class that gives a 0.35s transition on color, background, border and shadow while switching.

## frontend/script.js
- Added `setupThemeToggle()`, called on DOMContentLoaded. On click it:
  - toggles `data-theme` on `<html>`
  - persists the choice in `localStorage`
  - briefly adds `.theme-transition`
  - updates the ARIA label
- The button is a native `<button>`, so Enter and Space work.

Not run in a browser or tested in this session.
