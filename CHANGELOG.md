# Changelog

All notable changes to this project will be documented in this file.


## [Unreleased]
- **[2026-12-26]**: chore(upgrade): template sync v0.37.0 (19 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.37.0)

- **[2026-12-18]**: chore(upgrade): template sync v0.35.1 (23 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.35.1)

- **[2026-12-17]**: fix(hooks): dedupe Claude/Gemini hook registrations and resolve every hook script command through `${CLAUDE_PROJECT_DIR:-.}` (T-20261215-002).
- **[2026-12-16]**: chore(upgrade): template sync v0.34.0 (23 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.34.0)

- **[2026-12-06]**: chore(upgrade): template sync v0.33.0 (17 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.33.0)

- **[2026-12-06]**: chore(upgrade): template sync v0.32.2 (21 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.32.2)

- **[2026-12-02]**: docs(project): fill `docs/project.md` Description and Type (`cli`) scaffold placeholders (T-20261202-003).
- **[2026-12-02]**: fix(scripts): point `package.json` `test` at `bun scripts/test-runner.ts all` instead of the empty integration suite (T-20261202-002).
- **[2026-12-01]**: **Added**: `test-suites.json` — ADR-0106 project-owned test manifest (T-20261129-007 fleet adoption sweep; PM ruling: declared = discovered today, no behavior change). Empty declared-suite set: the repo's real layout is exactly the fleet baseline (flat `scripts/tests/*.test.ts`) plus, where present, the auto-run builtin `unit` (`tests/unit`), so `bun scripts/test-runner.ts all` now provably discovers every real test and fails closed on regressions.
- **[2026-11-30]**: docs(context): co-export graduation context-sync follow-up — `docs/co-export.context.md` Status line corrected `beta (Phase A prototype)` → `stable` and the version-footer chain converged v1.1 → v1.4 to the template source (v1.2 Phase 5-6 `/sync` dispatch wording, v1.3 platform lifecycle mirror rows, v1.4 status fix; the 2026-11-30 graduation pass PR #2282 registered the mirror rows template-side but the delivered copy missed the whole chain), plus the Skills section drift the upgrade footer-sync would deliver (9 → 11 domain skills, SKILLS.md registry pointer, `roo-qualification-worksheet` + `landed-cost-calculation` rows, platform lifecycle mirrors note) and the Computational Integrity section; Template Provenance block preserved. Template-side twin lands in the workspace-root docs-reconcile PR. | automation-engineer |
- **[2026-11-29]**: docs(readme): refresh README.md + README_ko.md to current capabilities (T-20261129-027) — What's New (2026-11) block, 17 domain skills + 6 Korea public-data skills grouped inventory, automation/scripts overview, testing & CI surface, documentation map; fixed phantom reference to project-local variant-governance-rules.ts (L0-only); EN/KO hash-sync updated.

- **[2026-11-27]**: chore(upgrade): template sync v0.31.0 (34 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.31.0)

- **[2026-11-18]**: chore(upgrade): template sync v0.30.0 (293 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.30.0)

- **[2026-11-01]**: chore(upgrade): template sync v0.27.0 (30 file(s) delivered; engine-scaffolded — edit or merge before commit; see templates/CHANGELOG.md v0.27.0)

### Added

- **[2026-09-02]**: `k-kosis` skill (Korean Statistical Information Service / KOSIS OpenAPI) — promoted from `co-pitch/skills/k-kosis`, registered in `skills/SKILLS.md` (scope: common, l2_propagate).


### Changed

- **[2026-09-03]**: skills: k-opendata 1.0.0 → 1.2.0 — documented and live-tested the remaining 4 Korea Customs Service trade-statistics endpoints (`Itemtrade`, `nationtrade`, `Newtrade`, `sidotrade`); confirmed the `hsCd`/`hsCode` field-name inconsistency between sibling endpoints, the trailing `총계` aggregate-row behavior on range queries, the world-total resolution via `getNewtradeList` (no country/HS parameter), and a per-dataset `활용신청` gap (`sidotrade` returns error 30 despite a working portal-wide key).

### Fixed

- **[2026-09-02]**: `agents/pm.md` — removed the 5-line `lifecycle:` frontmatter block (L0-only field, forbidden in L1 by `audit.ts`'s L1 pm.md check). Pre-existing defect left on main since #605; surfaced as a blocking FAIL during the co-hr promotion gate and cleared under that PR (single-root-PR pattern per #605 precedent). Restores ADR-0033 extends-pattern conformance; no other content touched.

### Removed


