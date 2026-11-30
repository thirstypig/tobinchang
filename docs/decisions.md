# Architecture decisions

One line per decision, newest at the bottom. Read this before changing the
architecture, and add a line for each new decision.

- 2026-07-31: Plain static HTML/CSS/JS with no build step, no package manifest and no framework, hosted on GitHub Pages. Keeps the site editable by a beginner (Tobin), which is the point of the `/howto` manual.
- 2026-07-31: Shared assets (`assets/theme.js`, `assets/manual.css`) are the one shared location; pages are `index.html` files in folders so each folder is a clean public URL.
- 2026-07-31 (inferred from `.gitignore`): Workspace port-registry copies (`MASTER-PORTS.md`, `PORTS.md`, `README.md`) stay local and are never published from this public repo.
- 2026-11-30: Adopted the Vibe Coding Playbook. Its "features in /features/<name>, shared code in /shared" rule was adapted to this no-build site: pages stay at their served paths, shared code lives in `assets/`, and a new feature gets a new page or file. A literal `/features` folder would change public URLs and add a build step this site deliberately avoids.
