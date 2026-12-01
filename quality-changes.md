# Quality feature: dark/light theme toggle

Files changed (all in `frontend/`):

- `index.html`
  - Added an icon-only toggle button (`#themeToggle`, sun + moon SVGs) at the top of `<body>`.
  - Added an inline `<head>` script that sets `data-theme` on `<html>` before first paint. It uses the saved choice from `localStorage`, else the OS `prefers-color-scheme`, else dark.
  - Bumped the CSS/JS cache-busting query to `?v=10`.
- `style.css`
  - Dark values stay in `:root`. Added a `[data-theme="light"]` block that overrides the variables: light background and surface, dark slate text, adjusted borders, and focus ring. Primary blue is kept (white on `#2563eb` is about 5.2:1, and `#475569` secondary text on white is about 7.5:1).
  - New variables `--code-bg`, `--error-text`, `--success-text` and `--welcome-shadow` replace hardcoded dark-only colors.
  - Fixed `blockquote` using the undefined `--primary` (now `--primary-color`).
  - `.theme-toggle`: fixed top-right, 44px circle, hover and `:focus-visible` ring. The sun and moon icons cross-fade and rotate.
  - `html.theme-transition` applies a 0.35s color/background/border transition, only for the moment of switching, so other animations aren't affected.
- `script.js`
  - `setupThemeToggle()`: toggles `data-theme`, persists it in `localStorage`, updates `aria-label` and `aria-pressed`, and adds/removes the transition class.

Accessibility: the toggle is a native `<button>`, so Enter and Space work and it is tabbable. It has a dynamic `aria-label` and `aria-pressed`, and the icons are `aria-hidden`.

Not browser-tested; the changes were only checked by reading the code.
