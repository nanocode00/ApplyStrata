# 직무분석 구현 심층 조사 — 2026-12-14

## 범위와 검증 수준

Phase 0의 첫 작업으로 기존 프로젝트 4종의 직무분석 프롬프트, 코드, 출력 예시 및 평가 규칙을 정적 검토했다. 아래 링크는 조사 시점의 고정 Git ref를 사용한다. 실제 에이전트 실행, 모델 간 비교, 전체 코드 감사는 하지 않았다. '미확인'은 검토 범위에서 확인하지 못했다는 뜻이지 기능이 없다는 뜻이 아니다.

## 1. career-ops

기준 ref: `24693d41cbaa8259a845e8464fd514a1188ba864`.

- [modes/oferta.md](https://github.com/career-ops-hq/career-ops/blob/24693d41cbaa8259a845e8464fd514a1188ba864/modes/oferta.md): 공고 접근성·무결성 확인 후 직무 요약, 이력서 매칭, 전략, 보상, 맞춤화, 면접, 공고 신뢰성 등을 평가한다. 역할 유형은 사용자가 정의한 목표 유형을 우선하며 맞는 유형이 없다는 판정도 허용한다.
- 같은 파일 Block B: **이미 JD-only → CV의 2-pass 규칙을 제공한다.** 먼저 공고만 읽어 요구사항과 중요도를 정하고, 이후 CV를 읽어 매칭하되 중요도를 바꾸지 않는다. 중요도 근거를 명시/공고 구조/추론으로 구분하며 추론만으로 필수 조건이나 hard stop을 만들지 않는다. 12개 행을 기본 한도로 삼지만 critical/high 요구사항 보존이 우선이다.
- [modes/deep.md](https://github.com/career-ops-hq/career-ops/blob/24693d41cbaa8259a845e8464fd514a1188ba864/modes/deep.md): 기술 전략, 최근 사업 변화, 개발 문화, 예상 과제, 경쟁사 및 지원자 관점을 담은 외부 심층 조사 프롬프트를 생성한다. 직무별 세부 활동과 기업 출처의 연결을 강제하는 계층 스키마는 이 파일에서 확인하지 못했다.
- [evaluation-cache.mjs](https://github.com/career-ops-hq/career-ops/blob/24693d41cbaa8259a845e8464fd514a1188ba864/evaluation-cache.mjs): 공개 사실 캐시를 company, role, advertised_comp, reports_to로 제한한다. 공개 정보와 사적 적합도 재사용의 경계를 참고할 수 있다.
- [evals/README.md](https://github.com/career-ops-hq/career-ops/blob/24693d41cbaa8259a845e8464fd514a1188ba864/evals/README.md): 합성 JD, 고정 프로필, 기록 출력 재생, 실제 모델 비교 및 객관적 검증 조건을 사용하는 골든셋을 설명한다. 초기 참조 라벨은 프리미엄 모델 판정이며 절대적 정답이 아닌 일치도 평가임을 명시한다.

**판단:** 단순히 지원자를 나중에 읽거나 근거를 표시하는 것은 신규성이 아니다. ApplyStrata는 분석 단계의 입력 경계와 저장된 공개 산출물의 재사용, 업무 활동까지 이어지는 관계 및 항목별 근거 검증을 비교해야 한다. 분류·매칭 및 공고 무결성 규칙은 참고할 가치가 높다.

## 2. give-me-job

기준 ref: `bbfb3c9e93b177a160599b8d22234a049e02306d`.

- [skills/jd-analyzer/SKILL.md](https://github.com/kyoungbinkim/give-me-job/blob/bbfb3c9e93b177a160599b8d22234a049e02306d/skills/jd-analyzer/SKILL.md): 공고 URL/텍스트/정규화 데이터/메모를 입력으로 받는다. 공고의 사실과 추론한 평가 기준을 분리한다. 이력서를 읽기 전에 요구사항의 중요도와 원문을 정하며 이력서는 선택 입력이다. 안정된 근거 ID로 매칭하고 필수 자격 미충족을 높은 적합도로 상쇄하지 않는다. 다직무 공고의 선택 직무, 지원 문항, 누락 및 충돌을 구분한다.
- [templates/jd-analysis-template.md](https://github.com/kyoungbinkim/give-me-job/blob/bbfb3c9e93b177a160599b8d22234a049e02306d/templates/jd-analysis-template.md) 및 [예시](https://github.com/kyoungbinkim/give-me-job/blob/bbfb3c9e93b177a160599b8d22234a049e02306d/examples/demo-new-grad-backend/applications/lg-electronics-backend/jd-analysis.md): 주요 업무, 필수/우대, 추론 평가 기준, 지원서 소재, 위험·누락 등의 Markdown 결과. 예시에서 업무는 비교적 간결한 목록이다. 해당 예시는 실제 LG 공고 검증 자료가 아니라 로컬 데모 fixture로 표시된다.
- [skills/company-values-analyzer/SKILL.md](https://github.com/kyoungbinkim/give-me-job/blob/bbfb3c9e93b177a160599b8d22234a049e02306d/skills/company-values-analyzer/SKILL.md): 제공된 공식 또는 사용자 자료를 기반으로 인재상·가치·행동·지원서 표현 방향을 분석한다. 직무에 관련된 사업·제품·기술을 조사하여 실제 업무로 확장하는 규격과는 목적이 다르다.
- [docs/agent-evaluation.md](https://github.com/kyoungbinkim/give-me-job/blob/bbfb3c9e93b177a160599b8d22234a049e02306d/docs/agent-evaluation.md): 신입 개발, 경력 개발, 비개발 직무의 가상 입력 및 날조/누락/변경 후 재검증 시나리오를 정의한다. 문서는 평가 절차이며 결과가 아니다.

**판단:** 가장 직접적인 JD 분석 비교 대상이다. 공고를 먼저 분석하는 것, 추론 표기, 근거 ID, 직무 선택, 사용자 확인, 평가 체계는 이미 존재한다. 회사 자료를 업무 맥락에 연결하고 Activity 수준의 도출 근거와 관계를 검증하는 방식이 실질적인 비교 가설이다.

## 3. Resume Agents

기준 ref: `389a6a5f66aedf4d8592a42e08117e4bb5c9ffa3`.

- [jd_analyst.py](https://github.com/hjongc/resume-agents/blob/389a6a5f66aedf4d8592a42e08117e4bb5c9ffa3/resumeagents/agents/analysis/jd_analyst.py): 회사명, 직무명, JD를 프롬프트에 넣고 자격, 기술, 우대, 책임, 요구 인재, 강조점, 매칭 점수를 JSON 형식으로 요청한다. 이 함수는 지원자 자료를 프롬프트에 넣지 않는데도 매칭 점수를 요구하므로 점수의 근거가 불명확하다.
- [base_agent.py](https://github.com/hjongc/resume-agents/blob/389a6a5f66aedf4d8592a42e08117e4bb5c9ffa3/resumeagents/agents/base_agent.py): 해당 호출 경로의 LLM 반환값은 response.content이다. JD 분석 함수는 결과를 별도 필드 검증 없이 상태에 저장한다.
- [jd_analysis_template.json](https://github.com/hjongc/resume-agents/blob/389a6a5f66aedf4d8592a42e08117e4bb5c9ffa3/resumeagents/templates/jd_analysis_template.json): 별도의 구조 예시가 있으나 JDAnalyst 프롬프트의 필드와 일치하지 않는다. 이 파일이 해당 호출에서 강제되는 스키마라는 근거는 확인되지 않았다.
- [company_analyst.py](https://github.com/hjongc/resume-agents/blob/389a6a5f66aedf4d8592a42e08117e4bb5c9ffa3/resumeagents/agents/analysis/company_analyst.py): 기업 조사와 JD 분석을 별도 에이전트로 구성한다. 웹 검색 설정, 검색 실패 시 일반 분석으로의 fallback, 고정 연도 검색어와 고정 timestamp가 확인된다. 검색을 시도했다는 사실과 실제 출처 확보 여부를 구분할 필요가 있다.
- [analysis_evaluator.py](https://github.com/hjongc/resume-agents/blob/389a6a5f66aedf4d8592a42e08117e4bb5c9ffa3/resumeagents/agents/evaluators/analysis_evaluator.py): 정확성, 완전성, 전략 관련성, 분석 깊이를 각각 25%로 평가한다. 평가 프롬프트에는 회사/시장/JD 결과 각각의 앞 800자만 넣는다. 후반부의 오류나 근거 누락을 평가하지 못할 가능성이 있다.

**판단:** 분석 역할 분리와 상태 전달, 품질 평가를 참고한다. JSON 형식을 요청하는 것과 스키마를 실제 검증하는 것은 구분해야 하며, 검색 실패나 출력 절단이 검증 성공으로 연결되지 않도록 한다. 확인된 코드 경로에 대한 판단이며 전체 시스템의 동작을 단정하지 않는다.

## 4. AI Job Search

기준 ref: `dcab18872bcddce5147ccfa95cdc9b14be95b051`.

- [04-job-evaluation.md](https://github.com/ai-job-search-dev/ai-job-search/blob/dcab18872bcddce5147ccfa95cdc9b14be95b051/.claude/skills/job-application-assistant/04-job-evaluation.md): 자격·언어 게이트, 기술·경험·문화·근무 조건·경력 방향의 적합도 평가, 선택적 보상 비교. 명시 조건과 모호한 조건에 대한 FAIL/FLAG/PASS의 구분을 제공한다.
- [posting-scorer.md](https://github.com/ai-job-search-dev/ai-job-search/blob/dcab18872bcddce5147ccfa95cdc9b14be95b051/.claude/agents/posting-scorer.md): 공고 수집과 점수 산출을 담당하는 제한된 읽기 중심 서브에이전트. 무결성 검사 후 정제된 공고만 평가하고 공고별 JSON을 오케스트레이터에 반환한다. expired/unreachable/scored 상태를 분리한다.
- [09-web-research.md](https://github.com/ai-job-search-dev/ai-job-search/blob/dcab18872bcddce5147ccfa95cdc9b14be95b051/.claude/skills/job-application-assistant/09-web-research.md): 원 고용주 공고 우선, 조회 실패와 마감 구분, 외부 데이터 신뢰 경계, 기업 관련 주장 검증을 규정한다.

**판단:** 대량 공고 평가와 제한된 실행 범위, 자격과 적합도의 구분, 원 공고 확인 규칙을 참고한다. 이 파일들의 주요 목적은 후보자 상대 적합도와 지원 의사결정이며 독립적인 계층형 업무 분석 산출물은 확인하지 못했다.

## 5. 비교 정리

| 항목 | career-ops | give-me-job | Resume Agents | AI Job Search | ApplyStrata 목표 |
|---|---|---|---|---|---|
| 주된 결과 | 지원 평가 보고서 | JD 분석 및 지원 준비 | 분석 상태 및 작성 전략 | 지원자 적합도 | 직무 자체의 분석 모델 |
| JD 선행 분석 | 명시적 2-pass | 명시적 JD 우선 | JD 전용 함수 (점수도 요구) | 적합도 중심 | 독립 입력 및 실행 경계 |
| 기업 맥락 | 별도 조사 프롬프트 | 인재상 분석 | 기업/시장 에이전트 | 기업 조사 규칙 | 직무 관련 기업 사실과 업무 연결 |
| 근거 | 요구사항별 원문 및 CV 근거 | 원문, 추론 및 매칭 근거 ID | 검토한 JD 함수는 필드별 근거 없음 | 공고·기업 주장 검증 | 항목별 출처 위치, 유형, 도출 관계 |
| 출력 | Markdown + Machine Summary | Markdown | JSON 요청/상태 저장 | 보고서 + 배치 JSON | 검증된 구조 데이터 + 렌더링 보고서 |
| 평가 | 골든셋, 재생 및 모델 비교 | 가상 사용자 실행 시나리오 | 분석 단계 LLM 평가 | 이번 범위 미확인 | 사람 검수 레이블 + 구조 검증 + 비교 실험 |

검토한 파일에서는 Role → Responsibility → Task → Activity와 Competency를 각각 식별 가능한 항목으로 관리하고 기업·공고 근거와 관계를 검증하는 완전한 계약을 확인하지 못했다. 이는 제한된 조사 결과이며 독창성을 입증하지 않는다.

## 6. 설계에 반영할 결론

1. 분석과 매칭 분리 자체는 선행 사례가 있으므로 D1을 입력/실행 경계, 재사용 가능한 직무 모델 및 구체적인 활동 도출 검증으로 좁힌다.
2. 기업 자료는 공고의 업무 범위를 확장하는 허가가 아니라 특정 업무의 수행 환경을 설명하는 근거로 사용한다. 기업의 다른 부서 기술이나 일반 기술 지식을 해당 팀의 실제 업무로 단정하지 않는다.
3. 명시된 자격/우대와 추론된 역량을 분리한다. 근거 부족과 필수 자격 미충족을 구별한다.
4. 모든 주요 분석 항목에 출처 참조 또는 명시적 추론 관계를 두고, 구조 검증과 내용 검증을 구분한다. 원자료 조회 실패는 미확인 상태로 남긴다.
5. 평가에는 동일 공고·동일 기업 근거로 수행한 JD 요약 baseline과 선행 프로젝트의 지원 가능한 분석을 포함한다. 단순 길이나 항목 수를 품질 지표로 사용하지 않는다.

다음: [직무분석 방법론 초안](../design/job-analysis-methodology.md). 실제 비교 실행은 이후 평가 설계에서 수행한다.
