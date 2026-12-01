# Frontend changes: light/dark theme toggle

## `frontend/index.html`
- Added a round icon button (`#themeToggle`) with sun and moon SVGs, fixed at the top-right of the page. It is a real `<button>` with an `aria-label` that changes with the theme, and `aria-pressed`, so it works with the keyboard (Tab, Enter, Space).
- Added a small inline script in `<head>` that sets `data-theme` on `<html>` before first paint. It uses the saved choice from `localStorage`, otherwise the OS `prefers-color-scheme`. This avoids a flash of the wrong theme.
- Bumped the cache-busting query strings for `style.css` and `script.js` to `?v=11`.

## `frontend/style.css`
- Dark values stay in `:root`. Added a `[data-theme="light"]` block that overrides the same CSS variables (light backgrounds, dark text, darker blue primary for contrast, lighter borders and surfaces).
- New variables replace hardcoded colors so both themes work: `--code-bg`, `--link-hover-text`, `--error-text`, `--success-text`, `--card-shadow`. Also fixed `var(--primary)` (undefined) to `var(--primary-color)` in blockquotes.
- Added `color-scheme` per theme so native scrollbars and form controls match.
- Added `.theme-toggle` styles, with hover and `:focus-visible` states. The sun and moon icons cross-fade and rotate when toggling.
- Added a `.theme-transition` rule that animates background, text, border and shadow colors over 0.3s. It is only active briefly during a toggle, so it doesn't slow other interactions.

## `frontend/script.js`
- Added `setupTheme()`, called on `DOMContentLoaded`. It syncs the button state, toggles `data-theme` on `<html>` on click, saves the choice to `localStorage`, and adds and removes the `theme-transition` class around the change.
