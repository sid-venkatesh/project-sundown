# Harness (canonical index)

**Version:** 3.3 · **Changelog:** [JOURNAL.md](./JOURNAL.md)

Kit source: [siddharth_venkatesh](https://github.com/sid-venkatesh/siddharth_venkatesh). Repo pins: [`docs/AGENT-CONVENTIONS.md`](../docs/AGENT-CONVENTIONS.md).

## Start

```
/oneshot-s
Goal: …
Done when: …
```

## Skills (`.cursor/skills/`)

| Phase | Invoke |
|-------|--------|
| Orchestrator | `/oneshot-s` |
| Plan | `/plan-s` |
| Build | Same chat after `/plan-s` (see [docs/AGENT-CONVENTIONS.md](../docs/AGENT-CONVENTIONS.md)) |
| Review | `/review-s` |
| Fix | `/fix-s` |
| Sync | `/sync-s` |
| Push | `/push-s` |

3× review⇄fix max. Rule: `.cursor/rules/sid-sundown.mdc`.

**Ship:** `/push-s` = **branch + PR only** — agents never push or merge `main` unless Sid asks this turn.