# 유사 프로젝트 조사 — 2026-12-14

## 목적 및 조사 범위

기존 CareerOps라는 이름과 기능이 겹치는 프로젝트를 계기로, 취업 활동 자동화 생태계를 조사한다. 비교 대상은 공개 GitHub README 및 프로젝트 소개 문서에서 확인한 9개 프로젝트다. 소스 전체 감사, 설치, 실제 지원, 독립적인 성능 측정은 수행하지 않았다. 기능의 존재는 문서상 확인이며 성능이나 안정성을 보증하지 않는다.

## 주요 프로젝트

| 프로젝트 / 출처 | 공개 문서에서 확인한 기능 및 특징 | 참고할 설계 |
|---|---|---|
| [career-ops](https://github.com/career-ops-hq/career-ops) | 로컬 AI CLI/Claude Code 플러그인, 공고 탐색과 적합도 평가, 이력서·커버레터 작성, 면접 준비, 지원 이력, 자동 입력 후 사람의 제출 | 스킬 실행 구조, 사실 출처 구분, 사용자 주도 제출 |
| [AI Job Search](https://github.com/ai-job-search-dev/ai-job-search) | Claude Code 기반, 자료 또는 인터뷰로 프로필 구축, 공고 검색·평가, 작성·리뷰·수정, 문서 생성, 결과 및 Gmail 상태 관리 | 온보딩, 작성과 검토 분리, 국가별 플랫폼 확장, 외부 입력 검증 |
| [ApplyPilot](https://github.com/Pickle-Pixel/ApplyPilot) | Discover / Enrich / Score / Tailor / Cover Letter / Auto-Apply의 독립 실행 가능한 6단계, Python과 브라우저 에이전트 | 단계별 계약, 중간 산출물, 공고 수집 및 제출 흐름 |
| [AIHawk](https://github.com/feder-cr/Jobs_Applier_AI_Agent) | 지원자 정보와 조건 기반 공고 탐색 및 자동 지원 | 초기 자동 지원 접근법, 자동 입력의 위험과 한계 |
| [JobAppAgent](https://github.com/vaibhavarora14/job-application-agent) | Agent Skill + CLI, 검증된 단일 이력서, Greenhouse/Ashby/Lever 지원, 건별 검토 또는 철회 가능한 사전 승인 자동 제출, 접수 확인, 읽기 전용 MCP | 정책 실행, 중복 방지, 권한 분리, 인증 및 접수 증거 |
| [AutoApply](https://github.com/Liam-Frost/AutoApply) | 독립 애플리케이션, 공고 탐색·평가·문서·입력·제출·추적, 자동/승인/수동 제출 모드, 상태·예산 복구, 모의 채용 양식 평가 | 외부 효과 검증, 상태 복구, 실행 예산, 모의 환경 |
| [give-me-job](https://github.com/kyoungbinkim/give-me-job) | 한국형 취업 서류, 이력서 근거 관리, 공고 가져오기·직무/기업 분석·지원서 검토·면접 준비·지원 패키지 검증·대시보드 | 한국형 문항, 사실 검증, 산출물 변경 후 재검증 |
| [Resume Agents](https://github.com/hjongc/resume-agents) | LangGraph 기반 분석·경험 매칭·전략·작성 에이전트, JSON 프로필, 의미·키워드 검색, 글자수 제한 | 한국형 자기소개서 파이프라인, 구조화된 중간 결과 |
| [JobA!](https://github.com/jobai-project) | 국내 IT 공고 수집·검색, 임베딩 기반 적합도 매칭과 Reranking, 알림 및 지원 현황·면접 일정 관리 | 수집/검색/모델 서버 분리, 국내 채용 플랫폼 데이터 처리 |

## 기능 비교

O = 문서상 지원 확인, △ = 일부 또는 제한적 확인, — = 미확인/범위 불명확. 수동 제출은 자동 제출과 구분한다. '직무·적합도'는 넓은 범주로, 상세한 계층형 직무분석을 의미하지 않는다.

| 프로젝트 | 탐색 | 직무·적합도 | 근거 관리 | 문서 작성 | 자동 제출 | 결과/현황 추적 |
|---|---|---|---|---|---|---|
| career-ops | O | O | O | O | 수동 | O |
| AI Job Search | O | O | △ | O | 수동 | O |
| ApplyPilot | O | O | △ | O | O | △ |
| AIHawk | O | O | △ | △ | O | △ |
| JobAppAgent | O | O | O | △ (지원 답변) | O | O |
| AutoApply | O | O | △ | O | O | O |
| give-me-job | △ (공고 가져오기) | O | O | O | — | O |
| Resume Agents | — | O | △ | O | — | — |
| JobA! | O | O | — | — | — | O (현황/일정) |
| 본 프로젝트 | 계획 | 계획 | 계획 | 계획 | 계획 | 계획 |

## 중요 관찰

- career-ops의 README에 작성자가 공고 740건 평가, 68건 지원, 12건 면접, 오퍼 1건을 보고한다. 자체 보고이며 독립 검증 또는 타 프로젝트 성능 비교에 사용하지 않는다. 코드 MIT와 브랜드 정책은 별개이므로 유사 명칭 변경의 근거가 된다.
- AutoApply는 2.0에서 단계별 드라이버 중심 구현을 단일 실행 에이전트와 프로그램의 상태·제한 관리 방식으로 변경했다고 설명한다. 평가 양식의 수신 측 데이터와 실제 접수 확인을 기준으로 검증한다고 보고한다. 우리 프로젝트의 모듈화가 반드시 우월하다고 가정하지 않고 비교한다.
- AI Job Search는 공고의 숨겨진 지시문 등을 검사하나 자체 문서에서 샌드박스 수준의 방어는 아니라고 명시한다. JobAppAgent는 MCP를 읽기 전용으로 제한하고 실제 제출은 별도 경로로 처리한다.
- 한국형 문항 작성, 근거 관리, 스킬 모듈화, 정책 기반 제출, 평가 환경 모두 기존 사례가 있다. 단순 기능 보유만으로 독창성을 주장할 수 없다.

## 심층 조사 우선순위

1. career-ops: 스킬 계약, 사실 출처 규칙, 적합도 평가 및 브랜드 정책.
2. give-me-job: 직무분석 상세 수준, 한국형 문항, 사실 검증 및 변경 후 유효성.
3. JobAppAgent: 실행 권한, 사전 승인 범위, 제출 증거, 상태 관리, MCP 경계.
4. AutoApply: 단일 에이전트와 모듈형 방식의 비교, 모의 평가, 복구·예산 관리.
5. AI Job Search: 사용자 온보딩, 프로필 구축, 작성/리뷰 분리, 플랫폼 추가.
6. ApplyPilot, AIHawk, Resume Agents, JobA!: 각 특화 영역에 대한 보조 비교.

심층 조사에서는 참조 커밋 SHA, 파일 경로, 실제 구현 여부, 라이선스, 실험 조건을 기록한다. 이번 조사에서는 변동 가능한 Stars 수 및 검증되지 않은 지원 성공률을 비교 지표로 채택하지 않는다. 외부 코드를 도입하기 전 각 라이선스 및 데이터 이용 조건을 검토한다.

관련 문서: [차별화 전략](../differentiation-strategy.md).
