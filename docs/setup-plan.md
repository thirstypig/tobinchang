# Setup plan (2026-11-30)

Plans only. Nothing here has been installed or executed.

## Audit snapshot

- Stack: static HTML/CSS plus two small assets (`assets/theme.js`, `assets/manual.css`). No build, no `package.json`, no CI.
- Structure: `index.html` (front page), `howto/index.html` (manual), `assets/` (shared), `docs/`.
- Tests: none. No test runner, no Playwright.
- Secrets: none found in tracked files. `.env` was not in `.gitignore`; added.
- Logging: none (expected for a static site).

## Testing plan

Tools to install (this adds the repo's first `package.json`, as a dev-only
dependency; the site itself stays build-free):

- `@playwright/test`, run against `python3 -m http.server 3130`, wired with Playwright's `webServer` option.
- Optional later: a link checker (for example `linkinator`) for the outbound family-site links.

First flows to cover with Playwright, in priority order:

1. Front page loads, the placeholder heading and the ideas panel render, and there are no console errors.
2. Theme toggle: clicking it switches light/dark, the choice persists across a reload, and it works on both `/` and `/howto/`.
3. Navigation: the front page links to `/howto/`, and the manual's persistent link returns to the front page.
4. Outbound links (the two family sites and jameschang.co/now) have the expected `href`s.
5. The manual's in-page section navigation scrolls to each section anchor.

Trade-off to decide: adding `package.json` and `node_modules/` to a repo meant
to stay beginner-friendly. Keep the test tooling clearly separate (for example
under `tests/`) so Tobin can ignore it.

## Module isolation plan

There is no app code to split into modules. The current mapping is already the
isolated shape for a static site:

- "Feature" = a page folder (`/`, `/howto/`). Each keeps its own markup and page-specific styles.
- "Shared" = `assets/`.

Migration order, lowest risk first (only if it turns out to be worth doing):

1. Move any inline page-specific `<style>`/`<script>` blocks that two pages duplicate into `assets/`.
2. Leave page paths untouched; never move `index.html` files, since that changes public URLs.

What could break: theme toggle behavior if `theme.js` load order changes;
relative asset paths in `howto/index.html` if files move.

## Logging plan

There is no server, so there is nothing to log server-side and no backend
should be added for it. Realistic options:

- Development: `console` diagnostics in `theme.js` behind a debug check, removed or silent in production.
- Production, at most: client-side error reporting (for example `window.onerror` posting to a third-party service). Not recommended for this site right now: it adds a third-party script and a privacy disclosure for very little value.
- GitHub Pages deploy status is visible in the repo's Pages settings; that is the only "build log" this site has.
