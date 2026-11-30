# Harness kit journal

**Kit history only** — not a product session log. Use each repo’s `docs/JOURNAL.md` (or repo equivalent) for shipped features.

**Rules:** Newest first. **Never edit** an old entry; add a correction as a new entry. Kit version is the header in `HARNESS.md`. Other repos copy shared files; Sundown pins live in `docs/AGENT-CONVENTIONS.md`.

---

## 3.3.2 — 2026-11-30

- **Ship policy (both canonical repos):** `/push-s` = **branch + PR only**. Agents **never** push or merge `main` unless Sid asks this turn. Always-on rule in `.cursor/rules/*.mdc`.

## 3.3.1 — 2026-11-30

- **Canonical repo:** dropped `LOCAL.md` and `VERSION`; pins in `docs/AGENT-CONVENTIONS.md`. Product repos still ship `harness/LOCAL.md`.

## 3.3 — 2026-11-30

- **Skills:** `.cursor/skills/*-s` + `sid-site.mdc`. Agent-scheduled kit; phase `.md` files retired here.
- **Canonical:** this repo owns kit version; other repos copy skills + index, keep `LOCAL.md`.

## 2.1 — 2026-11-30

- **Production:** Ship with **`git push`** to **`main`**; host auto-deploy (e.g. Vercel from GitHub). **Do not** run `vercel --prod` unless Sid asks that turn (CLI deploy exception).
- **Pins:** Repo discover, toolchain cwd, safety, and extra deploy steps (Convex, npm publish, etc.) live in **`LOCAL.md`** — not in shared phase files.
- **Versioning:** Harness behavior changes land in **siddharth_venkatesh** first (`VERSION` bump + new journal entry here), then copy shared files. Do not edit journal entries in place.

## 2.0 — 2026-11-17 (backfill)

- Flow: **`PLAN → Cursor Build → REVIEW ⇄ FIX → SYNC → PUSH`**
- Toolchain only on **PUSH**; adversarial **REVIEW**; no **`IMPLEMENT.md`**
- **SYNC** = docs + goal truth; **PUSH** = build/lint + git + production