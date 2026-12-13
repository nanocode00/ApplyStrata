# 아키텍처 (개념 설계)

```mermaid
flowchart TD
  UI[User Interface / CLI] --> O[Orchestrator]
  O --> S[Skills]
  O --> P[Policy Engine]
  S --> K[Knowledge and Application Stores]
  S --> A[Integration Adapters]
  P --> A
  O --> R[Execution and Audit Records]
  P --> H[Human-in-the-loop]
  H --> UI
```

스킬은 독립 실행 가능하며 오케스트레이터는 작업 계획, 상태 전이, 재시도, 사용자 확인을 관리한다. 외부 효과를 발생시키는 실행은 정책 검증을 거치며 LLM의 제안만으로 권한을 부여하지 않는다.

## 스킬 후보

| 스킬 | 책임 |
|---|---|
| job-discovery | 공고 수집·정규화·중복 제거 |
| job-screening | 지원 자격 및 조건 판단 |
| company-research | 기업 조사와 출처 관리 |
| job-analysis | 직무분석 및 요구 역량 도출 |
| experience-matching | 지원자 경험 매칭 |
| application-strategy | 문항별 지원 전략 |
| application-writing | 문서 생성 |
| application-review | 사실 및 품질 검증 |
| application-submission | 입력 및 정책 기반 제출 |
| application-tracking | 접수·전형 결과 추적 |
| application-feedback | 개선 후보 도출 |

각 스킬의 입력, 출력, 전제조건, 필요 권한, 오류 및 평가 기준을 정의한다.

## 데이터 모델 후보

- Applicant / Experience / Competency: 기본 정보, 경험 및 역량
- Evidence: 출처, 위치, 수집 시점, 확인 상태, 근거 연결
- Company / JobPosting: 기업 및 공고 원문 버전
- JobAnalysis: Role, Responsibility, Task, Activity, Competency
- CompetencyMatch: 요구 역량과 경험의 대응 및 불확실성
- Application / ApplicationOutcome: 지원서 버전, 제출 상태 및 전형 결과
- ApplicationPolicy: 지원 조건, 자율성, 권한, 예산 및 승인 조건
- ExecutionRecord: 상태, 입력·출력 참조, 정책 판정 및 실행 증거

지원자 지식과 기업 정보를 분리하고, 충돌 정보는 확인 전까지 미확정으로 둔다.

## 연동 인터페이스 후보

LLMProvider, JobSource, ResearchProvider, KnowledgeStore, ApplicationStore, BrowserProvider, NotificationProvider, DocumentProvider. 기본 구현만으로 실행 가능하게 하고 외부 서비스 연동은 선택 사항으로 둔다.

제출 전 지원서 버전·공고·정책·전송 범위를 확인하고 접수 증거가 모호하면 재제출보다 상태 조회를 우선한다. 구현 언어와 구체적 기술은 미정이다.
