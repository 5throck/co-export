# Design: Skill-Graph Hash Platform Independence (fleet delivery)

- **Spec id**: 2026-11-30-skillgraph-hash-platform-independence
- **Date**: 2026-11-30
- **Status**: implemented
- **Upstream**: U-20261130-003 (L0 design: ai_workspace `docs/designs/2026-11-30-skillgraph-hash-platform-independence-design.md` — the fleet-facing summary below)
- **Affected**: `scripts/generate-skill-graph.ts` (v2.2.0 → v2.3.0), `scripts/lib/skill-graph-compat.ts` (v1.2.0 → v1.3.0) — delivered template scripts, byte-identical to `templates/common/scripts/`

## Problem

The PR branch's darwin-regenerated `docs/skill-graph.json` failed ubuntu CI (Documentation Audit → skill-graph drift gate): the SAME node ids appeared in both "Missing nodes" and "Extra nodes" — the committed `content_hash` differed from ubuntu's recomputation for unchanged slug-bearing files.

## Mechanism

The S2 variant-token hash compensation keyed its slug on `basename(ROOT)` — a checkout-directory artifact. Regeneration from a fresh worktree whose directory name is not the variant slug silently no-opped the compensation (the rewritten token never occurs), baking uncompensated hashes into the committed projection; every properly-named checkout (CI `<repo>/<repo>`, `Projects/<name>`) recomputes compensated hashes and fails the gate. Verified on `agents/customs-duty-drawback-specialist.md`: `contentHash(content, "co-export") = 3d22df26…` (compensated, what main carries and CI computes) vs `contentHash(content) = 6eaccc6b…` (what the PR branch had committed).

## Decision (delivered from the L0 template, v2.3.0/v1.3.0)

1. `resolveVariantName()` reads variant.json's string `name` field — a property of the repo, identical in every checkout; `basename(root)` stays only as fallback, then the legacy `isFleetProjectPath` probe.
2. Every output-affecting sort uses the exported `compareCodeUnit` comparator (ICU-independent); discovery scans sort entries before iterating; term edges emit in sorted order — regenerated projections are byte-stable across OS/ICU/filesystem iteration orders.
3. `normalizeForHash` folds lone-CR endings to LF (zero-shift hardening).

## Consequences

- Regeneration from any checkout shape produces identical hashes; PR #86's projection flips back to compensated values (11 slug-bearing nodes) and verifies on CI.
- No hash churn for correctly-named checkouts (main's committed values unchanged).
- Pinned at L0 by `tests/unit/skill-graph-hash-platform-stability.test.ts` (L0-only; fleet repos receive it on their next template upgrade).

## Verification

- Local: `bun scripts/generate-skill-graph.ts` + `bun scripts/verify-skill-graph.ts` green after applying the fixed scripts (247 nodes, 410 edges — same set, order/hash only where content dictates).
- CI: Documentation Audit must pass on the updated PR head.
