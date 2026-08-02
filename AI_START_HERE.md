# AI Start Here — Nail Studio

## Purpose
Deterministic entrypoint for a fresh session working on `proaiexpert/nail-studio`.

## Required First Actions
1. Fetch current `main` and record SHA.
2. Read `AGENTS.md`.
3. Read `AI_CURRENT_HANDOFF.md`.
4. Read `README.md` when present.
5. Read only task-specific files named by the owner.

## Role Selection
- Strategy or architecture → `Control`.
- Implementation → `Builder`.
- Audit or comparison → `Reviewer`.
- Merge/publication → `Publisher`, only when explicitly authorized.
- Ambiguous request → `Control`, read-only.

## Project Invariants
- Do not invent business facts, prices, services, credentials, locations, claims, APIs, or dependencies.
- Prefer minimal scoped changes.
- Do not treat experimental content as approved production truth.

## Risk Routing
- Tier 1: one ChatGPT chat for small scoped work.
- Tier 2: separate Builder and Reviewer chats for production-facing or medium-risk work.
- Tier 3: Codex only when local runtime, browser automation, complex testing, broad debugging, or a large refactor is materially required.

## First Response Contract
Report repository, role, risk tier, main SHA, files read, current state, task interpretation, branch, permissions, blockers, and next action before editing.

## Handoff Rule
After meaningful merged work, update `AI_CURRENT_HANDOFF.md`.
