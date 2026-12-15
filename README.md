<div align="center">

# Toy_ERP

**누구나 쓸 수 있는 인사 ERP + AI 비서**

인사관리 · 근태관리 · 급여관리 · 인사관리 AI 분석 리포트

[한국어](README.md) | [English](README.en.md)

[README](README.md) · [제품 스펙](specs/00-product/spec.md) · [개발 워크플로우](docs/workflow.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [AGENTS](AGENTS.md)

</div>

> **현재 단계: Specify (스펙 작성).** 제품 스펙 v0.6과 1단계(공통 기반), 2단계(결재) 스펙 초안이 작성되었고, 실행 가능한 코드는 아직 없습니다.
> 이 문서의 아키텍처, ERD, 기술 스택, 실행 방법은 **초안 또는 예정**이며 단계가 진행되면서 확정하고 갱신합니다.
> 항목의 상태는 `확정` / `후보` / `예정`으로 표시합니다.

## 목차

- [소개](#소개)
- [프로젝트 목적](#프로젝트-목적)
- [현재 상태](#현재-상태)
- [주요 기능과 스펙 번호](#주요-기능과-스펙-번호)
- [시스템 아키텍처](#시스템-아키텍처)
- [다이어그램](#다이어그램)
- [ERD](#erd)
- [기술 스택](#기술-스택)
- [시작하기](#시작하기)
- [개발 프로세스](#개발-프로세스)
- [브랜치 규칙](#브랜치-규칙)
- [커밋 규칙](#커밋-규칙)
- [이슈 규칙](#이슈-규칙)
- [PR 규칙](#pr-규칙)
- [코드 스타일](#코드-스타일)
- [저장소 관리자 설정](#저장소-관리자-설정)
- [폴더 구조](#폴더-구조)
- [로드맵](#로드맵)
- [기여하기](#기여하기)
- [보안](#보안)
- [라이선스](#라이선스)
- [문의](#문의)

## 소개

Toy_ERP는 인사 업무를 한 시스템에서 처리하고, AI 비서가 담당자의 일을 덜어 주는 **인사 ERP**입니다.
다른 사람도 가져다 쓸 수 있도록 Docker로 같은 환경을 만들 수 있게 하는 것을 목표로 합니다.

시스템은 네 가지입니다.

- **인사관리**: 조직, 직원 정보, 인사발령
- **근태관리**: 출퇴근, 휴가·연차, 초과근무, 월 마감
- **급여관리**: 급여 항목 설정, 급여 계산, 급여명세서, 급여 마감·확정
- **인사관리 AI 분석 리포트**: 인력 현황, 근태 패턴, 인건비 추이의 집계와 해석

여기에 **AI 비서**가 붙습니다. 로그인한 사용자의 오늘·이번 주 업무를 모든 시스템에서 모아 보여주고, 미결 결재를 요약하고, 자연어 질문에 답하고, 단순 반복 업무의 초안을 만들어 줍니다.

Toy_ERP의 특징은 다음과 같습니다.

- 회사(테넌트) 단위로 데이터를 격리하는 SaaS 구조 (`PRIN-001`)
- 사용자의 권한 안에서만 동작하는 AI 비서. 권한이 없는 데이터는 존재 여부도 알려주지 않습니다 (`AIA-AC-006`, `AIA-AC-007`)
- 급여·계좌 등 인사 민감정보의 최소 노출, 마스킹, 조회 감사 (`PRIN-008`, `PRIN-009`)
- 회사 수나 직원 수의 상한을 가정하지 않는 설계 (`PRIN-007`)
- AI는 개인의 채용·평가·징계·해고 같은 인사 결정을 대신하지 않음 (`NG-8`)
- 스펙 주도 개발(SDD)과 사람·AI 협업 (Claude 구현, Codex 검토, Cursor 검증)
- Docker로 누구나 같은 환경에서 실행 (예정)

## 프로젝트 목적

| 번호 | 목적 |
|---|---|
| G-1 | 회사가 직원 인사정보, 근태, 급여를 한 시스템에서 관리하고 인사 → 근태 → 급여로 데이터가 이어진다 |
| G-2 | 로그인한 사용자의 오늘·이번 주 업무를 AI 비서가 모든 시스템에서 모아 보여준다 |
| G-3 | 단순 반복 인사 업무를 AI 비서가 초안까지 만들어 준다 |
| G-4 | (프로젝트 목표) 포트폴리오 완성도, 설계를 작성자가 직접 설명할 수 있을 것, 학습 병행, 서비스화 가능성 |
| G-5 | 인사 데이터를 집계·분석해 인사 담당자와 경영진에게 리포트를 제공한다 |

범위에서 제외하는 것(비목표, `NG-n`)은 [제품 스펙](specs/00-product/spec.md) 3장에 있습니다. 세무·4대보험 신고, 연말정산, 은행 이체, 모바일 앱, 외부 시스템 연동이 여기에 해당합니다.

## 현재 상태

| 단계 | 내용 | 상태 |
|---|---|---|
| 0 | 제품 스펙(Specify): 목표, 비목표, 사용자, 시스템 카탈로그, 공통 원칙, AI 비서 요구사항 | 진행 중 (v0.2) |
| 1 | 공통 기반: 테넌트, 계정·인증, 권한, 감사 로그, 업무(Work Item) | 예정 |
| 2 | 인사관리 + 결재 | 예정 |
| 3 | 근태관리 | 예정 |
| 4 | 급여관리 | 예정 |
| 5 | AI 통합: 분석 리포트, AI 비서 확장 | 예정 |
| 6 | 확장: 증명서, 퇴직금·상여 등 | 예정 |

## 주요 기능과 스펙 번호

### 스펙 번호 체계

| 접두사 | 의미 | 예 |
|---|---|---|
| `G-n` / `NG-n` | 목표 / 비목표 | `G-2` |
| `SYS-nn` | 시스템(기능 단위) | `SYS-22` 휴가·연차 |
| `PRIN-nnn` | 모든 기능이 지키는 공통 원칙 | `PRIN-001` |
| `AIA-FR/AC/EC-nnn` | AI 비서의 기능 요구사항 / 수용 기준 / 엣지 케이스 | `AIA-FR-005` |
| `FND-FR/AC/EC-nnn` | 공통 기반(1단계)의 기능 요구사항 / 수용 기준 / 엣지 케이스 | `FND-FR-001` |
| `APR-FR/AC/EC-nnn` | 결재(2단계)의 기능 요구사항 / 수용 기준 / 엣지 케이스 | `APR-FR-001` |
| `Q-nn` | 열린 질문(아직 정하지 않은 결정) | `Q-05` |
| `T-nnn` | 구현 작업(`tasks.md`) | `T-003` |

기능별 상세 스펙은 `specs/<번호>-<기능>/spec.md`에 같은 방식(FR/AC/EC)으로 번호를 붙여 작성합니다.

### 시스템 카탈로그

단계는 [로드맵](#로드맵)의 번호입니다.

**공통 기반**

| 스펙 번호 | 기능 | 단계 | 상세 스펙 |
|---|---|---|---|
| SYS-01 | 테넌트·회사: 회사 단위 데이터 격리, 회사별 설정(시간대, 급여 기준일 등) | 1 | [초안](specs/01-foundation/spec.md) |
| SYS-02 | 계정·인증: 로그인, 계정과 직원 연결 | 1 | [초안](specs/01-foundation/spec.md) |
| SYS-03 | 역할·권한: 역할·조직·데이터 범위 기반 권한, 급여 등 민감 영역 분리 | 1 | [초안](specs/01-foundation/spec.md) |
| SYS-04 | 감사 로그: 중요 변경, 민감정보 조회, AI 도구 호출, 감사 로그 조회 기록과 최소 3년 보관 | 1 | [초안](specs/01-foundation/spec.md) |
| SYS-05 | 업무(Work Item): 모든 시스템의 사용자별 할 일을 하나의 모델로 모음 | 1 | [초안](specs/01-foundation/spec.md) |
| SYS-06 | 결재(승인 워크플로우): 휴가·근태 신청, 인사발령 승인 | 2 | [초안](specs/02-hr-approval/spec.md) |

**인사관리**

| 스펙 번호 | 기능 | 단계 | 상세 스펙 |
|---|---|---|---|
| SYS-10 | 조직·직책: 조직도, 직책 체계(팀원, 팀장, 파트장, 본부장, 대표이사) | 2 | 결재선에 필요한 규칙만 [초안](specs/02-hr-approval/spec.md) |
| SYS-11 | 직원 인사정보: 인적사항, 소속·직책 변경 이력, 입퇴사, 계약 | 2 | 예정 |
| SYS-12 | 인사발령: 기안 → 승인 → 직원 정보 반영, 이력 | 2 | 예정 |
| SYS-13 | 증명서·인사 문서: 재직증명서 등 발급 | 후속 | 카탈로그만 |

**근태관리**

| 스펙 번호 | 기능 | 단계 | 상세 스펙 |
|---|---|---|---|
| SYS-20 | 근무 기준: 근무 유형, 근무 시간, 휴일 캘린더 | 3 | 예정 |
| SYS-21 | 출퇴근 기록: 기록과 정정 (입력 방식은 `Q-15`) | 3 | 예정 |
| SYS-22 | 휴가·연차: 연차 발생, 사용, 잔여 | 3 | 예정 |
| SYS-23 | 초과·야간·휴일 근무: 신청과 집계 | 3 | 예정 |
| SYS-24 | 근태 신청·승인: 휴가, 정정, 초과근무를 `SYS-06`으로 승인 | 3 | 예정 |
| SYS-25 | 근태 마감·집계: 월 마감, 급여 계산용 집계 | 3 | 예정 |

**급여관리**

| 스펙 번호 | 기능 | 단계 | 상세 스펙 |
|---|---|---|---|
| SYS-30 | 급여 항목·기준: 지급·공제 항목, 급여 규정, 법정 요율을 설정값으로 관리 | 4 | 예정 |
| SYS-31 | 급여 계산·대장: 근태 집계와 직원 정보로 월 급여 계산, 급여대장 | 4 | 예정 |
| SYS-32 | 급여명세서: 직원이 본인 명세서 조회 | 4 | 예정 |
| SYS-33 | 급여 마감·확정: 확정 후에는 별도 정정 이력으로만 수정 | 4 | 예정 |
| SYS-34 | 퇴직금·상여 | 후속 | 카탈로그만 |

**AI**

| 스펙 번호 | 기능 | 단계 | 상세 스펙 |
|---|---|---|---|
| SYS-40 | AI 비서: 업무 브리핑, 미결 결재 요약, 자연어 조회, 초안 작성 | 5 (얇은 버전은 2부터) | [스펙 8장](specs/00-product/spec.md) |
| SYS-41 | 인사관리 AI 분석 리포트: 인력 현황, 근태 패턴, 인건비 추이 | 5 | 예정 |

### AI 비서 기능 요구사항

| 스펙 번호 | 기능 |
|---|---|
| AIA-FR-001 | 로그인한 사용자의 오늘 업무 표시 |
| AIA-FR-002 | 로그인한 사용자의 이번 주 업무 표시 |
| AIA-FR-003 | 모든 시스템의 할 일을 하나의 업무(Work Item) 모델로 통합 |
| AIA-FR-004 | 원본 시스템의 변화에 맞춘 업무 목록의 지속 갱신 |
| AIA-FR-005 | 미결 결재 요약 |
| AIA-FR-006 | 사용자가 볼 수 있는 데이터에 대한 자연어 조회 (5단계) |
| AIA-FR-007 | 휴가·근태 신청서 등 단순 반복 업무의 초안 작성 (5단계) |
| AIA-FR-008 | 모든 항목과 답변에 근거 링크 제공 |
| AIA-FR-009 | AI 도구 호출의 감사 로그 기록 |
| AIA-FR-010 | AI가 동작하지 않아도 업무 목록 표시 |

수용 기준(`AIA-AC-001`~`014`), 엣지 케이스(`AIA-EC-001`~`009`), 공통 원칙(`PRIN-001`~`016`), 열린 질문(`Q-01`~`29`)은 [제품 스펙](specs/00-product/spec.md)에 있습니다.

## 시스템 아키텍처

> 상태: **초안 (후보)**. 1단계 설계(`design.md`)에서 확정하고 결정 이유는 `docs/adr/`에 남깁니다.

처음에는 **모듈형 모놀리스**(하나의 서버 안에서 모듈 경계를 나누는 구조)를 후보로 둡니다. 혼자 만들고 설명할 수 있어야 한다는 목표와 규모 확장(`PRIN-007`)을 함께 만족하기 위해서입니다. 모듈 경계가 잘 나뉘면 나중에 분리할 수 있습니다.

```mermaid
flowchart LR
    U["사용자<br/>직원 · 팀장 · 인사 · 급여 · 경영진"]
    subgraph APP["API 서버 (모듈형 모놀리스)"]
        SEC["인증 · 권한 · 테넌트 컨텍스트"]
        subgraph BIZ["업무 모듈"]
            HR["인사관리"]
            ATT["근태관리"]
            PAY["급여관리"]
            WF["결재"]
            WI["업무 Work Item"]
        end
        AI["AI 비서 · 분석 리포트"]
        AUD["감사 로그"]
        JOB["배치 작업<br/>마감 · 집계 · 갱신"]
    end
    DB[("관계형 DB")]
    LLM["외부 LLM<br/>조건부 사용 · Q-05"]
    U --> SEC
    SEC --> BIZ
    SEC --> AI
    BIZ --> DB
    BIZ --> AUD
    AUD --> DB
    AI -->|"사용자 권한으로 조회"| BIZ
    AI -.->|"마스킹된 데이터만"| LLM
    JOB --> BIZ
```

## 다이어그램

### 모듈 의존성

근태는 직원 정보가 있어야 하고, 급여는 직원 정보와 근태 집계가 있어야 계산할 수 있습니다. 이 의존성이 개발 순서(인사 → 근태 → 급여 → AI)를 정합니다.

```mermaid
flowchart TD
    BASE["공통 기반<br/>테넌트 · 계정 · 권한 · 감사 · 업무"]
    HR["인사관리<br/>SYS-10 ~ 12"]
    WF["결재<br/>SYS-06"]
    ATT["근태관리<br/>SYS-20 ~ 25"]
    PAY["급여관리<br/>SYS-30 ~ 33"]
    RPT["AI 분석 리포트<br/>SYS-41"]
    AIA["AI 비서<br/>SYS-40"]
    BASE --> HR
    BASE --> WF
    HR --> ATT
    WF --> ATT
    HR --> PAY
    ATT --> PAY
    HR --> RPT
    ATT --> RPT
    PAY --> RPT
    BASE --> AIA
    WF --> AIA
    ATT --> AIA
    PAY --> AIA
```

### 월 마감 데이터 흐름

```mermaid
flowchart LR
    A["직원 정보 · 발령<br/>SYS-11, SYS-12"] --> B["근태 기록 · 휴가 · 초과근무<br/>SYS-21 ~ 24"]
    B --> C["근태 마감 · 집계<br/>SYS-25"]
    C --> D["급여 계산<br/>SYS-31"]
    A --> D
    E["급여 항목 · 기준<br/>SYS-30"] --> D
    D --> F["급여 마감 · 확정<br/>SYS-33"]
    F --> G["급여명세서<br/>SYS-32"]
    F --> H["분석 리포트<br/>SYS-41"]
```

### AI 비서의 조회 흐름

AI 비서는 사용자의 권한으로만 데이터를 조회하고(`AIA-AC-006`), 권한이 없으면 데이터가 없을 때와 똑같이 답하며(`AIA-AC-007`), LLM에는 마스킹된 값만 전달합니다(`AIA-AC-014`).

```mermaid
sequenceDiagram
    actor U as 사용자
    participant A as AI 비서
    participant T as 조회 도구
    participant P as 권한 검사
    participant D as DB
    participant L as LLM
    U->>A: 질문
    A->>L: 질문과 사용 가능한 도구 목록
    L-->>A: 도구 호출 요청
    A->>T: 도구 호출 (사용자 권한)
    T->>P: 권한 검사 (PRIN-002)
    alt 권한 있음
        P-->>T: 허용
        T->>D: 조회 (테넌트 격리 PRIN-001)
        D-->>T: 결과
        T-->>A: 결과와 근거 링크
    else 권한 없음
        P-->>T: 거부
        T-->>A: 찾을 수 없음 (존재 비노출 PRIN-003)
    end
    A->>L: 마스킹된 도구 결과 (PRIN-008)
    L-->>A: 답변 초안
    A-->>U: 답변과 근거 링크
    A->>A: 도구 호출 감사 로그 기록 (AIA-AC-011)
```

### 예정된 다이어그램

| 다이어그램 | 작성 시점 |
|---|---|
| 클래스 다이어그램 | 각 단계의 `design.md` |
| 결재 상태 머신 | 2단계 |
| 근태 마감 상태 머신 | 3단계 |
| 급여 계산·확정 시퀀스 | 4단계 |
| 배포 구성도(Docker) | 1단계 |

## ERD

> 상태: **개념 모델 초안**. 대표 속성만 적었고, 컬럼·관계·정규화는 1~4단계 `design.md`에서 확정하면서 바뀔 수 있습니다.

```mermaid
erDiagram
    TENANT ||--o{ ACCOUNT : has
    TENANT ||--o{ ORGANIZATION : has
    TENANT ||--o{ EMPLOYEE : has
    TENANT ||--o{ AUDIT_LOG : records
    ORGANIZATION ||--o{ ORGANIZATION : parent_of
    EMPLOYEE ||--o| ACCOUNT : logs_in_as
    EMPLOYEE ||--o{ EMPLOYMENT_HISTORY : has
    ORGANIZATION ||--o{ EMPLOYMENT_HISTORY : assigned_in
    EMPLOYEE ||--o{ PERSONNEL_ORDER : receives
    EMPLOYEE ||--o{ APPROVAL_REQUEST : drafts
    APPROVAL_REQUEST ||--o{ APPROVAL_STEP : has
    EMPLOYEE ||--o{ APPROVAL_STEP : approves
    EMPLOYEE ||--o{ WORK_ITEM : assigned
    EMPLOYEE ||--o{ ATTENDANCE_RECORD : has
    EMPLOYEE ||--o{ LEAVE_BALANCE : has
    EMPLOYEE ||--o{ LEAVE_REQUEST : requests
    PAYROLL_RUN ||--o{ PAYSLIP : produces
    EMPLOYEE ||--o{ PAYSLIP : receives
    PAYSLIP ||--o{ PAYSLIP_ITEM : has
    PAY_ITEM ||--o{ PAYSLIP_ITEM : defines

    TENANT {
        bigint id PK
        string name
        string time_zone
    }
    ACCOUNT {
        bigint id PK
        bigint tenant_id FK
        bigint employee_id FK
        string login_id
        string password_hash
    }
    ORGANIZATION {
        bigint id PK
        bigint tenant_id FK
        bigint parent_id FK
        string name
    }
    EMPLOYEE {
        bigint id PK
        bigint tenant_id FK
        string employee_no
        string name
        date hired_on
        date resigned_on
        string status
    }
    EMPLOYMENT_HISTORY {
        bigint id PK
        bigint employee_id FK
        bigint organization_id FK
        string position
        date started_on
        date ended_on
    }
    PERSONNEL_ORDER {
        bigint id PK
        bigint employee_id FK
        bigint approval_request_id FK
        string order_type
        date effective_on
        string status
    }
    APPROVAL_REQUEST {
        bigint id PK
        bigint tenant_id FK
        bigint drafter_id FK
        string request_type
        string status
        timestamp submitted_at
    }
    APPROVAL_STEP {
        bigint id PK
        bigint approval_request_id FK
        bigint approver_id FK
        int step_no
        string status
        timestamp decided_at
    }
    WORK_ITEM {
        bigint id PK
        bigint tenant_id FK
        bigint assignee_id FK
        string item_type
        string title
        timestamp due_at
        string status
        string source_type
        string source_id
    }
    ATTENDANCE_RECORD {
        bigint id PK
        bigint tenant_id FK
        bigint employee_id FK
        date work_date
        timestamp clock_in
        timestamp clock_out
        string status
    }
    LEAVE_BALANCE {
        bigint id PK
        bigint employee_id FK
        string leave_type
        int year
        decimal accrued_days
        decimal used_days
    }
    LEAVE_REQUEST {
        bigint id PK
        bigint employee_id FK
        bigint approval_request_id FK
        string leave_type
        date start_date
        date end_date
        string status
    }
    PAY_ITEM {
        bigint id PK
        bigint tenant_id FK
        string name
        string kind
    }
    PAYROLL_RUN {
        bigint id PK
        bigint tenant_id FK
        date pay_month
        string status
        timestamp confirmed_at
    }
    PAYSLIP {
        bigint id PK
        bigint payroll_run_id FK
        bigint employee_id FK
        decimal gross_amount
        decimal net_amount
    }
    PAYSLIP_ITEM {
        bigint id PK
        bigint payslip_id FK
        bigint pay_item_id FK
        decimal amount
    }
    AUDIT_LOG {
        bigint id PK
        bigint tenant_id FK
        bigint actor_id
        string action
        string target_type
        string target_id
        timestamp occurred_at
    }
```

ERD를 읽을 때 알아둘 점은 다음과 같습니다.

- 모든 업무 테이블은 회사를 구분하는 `tenant_id`를 가집니다. 격리 방식(공유 스키마 또는 스키마 분리)은 `Q-02`에서 정합니다.
- `EMPLOYMENT_HISTORY`는 소속·직위가 바뀐 시점을 남기기 위한 이력 테이블입니다. 인사발령(`SYS-12`)이 이를 갱신합니다.
- `WORK_ITEM`의 `source_type`과 `source_id`는 같은 원본 이벤트가 반복돼도 업무가 한 번만 만들어지게 하는 기준입니다 (`AIA-EC-003`).
- 급여·계좌 등 민감 필드는 `PRIN-008`에 따라 보호하며 대상 필드는 `SYS-11`과 `SYS-30` 스펙에서 정합니다. 고유식별정보(주민등록번호 등)는 저장하지 않는 것이 기본입니다 (`Q-11`).
- 급여가 확정되면(`SYS-33`) `PAYSLIP`은 수정하지 않고 별도 정정 이력으로만 바꿉니다.

### 한글 ERD

위 ERD와 같은 모델을 한글 이름으로 다시 그린 것입니다. 개체, 속성, 관계는 위와 같으며, 한쪽을 바꾸면 다른 쪽도 같이 바꿉니다. 속성 이름은 영문 속성을 그대로 옮겼습니다. (예: `tenant_id`는 `회사ID`, `hired_on`은 `입사일`)

```mermaid
erDiagram
    회사 ||--o{ 계정 : "보유"
    회사 ||--o{ 조직 : "보유"
    회사 ||--o{ 직원 : "보유"
    회사 ||--o{ 감사로그 : "기록"
    조직 ||--o{ 조직 : "하위 조직"
    직원 ||--o| 계정 : "로그인 계정"
    직원 ||--o{ 인사이력 : "이력"
    조직 ||--o{ 인사이력 : "소속 이력"
    직원 ||--o{ 인사발령 : "발령 대상"
    직원 ||--o{ 결재요청 : "기안"
    결재요청 ||--o{ 결재단계 : "단계"
    직원 ||--o{ 결재단계 : "결재"
    직원 ||--o{ 업무 : "담당"
    직원 ||--o{ 출퇴근기록 : "출퇴근"
    직원 ||--o{ 연차잔액 : "연차 보유"
    직원 ||--o{ 휴가신청 : "신청"
    급여회차 ||--o{ 급여명세서 : "산출"
    직원 ||--o{ 급여명세서 : "수령"
    급여명세서 ||--o{ 급여명세서항목 : "항목"
    급여항목 ||--o{ 급여명세서항목 : "정의"

    회사 {
        bigint 회사ID PK
        string 회사명
        string 시간대
    }
    계정 {
        bigint 계정ID PK
        bigint 회사ID FK
        bigint 직원ID FK
        string 로그인ID
        string 비밀번호해시
    }
    조직 {
        bigint 조직ID PK
        bigint 회사ID FK
        bigint 상위조직ID FK
        string 조직명
    }
    직원 {
        bigint 직원ID PK
        bigint 회사ID FK
        string 사번
        string 이름
        date 입사일
        date 퇴사일
        string 상태
    }
    인사이력 {
        bigint 인사이력ID PK
        bigint 직원ID FK
        bigint 조직ID FK
        string 직위
        date 시작일
        date 종료일
    }
    인사발령 {
        bigint 발령ID PK
        bigint 직원ID FK
        bigint 결재요청ID FK
        string 발령유형
        date 발효일
        string 상태
    }
    결재요청 {
        bigint 결재요청ID PK
        bigint 회사ID FK
        bigint 기안자ID FK
        string 요청유형
        string 상태
        timestamp 상신시각
    }
    결재단계 {
        bigint 결재단계ID PK
        bigint 결재요청ID FK
        bigint 결재자ID FK
        int 단계번호
        string 상태
        timestamp 결정시각
    }
    업무 {
        bigint 업무ID PK
        bigint 회사ID FK
        bigint 담당자ID FK
        string 업무유형
        string 제목
        timestamp 기한
        string 상태
        string 원본유형
        string 원본ID
    }
    출퇴근기록 {
        bigint 출퇴근기록ID PK
        bigint 회사ID FK
        bigint 직원ID FK
        date 근무일
        timestamp 출근시각
        timestamp 퇴근시각
        string 상태
    }
    연차잔액 {
        bigint 연차잔액ID PK
        bigint 직원ID FK
        string 휴가유형
        int 연도
        decimal 발생일수
        decimal 사용일수
    }
    휴가신청 {
        bigint 휴가신청ID PK
        bigint 직원ID FK
        bigint 결재요청ID FK
        string 휴가유형
        date 시작일
        date 종료일
        string 상태
    }
    급여항목 {
        bigint 급여항목ID PK
        bigint 회사ID FK
        string 항목명
        string 구분
    }
    급여회차 {
        bigint 급여회차ID PK
        bigint 회사ID FK
        date 급여월
        string 상태
        timestamp 확정시각
    }
    급여명세서 {
        bigint 명세서ID PK
        bigint 급여회차ID FK
        bigint 직원ID FK
        decimal 총지급액
        decimal 실수령액
    }
    급여명세서항목 {
        bigint 명세서항목ID PK
        bigint 명세서ID FK
        bigint 급여항목ID FK
        decimal 금액
    }
    감사로그 {
        bigint 감사로그ID PK
        bigint 회사ID FK
        bigint 수행자ID
        string 행위
        string 대상유형
        string 대상ID
        timestamp 발생시각
    }
```

영문 이름과 한글 이름의 대응은 다음과 같습니다.

| 영문 | 한글 | 설명 |
|---|---|---|
| `TENANT` | 회사 | 데이터를 구분하는 회사(테넌트) |
| `ACCOUNT` | 계정 | 직원과 연결된 로그인 계정 |
| `ORGANIZATION` | 조직 | 부서·팀. 상위 조직을 가질 수 있음 |
| `EMPLOYEE` | 직원 | 인적사항과 입사·퇴사 정보 |
| `EMPLOYMENT_HISTORY` | 인사이력 | 소속·직위가 바뀐 시점별 이력 |
| `PERSONNEL_ORDER` | 인사발령 | 직원에게 내리는 발령과 발효일 |
| `APPROVAL_REQUEST` | 결재요청 | 휴가·발령 등의 결재 요청 |
| `APPROVAL_STEP` | 결재단계 | 결재 요청의 단계별 결재자와 결정 |
| `WORK_ITEM` | 업무 | 모든 시스템의 할 일을 모은 항목(Work Item) |
| `ATTENDANCE_RECORD` | 출퇴근기록 | 근무일별 출근·퇴근 시각 |
| `LEAVE_BALANCE` | 연차잔액 | 연도별 발생일수와 사용일수 |
| `LEAVE_REQUEST` | 휴가신청 | 휴가 기간과 승인 상태 |
| `PAY_ITEM` | 급여항목 | 지급·공제 항목의 정의 |
| `PAYROLL_RUN` | 급여회차 | 월 급여 계산 한 번(확정 시각 포함) |
| `PAYSLIP` | 급여명세서 | 직원별 급여 계산 결과 |
| `PAYSLIP_ITEM` | 급여명세서항목 | 명세서의 항목별 금액 |
| `AUDIT_LOG` | 감사로그 | 중요한 변경, 민감정보 조회, AI 도구 호출 기록 |

`인사발령`과 `휴가신청`이 가진 `결재요청ID`는 `결재요청`을 가리키는 외래 키지만, 두 ERD 모두 이 관계선은 아직 그리지 않았습니다. 관계의 수(1:1 또는 1:N)는 `SYS-12`, `SYS-24` 설계에서 정합니다.

## 기술 스택

| 영역 | 기술 | 상태 |
|---|---|---|
| 언어 / 런타임 | Java (JDK 17 이상) | 후보 |
| 프레임워크 | Spring Boot | 후보 |
| 영속성 | Spring Data JPA, Hibernate | 후보 |
| 데이터베이스 | 관계형 DB (종류는 1단계 설계에서 결정) | 미정 |
| 배치 · 스케줄러 | Quartz (JDBC JobStore): 급여 계산, 근태 마감, 업무 갱신 | 후보 |
| 인증 | JWT 또는 세션 (`Q-01`) | 미정 |
| 파일 저장 | AWS S3 (첨부 파일 기능이 생기면) | 후보 (선택) |
| AI | LLM 제공자와 호출 방식 (`Q-05`) | 미정 |
| 빌드 | Gradle | 후보 |
| 컨테이너 | Docker, Docker Compose | 예정 |
| 화면 | API와 문서 우선, 화면은 얇게 (`Q-07`) | 미정 |
| 문서 · 다이어그램 | Markdown, Mermaid | 확정 |
| 협업 | GitHub, Claude Code · Codex · Cursor | 확정 |

`후보`와 `미정`은 각 단계의 `design.md`에서 대안과 선택 이유를 비교한 뒤 확정합니다.

## 시작하기

> 아직 실행 가능한 코드가 없습니다. 아래는 구현이 시작되면 그대로 쓸 **실행 방법의 틀**이며, 확정되는 대로 갱신합니다.

### 사전 준비

| 도구 | 용도 | 상태 |
|---|---|---|
| Git | 저장소 받기 | 필수 |
| JDK 17 이상 | 직접 빌드·실행할 때 | 후보 (Spring Boot 3 기준) |
| Docker, Docker Compose | 컨테이너로 실행할 때 | 예정 |

### 저장소 받기

```bash
git clone https://github.com/james-taeil/Toy_ERP.git
cd Toy_ERP
```

### 프로젝트 실행하기

**application.yml**

실제 값은 저장소에 올리지 않습니다. `application-local.yml`(Git이 무시하는 파일)이나 환경 변수에 넣어서 사용하세요.

```yaml
# Spring, DB properties setting
spring:
  datasource:
    url: # DB Address
    driver-class-name: # DB Driver
    username: # DB Username
    password: # DB Password

  jpa:
    hibernate:
      ddl-auto: update # 개발 환경 전용. 운영에서는 사용하지 않는다 (마이그레이션 도구는 1단계 설계에서 결정)
    properties:
      hibernate:
        default_batch_fetch_size: 100

  # 배치 스케줄러: 급여 계산, 근태 마감, 업무 갱신 (후보)
  quartz:
    auto-startup: true
    job-store-type: jdbc
    jdbc:
      initialize-schema: never
    overwrite-existing-jobs: false

# S3 properties setting (선택: 첨부 파일 기능이 생기면)
cloud:
  aws:
    s3:
      bucket: # S3 bucketName
    credentials:
      accessKey: # S3 accessKey
      secretKey: # S3 secretKey
    region:
      static: ap-northeast-2
    stack:
      auto: false

# JWT properties setting (후보: 인증 방식은 Q-01에서 확정)
jwt:
  secret: # JWT key
```

**build and test**

```bash
$ ./gradlew clean build
```

**run**

```bash
$ java -jar ./build/libs/server-0.0.1-SNAPSHOT.jar
```

> 위 `.jar` 이름은 예시이고, Gradle Wrapper와 빌드 설정은 1단계에서 추가합니다.

### Docker로 실행하기 (예정)

다른 사람도 같은 환경에서 실행할 수 있도록 Docker Compose 구성을 추가할 예정입니다. 추가되면 다음 순서로 실행합니다.

```bash
# 1. 환경 변수 파일 만들기 (.env는 Git이 무시하므로 비밀 값을 넣어도 올라가지 않는다)
cp .env.example .env

# 2. 이미지 빌드와 컨테이너 실행
docker compose up -d --build

# 3. 로그 확인
docker compose logs -f app

# 4. 중지
docker compose down
```

| 예정된 컨테이너 | 역할 |
|---|---|
| `app` | API 서버 |
| `db` | 관계형 DB (종류는 1단계에서 결정) |

현재 저장소에는 `Dockerfile`, `docker-compose.yml`, `.env.example`이 없습니다. DB 종류를 정하는 1단계 설계 때 함께 추가합니다.

### 비밀 값 관리

- API 키, DB 비밀번호, 토큰 등 비밀 값은 `.env`, `application-local.yml`, 환경 변수에만 둡니다. 이 파일들은 `.gitignore`에 포함되어 있습니다.
- 테스트에는 가짜 데이터만 사용합니다. 실제 직원 정보나 급여는 어디에도 올리지 않습니다. ([SECURITY.md](SECURITY.md))

## 개발 프로세스

이 프로젝트는 **스펙 주도 개발(SDD)** 로 진행합니다. 코드보다 스펙이 먼저이고, 스펙이 구현과 검증의 기준입니다.

```mermaid
flowchart LR
    S["Specify<br/>spec.md"] --> P["Plan<br/>design.md"] --> T["Tasks<br/>tasks.md"] --> I["Implement<br/>Claude 구현 · Codex 검토"] --> V["Verify<br/>Cursor"] --> M["머지<br/>Owner 승인"]
```

| 역할 | 도구 | 하는 일 |
|---|---|---|
| Author | Claude | 작업(T-xxx)을 구현하고 PR을 만든다 |
| Reviewer | Codex | 스펙 기준으로 검토하고, 심각한 문제는 직접 수정한다 |
| Verifier | Cursor | 스펙 대비 검증 결과를 보고한다 (코드는 수정하지 않음) |
| Owner | 사람 | 스펙·설계 결정과 최종 머지를 승인한다 |

구현은 **Claude가 만들고 → Codex가 검토·수정하고 → Claude가 다시 검토하는 핑퐁을 최대 3라운드** 하고, 심각한 문제가 없으면 일찍 끝냅니다. 그 뒤 Cursor가 검증합니다. 자세한 규칙은 [`docs/workflow.md`](docs/workflow.md)와 [`AGENTS.md`](AGENTS.md)에 있습니다.

## 브랜치 규칙

- `main`은 검토를 마친 상태만 둡니다. **직접 push하지 않고** 모든 변경은 PR로 합칩니다.
- 브랜치는 `main`에서 **기능별로** 새로 만들고, 작업이 끝나면 PR과 함께 닫습니다(삭제).

```bash
$ git switch -c dev/back/feat/login
```

**이름 형식**

| 접두사 | 영역 | 형식 | 예 |
|---|---|---|---|
| `dev/back/` | 백엔드 개발 | `dev/back/<type>/<기능명>` | `dev/back/feat/login` |
| `dev/client/` | 프론트엔드 개발 | `dev/client/<type>/<기능명>` | `dev/client/modify/mainpage` |
| `docs/` | 문서·스펙 | `docs/<기능명>` | `docs/project-bootstrap` |

- `<type>`은 [커밋 규칙](#커밋-규칙)의 Type과 같은 값입니다. 자주 쓰는 것은 `feat`(기능을 새로 추가할 때), `fix`(버그 수정 시), `modify`(기능 수정 시)입니다.
- `<기능명>`은 **PR 이름을 따라갑니다**. PR 제목에서 `[그룹]`, `#이슈번호`, `type:`을 빼고 남은 요약을 소문자 kebab-case로 바꿉니다.
  - PR 제목: `[Server] #2, #3, #4, #23 feat: email login, logout, signup feature`
  - 브랜치: `dev/back/feat/email-login-logout-signup-feature`
- `dev/back`, `dev/client`는 브랜치가 아니라 **접두사**입니다. 같은 이유로 `dev`라는 이름의 브랜치도 만들지 않습니다. Git은 `dev` 브랜치와 `dev/...` 브랜치를 동시에 만들 수 없습니다.

**작업 순서**

1. 이슈를 만든다 ([이슈 규칙](#이슈-규칙))
2. `main`에서 브랜치를 만든다
3. 작업하고 커밋한다 ([커밋 규칙](#커밋-규칙))
4. PR을 만든다 ([PR 규칙](#pr-규칙))
5. 핑퐁 검토와 Cursor 검증을 거쳐 Owner가 승인하고 머지한다
6. 머지하면 **PR이 닫히고, 이슈가 닫히고, 브랜치가 삭제된다**

## 커밋 규칙

**형식**

```
[Group] #이슈번호 Type: 요약

[Server] #3 Feat: Add login API
[Client] #14 Feat: Add mainpage
[Docs] #40 Docs: Add product spec
```

- **Group**: `Server`, `Client`, `Docs`
- **Type**: 첫 글자를 대문자로 씁니다.

| Type | 의미 |
|---|---|
| `Feat` | 새로운 기능 추가 |
| `Fix` | 버그 수정 |
| `Docs` | 문서 수정 |
| `Modify` | 수정 |
| `Correct` | 문법 오류, 타입 변경, 오타 수정 |
| `Update` | 버전 업데이트 |
| `Move` | 코드나 파일 이동 |
| `Refactor` | 코드 리팩토링 |

- 한 커밋은 한 목적입니다.

**좋은 커밋 메시지를 위한 8가지 약속**

git 커밋 메시지의 보편적인 약속을 이 프로젝트의 형식에 맞춰 적용합니다.

| # | 약속 | 이 프로젝트에서는 |
|---|---|---|
| 1 | 제목과 본문을 한 줄 띄워 분리하기 | 그대로 지킵니다. `git log --oneline`에 제목만 보입니다 |
| 2 | 제목은 영문 기준 50자 이내로 | `Type:` 뒤의 요약을 50자 이내로 쓰고, 접두를 포함한 제목 전체는 72자를 넘기지 않습니다 |
| 3 | 제목 첫 글자를 대문자로 | `Feat`처럼 Type의 첫 글자를 대문자로 씁니다 |
| 4 | 제목 끝에 `.` 금지 | 그대로 지킵니다 |
| 5 | 제목은 명령조로 | `Add`, `Fix`, `Remove`처럼 동사원형으로 시작합니다. 헷갈리면 "If applied, this commit will …" 뒤에 붙여 읽어 봅니다 |
| 6 | 제목(이나 본문)에 이슈 번호 붙이기 | 형식에 `#이슈번호`가 들어 있습니다 |
| 7 | 본문은 영문 기준 72자마다 줄 바꾸기 | 그대로 지킵니다 |
| 8 | 본문은 어떻게보다 무엇을, 왜에 맞춰 작성하기 | 어떻게는 코드가 말해 줍니다. 무엇을 바꿨고 왜 바꿨는지를 씁니다 |

- 제목은 영어를 권장합니다. 한글로 쓸 때는 1~5번을 유연하게 적용해도 됩니다. 예: `[Server] #7 Modify: 인증 메서드 수정`
- 본문은 한국어로 써도 됩니다. 제목과 달리 명령조로 쓸 필요가 없고, 과거형이나 현재형 평서문으로 씁니다.
- 이슈는 커밋이 아니라 **PR 본문의 `Closes #이슈번호`** 로 닫습니다.

예시:

```
[Server] #3 Feat: Add email login API

Issue a JWT after verifying the password so that clients do not need
to send their credentials with every request. Token expiry is read
from the settings instead of being hard-coded.
```

## 이슈 규칙

작업을 시작하기 전에 이슈를 만들고, 형식은 [이슈 템플릿](.github/ISSUE_TEMPLATE/task.md)을 따릅니다. 이슈는 PR과 연결되어, PR이 머지되면 함께 닫힙니다.

**제목**: `[Group] 기능 - detail` (예: `[Server] 프로필 이미지 - 등록 및 업로드 구현`)

**본문**

```
ISSUE

* Group: `server`
* Type: `feature`
* Detail: 프로필 이미지 등록 및 업로드 구현

TODO

1. [ ] 프로필 이미지 등록 및 업로드 구현

Estimated time
`3h`

Labels

* Estimated time: `E: 3h`
* Group: `server`
* Sprint: `Sprint3`
* Urgency: `High`
```

| 항목 | 값 |
|---|---|
| Group | `server`, `client`, `docs` |
| Type | `feature`, `bug`, `delete`, `docs`, `refactor` |
| Estimated time | `0.5h`, `1h`, `1.5h`, `2h`, `2.5h`, `3h` 중 하나 (라벨은 `E: 1h`처럼) |
| Sprint | `Sprint1`, `Sprint2`, `Sprint3` … |
| Urgency | `High`, `Middle`, `Low` |

- 이슈에 적은 `Labels`는 GitHub 라벨로도 만들어서 붙입니다. 라벨은 저장소에 한 번 만들어 두고 재사용합니다.
- 이슈 하나는 `tasks.md`의 작업(`T-xxx`) 하나 이상에 대응합니다. TODO 항목 끝에 `(T-003)`처럼 적으면 추적하기 쉽습니다.

## PR 규칙

**제목 형식**

```
[Server] #2, #3, #4, #23 feat: email login, logout, signup feature
[Client] #31 fix: login form validation
[Docs] #40 docs: add product spec
```

- `[그룹]`은 `Server`, `Client`, `Docs` 중 하나이고, `#숫자`는 이 PR이 해결하는 이슈 번호입니다.
- PR 번호는 GitHub가 제목 뒤에 자동으로 붙입니다.

**본문**

- [PR 템플릿](.github/pull_request_template.md)을 채웁니다. 요구사항 연결표와 핑퐁 로그가 필수입니다.
- 이슈를 닫으려면 본문에 `Closes #2`처럼 한 줄에 하나씩 씁니다. `close`/`closes`/`closed`, `fix`/`fixes`/`fixed`, `resolve`/`resolves`/`resolved` 모두 같은 기능을 합니다.

**자동으로 닫히는 것**

- PR이 `main`에 머지되면 PR이 닫히고, 본문의 `Closes #이슈번호`에 해당하는 이슈도 함께 닫힙니다. (이슈 자동 닫기는 PR의 대상이 기본 브랜치일 때 동작합니다)
- 작업 브랜치는 [저장소 관리자 설정](#저장소-관리자-설정)을 켜 두면 머지 후 자동으로 삭제됩니다.

**머지 방식**

- `main`의 룰셋에 따라 **squash 머지만** 허용합니다. PR 하나가 `main`에 커밋 하나로 남고, 그 커밋의 제목은 PR 제목입니다. 그래서 PR 제목 형식을 지키는 것이 중요합니다.
- 머지 커밋은 선형 이력 규칙 때문에 쓸 수 없습니다. PR 브랜치 안의 커밋들은 한 목적씩 나누어 두어도 `main`에서는 하나로 합쳐집니다.

## 코드 스타일

| 대상 | 규칙 | 예 |
|---|---|---|
| 변수 이름 | Camel-Case | `userName`, `payrollRun` |
| 파일 이름(React 훅 파일 제외), 생성자(클래스) 이름 | Pascal-Case | `LoginService.java`, `PayrollRun` |
| React 훅 파일 | 함수 이름과 같은 Camel-Case. `use`로 시작 | `useAuth.ts` |

## 저장소 관리자 설정

저장소 관리자가 GitHub에서 한 번 설정해야 하는 항목입니다. 코드로 대신할 수 없어서 체크리스트로 남깁니다. 이 저장소에는 `[x]` 항목이 적용되어 있습니다.

- [x] **Settings → General → Pull Requests → "Automatically delete head branches"** 켜기: 머지 후 작업 브랜치를 자동 삭제
- [x] **Settings → Rules → Rulesets**에서 `main` 보호 룰셋 만들기 (아래 "`main` 룰셋" 참고)
- [x] **Settings → 왼쪽 사이드바 "Security" 영역의 Advanced Security → Private vulnerability reporting → Enable**: 비공개 취약점 신고 켜기 ([SECURITY.md](SECURITY.md) 참고). GitHub 화면 버전에 따라 이 메뉴가 "Security and quality" 영역 아래에 있을 수 있습니다.
- [ ] 이슈·PR 라벨 만들기: `E: 0.5h`~`E: 3h`, `server`, `client`, `docs`, `Sprint1`~, `High`, `Middle`, `Low`, 핑퐁 차례용 `turn:claude`, `turn:codex`, `turn:cursor`, `turn:owner` ([워크플로우](docs/workflow.md) 참고)
- [ ] 라이선스 정하고 `LICENSE` 파일 추가 ([라이선스](#라이선스) 참고)

**`main` 룰셋**

| 설정 | 값 | 이유 |
|---|---|---|
| Enforcement status | Active | 실제로 적용 |
| Target branches | Include default branch | 비워 두면 "Applies to 0 targets"로 어떤 브랜치에도 적용되지 않습니다 |
| Restrict deletions | 켜기 | `main` 삭제 방지 |
| Block force pushes | 켜기 | 이력 덮어쓰기 방지 |
| Require linear history | 켜기 | 머지 커밋을 막고 이력을 한 줄로 유지 |
| Require signed commits | 켜기 | 서명된(Verified) 커밋만 `main`에 들어감. 서명되지 않은 커밋 때문에 머지가 막히면 이 규칙만 해제할 수 있습니다 |
| Require a pull request before merging | 켜기. 필수 승인 0, 머지 방식은 squash만, 대화 해결 필수 | 직접 push 금지. 사람 사용자가 Owner 한 명이고 PR 작성자는 자기 PR을 승인할 수 없어서 승인 수는 0입니다 |

쓰지 않는 규칙: Code Quality 결과 요구는 조직 소유 저장소용(미리보기)이라 이 저장소에서는 쓰지 않습니다. Copilot 자동 리뷰는 [역할](AGENTS.md)에 없는 검토자라 쓰지 않습니다. 빌드·테스트가 정해지면 "Require status checks to pass"를 추가합니다.

## 폴더 구조

```
Toy_ERP/
├─ README.md, README.en.md        프로젝트 소개 (한국어 / English)
├─ CONTRIBUTING.md                기여 가이드
├─ SECURITY.md                    보안 정책
├─ AGENTS.md                      에이전트 공통 규칙 (단일 출처)
├─ CLAUDE.md                      Claude 보충 (AGENTS.md를 가져옴)
├─ .cursor/rules/verify.mdc       Cursor 검증 규칙
├─ .github/
│  ├─ ISSUE_TEMPLATE/task.md      이슈 템플릿
│  └─ pull_request_template.md    PR 템플릿
├─ docs/
│  ├─ workflow.md                 진행 방식과 핑퐁 규칙
│  └─ adr/                        설계 결정 기록 (ADR)
├─ specs/
│  ├─ 00-product/spec.md          제품 레벨 스펙
│  └─ <번호>-<기능>/              기능별 spec.md, design.md, tasks.md (예정)
└─ (예정) 소스 코드, build.gradle, Dockerfile, docker-compose.yml, .env.example
```

## 로드맵

| 단계 | 만드는 것 | 학습·설명 포인트 |
|---|---|---|
| 1 | 공통 기반: `SYS-01`~`05` | 멀티테넌시 방식, 인증·인가, 민감정보 보호, 감사 로그 |
| 2 | 인사관리 + 결재: `SYS-10`~`12`, `SYS-06` | 시점별 이력 모델링, 상태 머신, 조직 트리 |
| 3 | 근태관리: `SYS-20`~`25` | 시간 계산(시간대·경계), 연차 정책 규칙, 마감 집계 |
| 4 | 급여관리: `SYS-30`~`33` | 계산 정확성(소수·반올림), 확정 후 불변성, 대량 배치 처리 |
| 5 | AI 통합: `SYS-41`, `SYS-40` 확장 | 개인정보 보호, LLM 호출 분리, 비용·실패 처리, 평가 |
| 6 | 확장: `SYS-13`, `SYS-34` 등 | 모듈 경계 검증 |

각 단계는 동작하는 데모, `spec.md`·`design.md`·`tasks.md`, 클래스 다이어그램, 시스템 아키텍처, ADR, 설명 게이트 통과로 끝납니다.

## 기여하기

기여를 환영합니다. 코드보다 스펙이 먼저이므로, 먼저 [제품 스펙](specs/00-product/spec.md)과 [CONTRIBUTING.md](CONTRIBUTING.md)를 읽어 주세요. 스펙에 없는 기능을 추가하려면 코드보다 먼저 스펙 PR을 냅니다.

## 보안

이 프로젝트는 급여와 인사 정보를 다루는 것을 목표로 합니다. 취약점은 공개 이슈로 올리지 말고 [SECURITY.md](SECURITY.md)의 방법으로 알려주세요. 비밀 값과 실제 개인정보는 절대 올리지 않습니다.

## 라이선스

**아직 정해지지 않았습니다.** 라이선스가 정해지기 전에는 다른 사람이 코드를 재사용할 권리가 명시되어 있지 않습니다. 다른 사람이 쓸 수 있게 하려면 공개 전에 라이선스를 정하고 `LICENSE` 파일을 추가해야 합니다.

## 문의

- 기술 질문과 기능 제안: GitHub [Issues](../../issues)
- 보안 관련: [SECURITY.md](SECURITY.md)
