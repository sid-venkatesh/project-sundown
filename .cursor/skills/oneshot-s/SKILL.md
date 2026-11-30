---
name: oneshot-s
description: >-
  Sundown kit — full plan→PR in one chat (/oneshot-s). For project_sundown only.
  Not Cursor /goal or /review.
disable-model-invocation: true
---

# oneshot-s (orchestrator)

Kit **3.3**. Index: `harness/HARNESS.md`. Repo pins: `docs/AGENT-CONVENTIONS.md`.

One message: goal + done-when. Todo list:

1. `/plan-s` then **build** (plan-s §4 + conventions)
2. `/review-s` (prefer fresh subagent)
3. `/fix-s` if needed — max **3** review⇄fix rounds
4. `/sync-s` after **No findings**
5. `/push-s`

Not Cursor `/goal` or built-in `/review`.

Safety: **no push `main`**, no `vercel --prod` / `npm publish` unless Sid asks this turn, no localhost fetch, no hosted KV burn unless asked (`docs/AGENT-CONVENTIONS.md`).