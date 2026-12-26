---
sync_version: 1
translated_from_hash: 192da0ec92b53f923225489022bf2d11ddc41a784275a1180cbb9a1e4927bec6
lang: ko
lang_reason: source-material
---

# co-export

> **언어**: [English](README.md) · **한국어**
> **상태**: ⚠️ Beta — v0.1.0
> Import/export trade consulting variant for AI-assisted cross-border trade engagements. Includes specialized agents covering HS classification, FTA/origin determination, export control and sanctions screening, customs duty drawback, foreign regulatory intelligence, halal certification, logistics coordination (Incoterms), trade documentation, and market entry strategy.

## 개요

구조화된 무역 컨설팅 참여 방법론(4단계 제공): (1) 규제 정보 수집 및 HS/FTA 분류, (2) 수출 통제 및 해외 규제 스크리닝을 통한 컴플라이언스 교차 검증, (3) 시장 진입 전략 정교화 및 무역 서류 준비, (4) 물류 조정 및 출하 후 관세 환급 청구. 각 단계는 실행으로 진행하기 전에 클라이언트 승인 게이트를 포함합니다.

## 새 소식 (2026-11)

- **템플릿 동기화 v0.31.0** (2026-11-27) — 워크스페이스 템플릿 라인에서 34개 파일 전달.
- **템플릿 동기화 v0.30.0** (2026-11-18) — 293개 파일 전달(이달 최대 전달 웨이브).
- **템플릿 동기화 v0.27.0** (2026-11-01) — 30개 파일 전달.
- **README 현재 역량 기준 갱신** (2026-11-29) — 한국 공공데이터 스킬, landed-cost 계산 규약, 17개 도메인 스킬 인벤토리 문서화.

## 빠른 시작

이것은 워크스페이스 템플릿의 베타 변형입니다. `templates/common`에서 상속받으며 변형별 맞춤 설정을 포함합니다.

### Claude Code 사용자:

자세한 지침은 `CLAUDE.md`를 참고하세요.

### Gemini CLI 사용자:

자세한 지침은 `GEMINI.md`를 참고하세요.

## 팀 미션

**미션:** HS 분류부터 물류 배송까지, 종합적인 멀티 에이전트 수출입 무역 컴플라이언스 및 컨설팅 파트너십을 제공합니다.

## AI 팀 소개

당신의 파트너는 각기 고유한 역할을 가진 전문 에이전트들입니다. **프로젝트 매니저(PM)**가 유일한 진입점이며 나머지 팀을 조율합니다.

| 에이전트 | 역할 | 티어 | 모델 |
|---------|------|------|------|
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

`agents/`에 추가로 전달된 정의: `i18n-specialist`(로케일 문서화, 한국어 쉬운 표현 출력), `public-data-analyst`(아래 한국 공공데이터 스킬 담당).

## 역량 — 스킬 인벤토리

53개의 등록된 스킬(`skills/SKILLS.md`), 그중 17개가 co-export 도메인 스킬이고 나머지는 공통 워크스페이스 스킬입니다. 도메인 스킬을 역량별로 묶어 한 줄씩 요약했습니다:

### 무역 컴플라이언스 워크플로

| 스킬 | 하는 일 |
|------|---------|
| `hs-classification-workflow` | GRI 순서의 HS 분류, 관세 가치 기준, 관세율 조회 |
| `fta-origin-determination` | 특혜관세 적용 판정: 원산지 기준, 비원산지 자재, 원산지 증명 방식 |
| `roo-qualification-worksheet` | 선적별 원산지 규정 적용 워크시트 — 세관 사후심사 대응 감사 자료 |
| `export-control-screening` | 전략물자 분류, 캐치올 평가, 거래상대방/제재 스크리닝 |
| `customs-duty-drawback-workflow` | 환급 대상 원자재 판정, 환급 방식 선택, 청구 기한 관리 |
| `foreign-regulation-monitoring` | 미·중·EU 수입 규제·관세·무역방어 변화 추적(엄격한 출처 표기) |
| `halal-certification-workflow` | 인증 필요 여부 판정, 인증기관 인지, 심사/갱신 절차 매핑 |
| `trade-documentation-checklist` | 완결 서류 패키지 조립 + UCP 600 기준 L/C 불일치 리스크 검토 |
| `landed-cost-calculation` | 공식 원장 기반 landed-cost 계산 규약 — 산술은 스크립트가 실행, 에이전트가 계산하지 않음 |

### 참여 수행

| 스킬 | 하는 일 |
|------|---------|
| `logistics-coordination` | Incoterms 선정, 운송/포워더 비교, 보세창고·통관 물류 계획 |
| `market-entry-strategy` | 수요 평가, 경쟁 환경, 진입 채널, 바이어/유통사 발굴 |

### 한국 공공데이터 API 스킬

| 스킬 | 출처 |
|------|------|
| `k-dart` | 금융감독원 DART OpenAPI — 기업 공시, 재무제표 |
| `k-ecos` | 한국은행 ECOS — 기준금리, 환율, 통화량, GDP, 100대 통계지표 |
| `k-kosis` | 통계청 KOSIS — 인구, 물가지수, 거시 경제 지표 |
| `k-krx` | KRX 데이터 마켓플레이스 — KOSPI/KOSDAQ 거래, ETF/ETN, 채권, 파생상품 |
| `k-law` | 법제처 — 법령, 판례, 조례 |
| `k-opendata` | data.go.kr 통합 게이트웨이 — 검증된 관세청 무역통계 엔드포인트 포함 |

## 협업 방법

