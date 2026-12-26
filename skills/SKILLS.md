# Skills Index — co-export

This directory contains variant-specific skills for the `co-export` template.

## Available Skills

| Skill | Directory | Purpose |
|-------|-----------|---------|
| customs-duty-drawback-workflow | `customs-duty-drawback-workflow/` | customs-duty-drawback-workflow skill |
| export-control-screening | `export-control-screening/` | export-control-screening skill |
| foreign-regulation-monitoring | `foreign-regulation-monitoring/` | foreign-regulation-monitoring skill |
| fta-origin-determination | `fta-origin-determination/` | fta-origin-determination skill |
| halal-certification-workflow | `halal-certification-workflow/` | halal-certification-workflow skill |
| hs-classification-workflow | `hs-classification-workflow/` | hs-classification-workflow skill |
| landed-cost-calculation | `landed-cost-calculation/` | landed-cost-calculation skill |
| logistics-coordination | `logistics-coordination/` | logistics-coordination skill |
| market-entry-strategy | `market-entry-strategy/` | market-entry-strategy skill |
| roo-qualification-worksheet | `roo-qualification-worksheet/` | roo-qualification-worksheet skill |
| trade-documentation-checklist | `trade-documentation-checklist/` | trade-documentation-checklist skill |

## Usage

Skills are invoked by the PM orchestrator or by individual agents using the trigger phrases defined in each `SKILL.md` file.

See [`agents/README.md`](../agents/README.md) for the full workflow and agent handoff chain.

---

