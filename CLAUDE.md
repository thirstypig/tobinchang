# CLAUDE.md

## Status file

STATUS.md is read by Jimmy's claude.ai assistant as the source of truth. Whenever a change affects scope, stack, hosting, URLs, shipped features, open bugs, or next phases, update STATUS.md and its Last updated date in the SAME commit.

## Status handoff

At the end of every session where anything changed (code, decisions, or plans), update STATUS.md: bump Last updated, rewrite the TL;DR, move finished items to Shipped recently, and refresh In progress / Next up / Needs Jimmy. Commit it with the session's other changes and push. Never put secrets, API keys, env values, passwords, or client/patient personal details in STATUS.md. Assume this file is public.

## Vibe Coding Playbook (added 2026-11-30)

The sections below were added from the owner's Vibe Coding Playbook. Everything
above this heading predates it and still applies.

### Project
- Stack: hand-written static HTML/CSS with a little vanilla JS (`assets/theme.js`, `assets/manual.css`). No build step, no `package.json`, no dependencies.
- Pages: `index.html` (placeholder front page) and `howto/index.html` (operator's manual). Hosted on GitHub Pages (`CNAME` = tobinchang.com, `.nojekyll`). No CI workflows.
- Run locally: `python3 -m http.server 3130` from the repo root, then open http://localhost:3130 (port 3130 per the workspace port registry).
- Tests: none exist and no test runner or Playwright is installed. See `docs/setup-plan.md` for the plan.

### Communication rules
- End every task with a summary of 5 lines or fewer: what changed, what was tested and how, what is NOT tested, risks, and decisions needed from me.
- Don't dump long logs or full files unless I ask.
- When you need my input, ALWAYS use the AskUserQuestion tool. Never ask open-ended questions in chat.
- Before any non-trivial change, state your assumptions in one line. Ask first if a wrong guess would waste real time.
- Start bigger tasks in plan mode.

### Testing rules
- Before building a feature, turn each acceptance criterion in the spec into a test, and show me the test list first.
- Tests must fail before the feature exists and pass after it's built.
- Never edit a test just to make it pass without telling me why.
- Every user-facing feature or page change needs a Playwright check of its main flow. (Playwright is not installed yet; see `docs/setup-plan.md`.)
- Run the full test suite and show me the results before saying a task is done.

### Architecture rules
Adapted for a no-build static site (see `docs/decisions.md`):
- Each page lives at the path GitHub Pages serves it from (`index.html`, `howto/index.html`, `<name>/index.html`). Never move an existing page to restructure the code; that changes its public URL.
- Page-specific styles and scripts stay with that page (inline or in a file named for it). Shared styles and scripts go in `assets/` and nowhere else.
- Don't reach into another page's markup or page-specific code; if two pages need the same thing, move it into `assets/`.
- Ask me before changing anything outside the current page or feature, including anything in `assets/`, which every page loads.
- New features get a new page or a new file, not more code added to an existing one.

### Workflow rules
- Commit after every working step with a clear message.
- Before finishing, list the files you touched and what else could be affected.
- Never put secrets in code. Use .env, and make sure it's in .gitignore.
- Add logging to new features. (No server here: in practice this means `console` diagnostics in development only; see `docs/setup-plan.md`.)
- Read /docs/decisions.md before changing architecture, and add a line for each new decision.

### Second-opinion review
- When I ask for a review, review as if you didn't write the code. Report only bugs, security holes, or data-loss risks, each tied to a spec requirement or a failing test. No style nitpicks.
- External reviewers (like Codex) are read-only. Only Claude Code edits code.

### Lessons learned
- 2026-11-30: Asked an open-ended question in chat instead of using AskUserQuestion. Every question goes through the tool.
