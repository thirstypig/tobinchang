# STATUS — tobinchang
Last updated: 2026-11-30
TL;DR: A placeholder home page for Tobin plus a beginner's manual for building the real site himself; nothing on the site has changed since July. The open pull request that adds the working rules is waiting on Jimmy's review.

## What it is
- Placeholder personal site for Tobin Chang, plus an operator's manual showing him how to build and run the site himself.
- Front page is an explicit placeholder ("The real site isn't built yet... it's Tobin's to build"), with an ideas panel (photos, reviews, a blog, projects, a "now" page, etc.), links to two other family sites, and a signed note about handing over the domain.
- `/howto` is a beginner's manual: GitHub account, Terminal, AI helper, the everyday edit/push loop, new pages, a prompt pack, troubleshooting, glossary.
- Light/dark theme toggle on both pages.

## Stack & hosting
- Static HTML/CSS with a little JS (`assets/theme.js`, `assets/manual.css`); no build step, no package manifest.
- GitHub Pages (custom domain tobinchang.com). No CI workflows.
- Local dev port 3130 (workspace port registry). No tests exist.

## URLs
- Live: https://tobinchang.com
- Manual: https://tobinchang.com/howto
- Repo: github.com/thirstypig/tobinchang

## Shipped recently
- 2026-11-11: Added STATUS.md for the claude.ai assistant.
- 2026-07-31: Link from "Uncle Jimmy" to jameschang.co/now.
- 2026-07-31: Signed note about handing the domain over to Tobin.
- 2026-07-31: Links out to two other family sites from the front page.
- 2026-07-31: Persistent link from the manual back to the front page.
- 2026-07-31: Light/dark toggle, ideas panel, and plainer manual copy.
- 2026-07-31: Placeholder front page and operator's manual.

## In progress
- PR #1, "docs: adopt the Vibe Coding Playbook" (https://github.com/thirstypig/tobinchang/pull/1): adds the playbook rules to CLAUDE.md, `docs/decisions.md`, a spec template, and `docs/setup-plan.md` (testing, module and logging plans; nothing installed). This STATUS.md handoff rides on the same PR. Awaiting Jimmy's review.

## Open issues / blockers
- No known bugs.
- The repo has no README of its own (the README on disk is a gitignored workspace copy).
- No automated tests; the setup plan proposes Playwright but nothing is installed.

## Next up
1. Tobin builds the real home page (the placeholder style block is marked for deletion when it lands).
2. Transfer the domain and hosting to Tobin when he's ready (no date set).
3. Optional: add Playwright checks per `docs/setup-plan.md`.

## Recent decisions
- 2026-11-30: Adopted the Vibe Coding Playbook, with its folder rules adapted to a no-build site (pages stay at their public paths, shared code in `assets/`). Why: a literal `/features` folder would change public URLs and add a build step.
- 2026-07-31: Plain static HTML with no build step or framework. Why: keeps the site editable by a beginner, which is the point of the manual.
- 2026-07-31: Workspace port-registry files stay local, never published. Why: they list every project and staging domain, and this is a public repo Tobin will own.

## Needs Jimmy
- Review and merge PR #1.
- Decide whether adding a `package.json` for Playwright tests is worth it in a repo meant to stay beginner-friendly (from `docs/setup-plan.md`).
