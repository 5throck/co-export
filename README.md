---
sync_version: 1
content_hash: 192da0ec92b53f923225489022bf2d11ddc41a784275a1180cbb9a1e4927bec6
---

# co-export

> **Language**: **English** · [한국어](README_ko.md)
> **Status**: ⚠️ Beta — v0.1.0
> Import/export trade consulting variant for AI-assisted cross-border trade engagements. Includes specialized agents covering HS classification, FTA/origin determination, export control and sanctions screening, customs duty drawback, foreign regulatory intelligence, halal certification, logistics coordination (Incoterms), trade documentation, and market entry strategy.

## Overview

Structured trade-consulting engagement methodology with 4-phase delivery: (1) Regulatory intelligence gathering and HS/FTA classification, (2) Compliance cross-check with export-control and foreign-regulatory screening, (3) Market-entry strategy refinement and trade-documentation preparation, (4) Logistics coordination and post-shipment drawback filing. Each phase includes a client sign-off gate before proceeding to execution.

## What's New (2026-11)

- **Template sync v0.31.0** (2026-11-27) — 34 files delivered from the workspace template line.
- **Template sync v0.30.0** (2026-11-18) — 293 files delivered (largest delivery wave this month).
- **Template sync v0.27.0** (2026-11-01) — 30 files delivered.
- **README refreshed to current capabilities** (2026-11-29) — Korea public-data skills, landed-cost convention, and 17-skill domain inventory now documented.

## Quick Start

This is a beta variant of the workspace template. It inherits from `templates/common` and includes variant-specific customizations.

### For Claude Code users:

See `CLAUDE.md` for detailed instructions.

### For Gemini CLI users:

See `GEMINI.md` for detailed instructions.

## Team Mission

**Mission:** To provide a comprehensive, multi-agent import/export trade compliance and consulting partnership — from HS classification through logistics delivery.

## Meet the AI Team

Your partners consist of specialized agents, each with a distinct role. The **Project Manager (PM)** is your single point of entry—they orchestrate the rest of the team.

| Agent | Role | Tier | Model |
|-------|------|------|-------|
| **PM** | Project Manager — workflow orchestration, dispatch, quality gates | high | inherit |
| **customs-duty-drawback-specialist** | Duty drawback specialist for co-export | high | inherit |
| **export-control-compliance-specialist** | Strategic items export control and sanctions screening specialist | high | inherit |
| **foreign-regulatory-intelligence-analyst** | Monitors US/China/EU import regulation, tariff, and trade-defense changes | medium | inherit |
| **fta-origin-analyst** | FTA rules-of-origin analysis and origin certification specialist | high | inherit |
| **halal-certification-specialist** | Halal certification requirement analysis and certification process specialist | medium | inherit |
| **hs-classification-specialist** | HS code classification, customs valuation, and tariff rate specialist | high | inherit |
| **logistics-coordinator** | Incoterms selection, freight/forwarding, and bonded warehouse logistics | low | inherit |
| **market-entry-strategist** | Overseas market entry strategy, buyer discovery, and market research | medium | inherit |
| **trade-documentation-specialist** | Trade documentation and customs clearance paperwork specialist | medium | inherit |

Additional delivered definitions in `agents/`: `i18n-specialist` (locale documentation, Korean plain-language output) and `public-data-analyst` (owns the Korea public-data skills below).

## Capabilities — Skills Inventory

53 registered skills (`skills/SKILLS.md`); 17 of them are co-export domain skills, the rest are common workspace skills. Domain skills grouped by capability:

### Trade-Compliance Workflows

| Skill | What it does |
|-------|--------------|
| `hs-classification-workflow` | GRI-ordered HS classification, customs valuation basis, tariff rate lookup |
| `fta-origin-determination` | Preferential-tariff qualification: origin criteria, non-originating materials, certification method |
| `roo-qualification-worksheet` | Per-shipment Rules of Origin worksheet — auditable artifact for post-clearance audits |
| `export-control-screening` | Strategic-item classification, catch-all assessment, denied-party/sanctions screening |
| `customs-duty-drawback-workflow` | Refund-eligible raw materials, refund-method selection, deadline tracking |
| `foreign-regulation-monitoring` | US/China/EU regulation, tariff, and trade-defense tracking with source attribution |
| `halal-certification-workflow` | Requirement determination, certifying-body recognition, audit/renewal mapping |
| `trade-documentation-checklist` | Complete document package assembly + L/C review against UCP 600 |
| `landed-cost-calculation` | Formula-ledger landed-cost convention — arithmetic executed by script, never by the agent |

### Engagement Delivery

| Skill | What it does |
|-------|--------------|
| `logistics-coordination` | Incoterms selection, freight/forwarder comparison, bonded-warehouse planning |
| `market-entry-strategy` | Demand assessment, competitive landscape, entry channels, buyer/distributor discovery |

### Korea Public-Data API Skills