*Maintained by: co-export variant team*
| `accessibility-audit` | 1.1.2 | active | pm | 2026-11-27 | — | Promoted from co-design (L2-as-basis per ADR-0068 plan): automated WCAG 2.1 AA audits via axe-core |
| `agent-lifecycle-manager` | 1.4.0 | active | pm | 2026-11-06 | — | PM-led hiring/firing workflows + skill attach/detach rules |
| `api-documentation` | 1.0.2 | active | pm | 2026-07-19 | — | Promoted from co-work/co-safety duplicate copies — generic REST/GraphQL/SDK documentation generation, not domain-specific |
| `ci-triage` | 0.2.2 | active | pm | 2026-12-06 | — | CI failure triage and owner routing for scheduled health-check issues |
| `customs-duty-drawback-workflow` | 1.0.0 | active | customs-duty-drawback-specialist | 2026-08-08 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `decision-record` | 1.2.0 | active | pm | 2026-11-27 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `documentation-writing` | 1.0.3 | active | pm | 2026-07-19 | — | Promoted from co-work/co-safety duplicate copies — generic guide/manual/tutorial writing, not domain-specific |
| `evidence-ledger` | 1.2.0 | active | pm | 2026-11-27 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `explain-me` | 1.0.1 | experimental | pm | 2026-08-03 | — | Single-file interactive HTML report generation. Inspired by beret21/reportme (MIT). Korean loanword data in references/loanword-refinements.json |
| `export-control-screening` | 1.0.0 | active | export-control-compliance-specialist | 2026-08-08 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `finishing-a-development-branch` | 1.1.1 | active | pm | 2026-11-27 | — | Workspace override — redirects branch completion to /sync (mirrored 2026-09-04 from .claude/skills) |
| `foreign-regulation-monitoring` | 1.0.0 | active | foreign-regulatory-intelligence-analyst | 2026-08-08 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `fta-origin-determination` | 1.0.0 | active | fta-origin-analyst | 2026-08-08 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `gateguard` | 1.0.2 | active | pm | 2026-08-01 | — | Pre-edit fact-forcing quality gate — investigate importers, schemas, scope constraints before editing (Hook-Prompt-Skill 3-layer enforcement) |
| `halal-certification-workflow` | 1.0.0 | active | halal-certification-specialist | 2026-08-16 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `handbook` | 0.8.0 | active | pm | 2026-12-14 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `handbook-sync-audit` | 1.0.5 | active | pm | 2026-08-29 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `hs-classification-workflow` | 1.0.1 | active | hs-classification-specialist | 2026-08-25 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `i18n-audit` | 1.0.2 | active | i18n-specialist | 2026-11-19 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `i18n-formatting` | 1.0.1 | active | i18n-specialist | 2026-08-24 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `i18n-layout` | 1.1.1 | active | i18n-specialist | 2026-11-06 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `i18n-locale-config` | 1.0.1 | active | i18n-specialist | 2026-08-24 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `k-dart` | 2.1.3 | active | public-data-analyst | 2026-08-09 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `k-ecos` | 1.0.1 | active | public-data-analyst | 2026-09-11 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `k-kosis` | 1.0.3 | active | public-data-analyst | 2026-08-23 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `k-krx` | 1.0.4 | active | public-data-analyst | 2026-12-18 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `k-law` | 1.0.3 | active | public-data-analyst | 2026-08-09 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `k-opendata` | 1.2.3 | active | public-data-analyst | 2026-09-03 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `landed-cost-calculation` | 1.0.0 | active | logistics-coordinator | 2026-08-25 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `logistics-coordination` | 1.1.0 | active | logistics-coordinator | 2026-08-16 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `market-entry-strategy` | 1.0.0 | active | market-entry-strategist | 2026-08-08 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `meeting-facilitation` | 1.6.0 | active | pm | 2026-11-21 | — | Canonical meeting skill; `meeting` is a trigger alias, not a separate skill directory |
| `platform-command-lifecycle-manager` | 1.1.1 | active | pm | 2026-11-27 | — | Mirrored 2026-09-04 from .claude/skills |
| `platform-skill-lifecycle-manager` | 1.1.1 | active | pm | 2026-11-27 | — | Mirrored 2026-09-04 from .claude/skills |
| `project-review` | 1.3.5 | active | pm | 2026-12-05 | — | — |
| `research-analysis` | 1.0.2 | active | pm | 2026-07-19 | — | Promoted from co-work/co-safety duplicate copies — generic research synthesis and evidence gathering, not domain-specific |
| `roo-qualification-worksheet` | 1.0.0 | active | fta-origin-analyst | 2026-08-25 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `script-lifecycle-manager` | 1.2.3 | active | pm | 2026-11-26 | — | — |
| `security-scan` | 1.3.0 | active | pm | 2026-11-04 | — | Reassigned from security-expert — not defined in templates/common/agents/ or any variant, caused orphan on every propagated variant |
| `skill-lifecycle-manager` | 1.5.2 | active | pm | 2026-11-27 | — | Skill Request Workflow (agent-initiated, PM-approved) + Deprecation & Removal |
| `source-command-commit-push-pr` | 1.0.3 | active | pm | — | — | Redirects commit+push+PR requests to /sync (mirrored 2026-09-04 from .claude/skills) |
| `standup-synthesizer` | 1.1.0 | active | pm | 2026-11-06 | — | Daily standup digest synthesizer aggregating commits, issues, PRs, and blockers |
| `sync` | 1.13.2 | active | automation-engineer | 2026-12-14 | — | Full project sync pipeline — lifecycle, audit, publish, commit, push, PR. Reassigned from lifecycle-manager — same orphan cause as security-scan |
| `team-builder` | 1.2.0 | active | pm | 2026-10-26 | — | — |
| `token-usage-lint` | 1.1.0 | active | pm | 2026-09-06 | — | Promoted from co-design: token SSOT compliance lint; delegates to scripts/design-lint.ts (L0+L1) |
| `trade-documentation-checklist` | 1.0.0 | active | trade-documentation-specialist | 2026-08-08 | — | Added by fleet resync reconcile backfill (2026-09-22) |
| `translate` | 1.0.3 | active | pm | 2026-08-24 | — | — |
| `ui-ux-design-intelligence` | 1.0.1 | active | pm | 2026-09-06 | — | Promoted from co-design: component design, visual hierarchy, WCAG checklist; enabled by design-foundation |
| `update-bun-packages` | 1.3.1 | active | pm | 2026-09-09 | — | Owns Bun dependency updates and root/common/variant alignment via sync-template-deps.ts --apply |
| `zod-contract-gate` | 1.0.3 | active | contract-gate-engineer | 2026-11-12 | — | Defines Zod runtime schema validation patterns and contract safety rules |
| `design-foundation` | 1.2.0 | active | design-system-lead | 2026-12-16 | — | — |
| `service-design` | 1.1.0 | active | pm | 2026-09-27 | — | — |
| `delegate-to-hub` | 1.2.0 | active | pm | 2026-12-06 | — | — |
| `org-readiness-assessment` | 2.0.0 | active | pm | 2026-12-26 | — | — |
