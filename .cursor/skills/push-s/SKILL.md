---
name: push-s
description: >-
  project_sundown /push-s — build, lint, branch, PR. Never main. Part of
  /oneshot-s.
disable-model-invocation: true
---

# push-s

**Job:** prove tree, **branch + PR**, never `main`. After `/sync-s`.

## 0. Prerequisites

Review-s **No findings**, sync-s done, goal true.

## 1. Toolchain

```bash
npm run build
npm run lint
```

Fail → fix-s/build, sync-s if needed, push-s again.

## 2. Git safety

No secrets in commit. **Never** `git push origin main`. **Never** `gh pr merge` unless Sid asks this turn. No `vercel --prod` / `npm publish` unless Sid asks this turn.

## 3. Stage this pass

`git status`; stage files for **this pass**. Kit passes include `.cursor/skills/*-s`, `.cursor/rules/sid-sundown.mdc`, `harness/`. Do not commit `.env`.

## 4. Ship

On a **feature branch** (not `main`): commit (1–2 sentences), `git push -u origin HEAD`, `gh pr create` or update existing PR.

## 5. Report

Toolchain, branch, commit, **PR URL**, production **pending Sid merge** (Vercel from `main` after merge). npm publish only if Sid asked for a CLI release this turn.