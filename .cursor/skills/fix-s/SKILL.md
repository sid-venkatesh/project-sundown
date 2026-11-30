---
name: fix-s
description: >-
  project_sundown /fix-s — patch surviving review-s findings. Part of /oneshot-s.
disable-model-invocation: true
---

# fix-s

**Job:** narrow generator. **Not:** re-plan, not ship.

Surviving review-s rows only. No scope creep.

## 1. Order

High → medium → low (one-liners). Disagree → **Skipped** + reason.

## 2. Rules

- Smallest diff per finding.
- Re-check runtime on changed UI / scan paths.
- No `npm run build` / lint until `/push-s`. ReadLints OK.

## 3. Report

**Fixed** / **Skipped** / **Still open**.

**Next:** `/review-s`. No sync-s/push-s until **No findings**. After 3 review⇄fix loops, stop and report.