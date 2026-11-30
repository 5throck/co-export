## Upgrade delivery

Auto-composed from `.claude/last-upgrade-delivery.json` at delivery time — this body describes exactly the merged content.

- Variant: co-export
- Template: 0.32.2 → 0.32.2
- Delivered: 53 file(s) at 2026-11-30T23:32:42.858Z

### Delivery footprint

- scripts/ — 45 file(s)
- docs/ — 4 file(s)
- (root) — 3 file(s)
- .github/ — 1 file(s)

### Decisions

- INFO: 173 / WARN: 106 / ERROR: 2

**Unresolved ERROR dispositions** (CONFLICT/TOMBSTONED: delivery skipped, project copy preserved; BEHAVIOR_REGRESSION: delivered, new sibling-test failure):
- `scripts/generate-skill-graph.ts` (SYNC_IF_NEWER: scripts/) — equal-version drift with no provenance (project-evolved since the last delivery) — CONFLICT disposition: restore SKIPPED, project copy preserved (a content change must bump the version template-side; re-run with --disposition adopt-template[=glob] to take the template copy)
- `scripts/lib/skill-graph-compat.ts` (SYNC_IF_NEWER: scripts/) — project-evolved since the last delivery AND template changed — CONFLICT disposition: delivery SKIPPED, project copy preserved

_Full inventory: `.claude/last-upgrade-delivery.json` (dev-sync Step 3.9 auto-E5 diff attribution; ERROR dispositions block auto-E5 until resolved)._