협업 방식은 품질을 극대화하고 충돌을 방지하도록 구조화되어 있습니다. 표준 워크플로는 다음과 같습니다:

### A. PM 게이트웨이

항상 요청을 시작할 때 **PM**과 먼저 대화하세요. 전문 에이전트를 직접 호출하지 마세요. PM이 요청을 분석하고 적절한 전문가를 불러옵니다.

### B. 표준 워크플로 단계

1. **팀 구성:** PM이 필요한 전문 에이전트/스킬을 생성합니다.
2. **분류:** PM이 요청을 분류하고 읽기 전용 에이전트를 병렬로 배치합니다.
3. **분석:** PM이 조사 결과를 요구사항 + 완료 기준으로 종합합니다.
4. **설계:** 아키텍트가 구현 계획 + ADR을 작성합니다.
5. **구현:** 전문가가 구현하고, PM은 실패 시 최대 3회까지 반복합니다.
6. **마무리:** PM이 결정을 기록하고 `/sync`를 실행한 뒤 PR을 엽니다.

### C. 사용 가능한 명령어

일상적인 작업은 슬래시 명령어(Claude Code 및 Gemini CLI에서 Skill로 등록됨)로 구동됩니다:

- `/sync "feat: ..."` — 전체 파이프라인: memlog → changelog → audit → commit → PR.
- `/changelog "..."` — `CHANGELOG.md`에 항목 추가.
- `/memlog "summary"` — 오늘 세션 로그에 요약 추가.
- `/meeting` — 2026-09-26부로 폐지되었습니다; 구조화된 인라인 다중 에이전트 토론은 `meeting-facilitation` 스킬을 명시적으로 호출하세요.

## 자동화 및 스크립트

스크립트는 Bun/TypeScript 기반이며 `scripts/SCRIPTS.md`에 등록됩니다. 주요 진입점(`bun run <alias>`):

- `bun run audit` — 워크스페이스 감사 게이트(`scripts/audit.ts`).
- `bun run dev-sync` — 유일한 필수 커밋/푸시/PR 경로(`scripts/dev-sync.ts`).
- `bun run qa-gate` — 랜딩 전 품질 게이트 배터리.
- `bun run test` / `test:unit` / `test:e2e` / `test:full` — `scripts/test-runner.ts` 기반 템플릿 인프라 스위트.
- `bun run agent:create|agent:list|agent:delete|agent:verify` — 에이전트 명단 관리.
- `bun run readme-lifecycle-audit` / `translate-readme` — README 라이프사이클 및 EN↔KO 패리티.

## 테스트 및 CI

- **로컬 스위트**: `bun scripts/test-runner.ts` (unit / integration / scenarios) — 러너가 CI 표면이며, 현재 프로젝트 전용 케이스는 등록되어 있지 않습니다.
- **CI** (`.github/workflows/ci.yml`): **문서 감사**(`bun scripts/audit.ts`), **의존성 감사**(취약점 스캔 + 외부 의존성 매니페스트 게이트), **시크릿 스캔**(gitleaks), **단위 테스트**(다중 OS 매트릭스). 수동 전체 실행은 `workflow_dispatch`로 가능합니다.

## 문서 지도

| 경로 | 내용 |
|------|------|
| `docs/context.md` / `docs/co-export.context.md` | 아키텍처 SSOT — 워크플로, 표준, 단계 매핑, 산출물 목적지 |
| `docs/phase-definitions.md` | 4단계 참여 워크플로 정의 |
| `docs/export-engagement-checklist.md` | 엔드투엔드 참여 체크리스트 |
| `docs/tariff-dataset-schema.md` / `.json` | 관세 데이터셋 스키마 |
| `docs/countries/KR.md` | 한국 국가 프로필(지원: KR) |
| `docs/user-guide.md` / `docs/user-guide_ko.md` | 사용자 가이드(EN/KO 쌍) |
| `docs/security.md` | 보안 정책 및 보고 |
| `docs/decisions/`, `docs/designs/`, `docs/specs/`, `docs/governance/` | 결정 기록, 설계 문서, 스펙 레지스트리, RACI |
| `docs/VERSION_MANIFEST.md` | 스킬/스크립트 버전 레지스트리 |

## 변형 유형

**유형**: consulting

이 변형은 AI 지원 무역 및 규제 컴플라이언스 컨설팅 참여에 중점을 둡니다.

> **⚠️ 베타 변형** — 프로덕션 용도가 아닙니다.

- **클라이언트 참여**: 0/2 (변형 거버넌스 규칙 참조)
- **베타 기간**: 0/2개월
- **추가 검증**: 대기 중

승급 기준은 워크스페이스 레벨의 `scripts/helpers/variant-governance-rules.ts`(L0)에 정의되어 있으며, 이 프로젝트의 라이프사이클 상태는 `variant.json`에서 추적됩니다.

---

*최근 업데이트: 2026-11-29*

<!-- COMMON-DISCLAIMER:START sha256=f8cbf02cb27e -->
### 책임과 면책 안내

여기에서 사용하는 워크스페이스 템플릿은 도구입니다. 결과물은 의사 결정을 돕는 자료이며, 전문 자문이 아닙니다.

다음 사항의 책임은 템플릿을 도입한 개인이나 회사에 있습니다.

- 템플릿과 결과물을 사용하는 방식
- 데이터의 수집, 보관, 처리, 공유
- 적용되는 법령과 규정의 준수
- 활동에 필요한 인허가
- 결과물을 참고했는지와 관계없이 내리는 모든 결정

보증과 책임 조건은 LICENSE 파일에 있습니다.
<!-- COMMON-DISCLAIMER:END -->
