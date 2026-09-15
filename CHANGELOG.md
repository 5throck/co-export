# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased] 2026-09-01

- **[2026-09-15]**: chore(upgrade): synced template infrastructure via `upgrade-project.ts` (workspace common v0.6.0) — refreshed scripts, agent/skill mirrors (`.claude/`, `.gemini/`, `.codex/`, `.agents/`), `docs/context.md`, `AGENTS.md`, `.githooks/`, and `docs/workspace-schema.json` to pick up governance and lifecycle fixes landed upstream since the last upgrade at the same recorded template version.

- **[2026-09-02]**: docs: design-foundation.md §2b — design process pipeline (principles→tokens→style guide→icons→components→patterns→screens) and design-phase gate; style-neutral (ADR-0066)
- **[2026-09-02]**: docs/_templates: design-review-checklist-template.md added
- **[2026-09-02]**: skills: k-dart 2.0.0 → 2.1.0 — corp_code fallback chain with company.json cross-validation, financial account normalization + summation integrity checks, CFS→BFS fallback, disclosure search presets, shareholder signal, source-document text extraction, shared fetch gate (concurrency/backoff/daily budget)

## [Unreleased]

### Added
- **[2026-09-02]**: `k-kosis` skill (Korean Statistical Information Service / KOSIS OpenAPI) — promoted from `co-pitch/skills/k-kosis`, registered in `skills/SKILLS.md` (scope: common, l2_propagate).

### Changed
- **[2026-09-03]**: skills: k-opendata 1.0.0 → 1.2.0 — documented and live-tested the remaining 4 Korea Customs Service trade-statistics endpoints (`Itemtrade`, `nationtrade`, `Newtrade`, `sidotrade`); confirmed the `hsCd`/`hsCode` field-name inconsistency between sibling endpoints, the trailing `총계` aggregate-row behavior on range queries, the world-total resolution via `getNewtradeList` (no country/HS parameter), and a per-dataset `활용신청` gap (`sidotrade` returns error 30 despite a working portal-wide key).
### Fixed
- **[2026-09-02]**: `agents/pm.md` — removed the 5-line `lifecycle:` frontmatter block (L0-only field, forbidden in L1 by `audit.ts`'s L1 pm.md check). Pre-existing defect left on main since #605; surfaced as a blocking FAIL during the co-hr promotion gate and cleared under that PR (single-root-PR pattern per #605 precedent). Restores ADR-0033 extends-pattern conformance; no other content touched.
### Removed
