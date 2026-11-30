---
name: plan-s
description: >-
  project_sundown /plan-s — scope and done-when, no code. Part of /oneshot-s only.
disable-model-invocation: true
---

# plan-s

**Job:** think. **Not:** implement, review, or ship. No product code. No build/lint.

Same chat then **build** (no phase `.md` drops).

## 0. Fresh intent

One-sentence goal — contract for review-s / fix-s / sync-s / push-s.

## 1. Discover (minimum)

Follow `docs/AGENT-CONVENTIONS.md` **Discover** + monorepo paths (`packages/engine`, `packages/cli`, `apps/web`, `registry/`; `README.md`, `docs/LIVE.md`, `docs/JOURNAL.md` when relevant).

## 2. Output

Scope, **done when**, touch points, out of scope, risks, build constraints (§4).

## 3. Plan lean

Constraints, not line-by-line spec. **small** vs **wide**.

## 4. Carry into build (same chat)

From `docs/AGENT-CONVENTIONS.md` **Build constraints**, including:

- Only done-when. No drive-by refactors.
- **`packages/engine`** must not import Next.js or React.
- **No push `main`**; ship branch + PR via `/push-s`.
- UI: stale guards, unmount, no duplicate in-flight fetches on changed paths.
- No `npm run build` / lint until `/push-s`. ReadLints OK.

Done-when met → list changes, gaps, then `/review-s` (no self-review).