# AGENTS.md

## Default Execution Model
- ChatGPT direct GitHub work is the default route for planning, code, content, documentation, branches, commits, pushes, and PR preparation.
- Use one ChatGPT chat for small, scoped, reversible work.
- Use a separate ChatGPT Reviewer chat for production-facing or medium-risk work.
- Use Codex only when a local dev server, browser automation, screenshots, complex testing, broad debugging, or large refactoring is materially required.
- Gemini and other third-party or weak substitute models are not default workflow tools.

## Project Rules
- Prefer minimal targeted changes.
- Read current files before editing.
- Do not invent business facts, prices, services, credentials, routes, selectors, APIs, or dependencies.
- Do not perform broad redesign, cleanup, or publication without explicit scope.

## Git and Review Safety
- Work in a dedicated branch.
- Never modify `main`, merge, publish, roll back, force-push, delete, or perform destructive operations without explicit owner authorization.
- Builder must report base SHA, head SHA, changed files, checks, unverified behavior, and risks.
- Reviewer checks the actual GitHub diff and returns `ACCEPT`, `TARGETED CORRECTION`, or `REJECT`.

## External Model Policy
- Do not route ordinary work to Gemini, OpenCode, Telegram agents, or other third-party models.
- Any exception requires a unique capability reason and explicit owner approval.
