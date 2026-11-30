---
name: sync-s
description: >-
  project_sundown /sync-s — docs after review-s passes. Part of /oneshot-s.
disable-model-invocation: true
---

# sync-s

**Job:** docs + goal truth. **Not:** ship gate.

After **No findings**. No build/lint.

## 0. Goal check

Goal fully true? Else back to fix-s/build.

## 1. Docs (if behavior changed)

Per `docs/AGENT-CONVENTIONS.md` **Sync docs**:

| Change | Update |
|--------|--------|
| Routes, APIs, env, CLI or web | `README.md`, `docs/LIVE.md`, `.env.example` |
| Agent conventions | `docs/AGENT-CONVENTIONS.md` |
| Session note | `docs/JOURNAL.md` (prepend) |

Do not edit `.cursor/skills/*-s` or `harness/` unless Sid asked.

## 2. Report

Goal pass/fail; docs touched or **none**.

**Next:** `/push-s`.