| Skill | Source |
|-------|--------|
| `k-dart` | FSS DART OpenAPI — corporate disclosures, financial statements |
| `k-ecos` | Bank of Korea ECOS — base rate, FX, money supply, GDP, 100 key indicators |
| `k-kosis` | Statistics Korea KOSIS — population, price indices, macro indicators |
| `k-krx` | KRX Data Marketplace — KOSPI/KOSDAQ trading, ETF/ETN, bonds, derivatives |
| `k-law` | Ministry of Government Legislation — statutes, precedents, ordinances |
| `k-opendata` | data.go.kr gateway — incl. verified Korea Customs Service trade statistics |

## How to Collaborate

Working with us is structured to maximize quality and prevent collisions. Here is our standard workflow:

### A. The PM Gateway

Always start your requests by talking to the **PM**. Do not invoke specialist agents directly. The PM will analyze your request and bring in the right experts.

### B. Standard Workflow Phases

1. **Team Assembly:** The PM creates specialized agents/skills if required.
2. **Triage:** The PM classifies the request; dispatches read-only agents in parallel.
3. **Analysis:** The PM synthesizes findings into requirements + acceptance criteria.
4. **Design:** An architect produces an implementation plan + ADR.
5. **Implementation:** Specialists implement; the PM loops up to 3× on failures.
6. **Finalization:** The PM logs decisions; runs `/sync`; opens a PR.

### C. Available Commands

Our daily operations are driven by slash commands (registered as Skills by Claude Code and Gemini CLI):

- `/sync "feat: ..."` — Full pipeline: memlog → changelog → audit → commit → PR.
- `/changelog "..."` — Add an entry to `CHANGELOG.md`.
- `/memlog "summary"` — Append a summary to today's session log.
- `/meeting` — retired 2026-09-26; invoke the `meeting-facilitation` skill explicitly for a structured, inline multi-agent discussion.

## Automation & Scripts

Scripts are Bun/TypeScript, registered in `scripts/SCRIPTS.md`. Common entry points (`bun run <alias>`):

- `bun run audit` — workspace audit gate (`scripts/audit.ts`).
- `bun run dev-sync` — the single mandatory commit/push/PR pathway (`scripts/dev-sync.ts`).
- `bun run qa-gate` — quality-gate battery before landing.
- `bun run test` / `test:unit` / `test:e2e` / `test:full` — template-infrastructure suites via `scripts/test-runner.ts`.
- `bun run agent:create|agent:list|agent:delete|agent:verify` — agent roster management.
- `bun run readme-lifecycle-audit` / `translate-readme` — README lifecycle and EN↔KO parity.

## Testing & CI

- **Local suites**: `bun scripts/test-runner.ts` (unit / integration / scenarios) — the runner is the CI surface; no project-specific cases are currently registered.
- **CI** (`.github/workflows/ci.yml`): **Documentation Audit** (`bun scripts/audit.ts`), **Dependency Audit** (vulnerability scan + external-dependency manifest gate), **Secret Scan** (gitleaks), **Unit Tests** (multi-OS matrix). Manual full runs via `workflow_dispatch`.

## Documentation Map

| Path | Contents |
|------|----------|
| `docs/context.md` / `docs/co-export.context.md` | Architecture SSOT — workflow, standards, phase mapping, output destinations |
| `docs/phase-definitions.md` | The 4-phase engagement workflow definition |
| `docs/export-engagement-checklist.md` | End-to-end engagement checklist |
| `docs/tariff-dataset-schema.md` / `.json` | Tariff dataset schema |
| `docs/countries/KR.md` | Korea country profile (supported: KR) |
| `docs/user-guide.md` / `docs/user-guide_ko.md` | User guide (EN/KO pair) |
| `docs/security.md` | Security policies and reporting |
| `docs/decisions/`, `docs/designs/`, `docs/specs/`, `docs/governance/` | Decision records, design docs, spec registry, RACI |
| `docs/VERSION_MANIFEST.md` | Skill/script version registry |

## Variant Type

**Type**: consulting

This variant focuses on AI-assisted trade and regulatory compliance consulting engagements.

> **⚠️ Beta variant** — not for production use.

- **Client Engagements**: 0/2 (see variant governance rules)
- **Beta Duration**: 0/2 months
- **Additional Checks**: Pending

Promotion criteria are defined by the workspace-level `scripts/helpers/variant-governance-rules.ts` (L0); this project's lifecycle state is tracked in `variant.json`.

---

*Last Updated: 2026-12-27*

<!-- COMMON-DISCLAIMER:START sha256=e6f3ca246d9f -->
### Responsibility and Disclaimer

The workspace template used here is a tool. Its outputs support decisions. They are not professional advice.

The individual or company that adopts the template is responsible for:

- how the template and its outputs are used
- how data is collected, stored, processed and shared
- compliance with applicable laws and regulations
- the permits and licenses that its activities need
- every decision made with or without its outputs

Warranty and liability terms are in the LICENSE file.
<!-- COMMON-DISCLAIMER:END -->
