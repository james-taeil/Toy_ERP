<div align="center">

# Toy_ERP

**An HR ERP + AI assistant that anyone can run**

HR Management · Attendance · Payroll · HR AI Analytics Reports

[한국어](README.md) | [English](README.en.md)

[README](README.en.md) · [Product spec](specs/00-product/spec.md) · [Workflow](docs/workflow.md) · [Contributing](CONTRIBUTING.md) · [Security](SECURITY.md) · [AGENTS](AGENTS.md)

</div>

> **Current stage: Specify (writing specs).** Product spec v0.7 and the draft specs for stage 1 (foundation) and stage 2 (approvals) are written; there is no runnable code yet.
> The architecture, ERD, tech stack, and run instructions in this document are **drafts or plans**, and will be finalized and updated as each stage progresses.
> Each item is marked `decided`, `candidate`, or `planned`.
> The spec documents themselves (`specs/`, `docs/`, `AGENTS.md`) are written in Korean.

## Table of contents

- [Overview](#overview)
- [Purpose](#purpose)
- [Status](#status)
- [Features and spec IDs](#features-and-spec-ids)
- [System architecture](#system-architecture)
- [Diagrams](#diagrams)
- [ERD](#erd)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Development process](#development-process)
- [Branch rules](#branch-rules)
- [Commit rules](#commit-rules)
- [Issue rules](#issue-rules)
- [PR rules](#pr-rules)
- [Code style](#code-style)
- [Repository admin settings](#repository-admin-settings)
- [Folder structure](#folder-structure)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
- [Contact](#contact)

## Overview

Toy_ERP is an **HR ERP** that handles HR work in one system, with an AI assistant that takes routine work off people's plates.
The goal is to let others run it too, by making the same environment reproducible with Docker.

It has four systems:

- **HR management**: organizations, employee records, personnel orders
- **Attendance**: clock in/out, leave, overtime, monthly closing
- **Payroll**: pay item setup, payroll calculation, payslips, payroll closing and confirmation
- **HR AI analytics reports**: aggregation and interpretation of headcount, attendance patterns, and labor cost trends

An **AI assistant** sits on top. It gathers the signed-in user's work for today and this week from every system, summarizes pending approvals, answers natural-language questions, and drafts simple repetitive tasks.

Key characteristics:

- SaaS structure with data isolated per company (tenant) (`PRIN-001`)
- An AI assistant that works only within the user's permissions; it does not even reveal whether data the user cannot see exists (`AIA-AC-006`, `AIA-AC-007`)
- Minimal exposure, masking, and access auditing for sensitive HR data such as pay and bank accounts (`PRIN-008`, `PRIN-009`)
- A design that assumes no upper limit on the number of companies or employees (`PRIN-007`)
- The AI never makes or replaces HR decisions about individuals such as hiring, evaluation, discipline, or dismissal (`NG-8`)
- Spec-Driven Development with human and AI collaboration (Claude implements, Codex reviews, Cursor verifies)
- Runs in the same environment for everyone via Docker (planned)

## Purpose

| ID | Purpose |
|---|---|
| G-1 | A company manages employee records, attendance, and payroll in one system, with data flowing from HR to attendance to payroll |
| G-2 | The AI assistant gathers the signed-in user's work for today and this week from every system |
| G-3 | The AI assistant drafts simple repetitive HR tasks |
| G-4 | (Project goal) Portfolio-grade completeness, a design the author can explain, learning along the way, and potential as a service |
| G-5 | Aggregate and analyze HR data to give HR staff and executives reports |

Out-of-scope items (non-goals, `NG-n`) are in chapter 3 of the [product spec](specs/00-product/spec.md): tax and social insurance filing, year-end tax settlement, bank transfers, mobile apps, and integrations with external systems.

## Status

| Stage | Content | Status |
|---|---|---|
| 0 | Product spec (Specify): goals, non-goals, users, system catalog, common principles, AI assistant requirements | In progress (v0.2) |
| 1 | Foundation: tenants, accounts and authentication, permissions, audit log, Work Item | Planned |
| 2 | HR management + approvals | Planned |
| 3 | Attendance | Planned |
| 4 | Payroll | Planned |
| 5 | AI integration: analytics reports, AI assistant expansion | Planned |
| 6 | Extensions: certificates, severance and bonus, etc. | Planned |

## Features and spec IDs

### Spec ID scheme

| Prefix | Meaning | Example |
|---|---|---|
| `G-n` / `NG-n` | Goal / Non-goal | `G-2` |
| `SYS-nn` | System (feature unit) | `SYS-22` leave management |
| `PRIN-nnn` | Common principle every feature must follow | `PRIN-001` |
| `AIA-FR/AC/EC-nnn` | AI assistant functional requirement / acceptance criterion / edge case | `AIA-FR-005` |
| `FND-FR/AC/EC-nnn` | Foundation (stage 1) functional requirement / acceptance criterion / edge case | `FND-FR-001` |
| `APR-FR/AC/EC-nnn` | Approvals (stage 2) functional requirement / acceptance criterion / edge case | `APR-FR-001` |
| `Q-nn` | Open question (a decision not yet made) | `Q-05` |
| `T-nnn` | Implementation task (`tasks.md`) | `T-003` |

Detailed specs per feature are written in `specs/<number>-<feature>/spec.md`, numbered the same way (FR/AC/EC).

### System catalog

"Stage" refers to the [roadmap](#roadmap) numbers.

**Foundation**

| Spec ID | Feature | Stage | Detailed spec |
|---|---|---|---|
| SYS-01 | Tenant and company: per-company data isolation, company settings (time zone, payroll cutoff, etc.) | 1 | [Draft](specs/01-foundation/spec.md) |
| SYS-02 | Account and authentication: sign-in, linking accounts to employees | 1 | [Draft](specs/01-foundation/spec.md) |
| SYS-03 | Roles and permissions: permissions by role, organization, and data scope; sensitive areas such as payroll are separated | 1 | [Draft](specs/01-foundation/spec.md) |
| SYS-04 | Audit log: records important changes, sensitive data access, AI tool calls, and audit log views; kept at least 3 years | 1 | [Draft](specs/01-foundation/spec.md) |
| SYS-05 | Work Item: gathers every system's per-user to-dos into one model | 1 | [Draft](specs/01-foundation/spec.md) |
| SYS-06 | Approvals (approval workflow): leave and attendance requests, personnel orders | 2 | [Draft](specs/02-hr-approval/spec.md) |

**HR management**

| Spec ID | Feature | Stage | Detailed spec |
|---|---|---|---|
| SYS-10 | Organization and positions: org chart, position (직책) structure: team member, team lead, part lead, division head, CEO. No grade ranks | 2 | Approval-line rules only: [Draft](specs/02-hr-approval/spec.md) |
| SYS-11 | Employee records: personal details, history of department and position changes, hiring and leaving, contracts | 2 | Planned |
| SYS-12 | Personnel orders: draft → approve → reflect in employee records, with history | 2 | Planned |
| SYS-13 | Certificates and HR documents: employment certificates, etc. | Later | Catalog only |

**Attendance**

| Spec ID | Feature | Stage | Detailed spec |
|---|---|---|---|
| SYS-20 | Work rules: work types, working hours, holiday calendar | 3 | Planned |
| SYS-21 | Clock in/out records: recording and correction (input method is `Q-15`) | 3 | Planned |
| SYS-22 | Leave: accrual, usage, balance | 3 | Planned |
| SYS-23 | Overtime, night, and holiday work: requests and aggregation | 3 | Planned |
| SYS-24 | Attendance requests and approvals: leave, corrections, overtime approved through `SYS-06` | 3 | Planned |
| SYS-25 | Attendance closing and aggregation: monthly closing, aggregates for payroll | 3 | Planned |

**Payroll**

| Spec ID | Feature | Stage | Detailed spec |
|---|---|---|---|
| SYS-30 | Pay items and rules: earnings and deductions, pay policy, statutory rates managed as settings | 4 | Planned |
| SYS-31 | Payroll calculation and ledger: monthly pay from attendance aggregates and employee records | 4 | Planned |
| SYS-32 | Payslips: employees view their own payslips | 4 | Planned |
| SYS-33 | Payroll closing and confirmation: after confirmation, changes only via separate correction records | 4 | Planned |
| SYS-34 | Severance and bonus | Later | Catalog only |

**AI**

| Spec ID | Feature | Stage | Detailed spec |
|---|---|---|---|
| SYS-40 | AI assistant: work briefing, pending approval summary, natural-language queries, drafting | 5 (a thin version from stage 2) | [Spec ch. 8](specs/00-product/spec.md) |
| SYS-41 | HR AI analytics reports: headcount, attendance patterns, labor cost trends | 5 | Planned |

### AI assistant functional requirements

| Spec ID | Feature |
|---|---|
| AIA-FR-001 | Show today's work for the signed-in user |
| AIA-FR-002 | Show this week's work for the signed-in user |
| AIA-FR-003 | Consolidate to-dos from every system into one Work Item model |
| AIA-FR-004 | Keep the work list continuously updated as source systems change |
| AIA-FR-005 | Summarize pending approvals |
| AIA-FR-006 | Natural-language queries over data the user is allowed to see (stage 5) |
| AIA-FR-007 | Draft simple repetitive tasks such as leave and attendance requests (stage 5) |
| AIA-FR-008 | Provide a source link for every item and answer |
| AIA-FR-009 | Record every AI tool call in the audit log |
| AIA-FR-010 | Show the work list even when the AI is unavailable |

The acceptance criteria (`AIA-AC-001`~`014`), edge cases (`AIA-EC-001`~`009`), common principles (`PRIN-001`~`016`), and open questions (`Q-01`~`28`) are in the [product spec](specs/00-product/spec.md).

## System architecture

> Status: **draft (candidate)**. It will be finalized in the stage 1 design (`design.md`), with the reasons recorded in `docs/adr/`.

The first candidate is a **modular monolith** (module boundaries inside a single server). It fits both the goal of being something one person can build and explain, and the need to scale (`PRIN-007`). If the module boundaries are clean, modules can be split out later.

```mermaid
flowchart LR
    U["Users<br/>Employee · Manager · HR · Payroll · Executive"]
    subgraph APP["API server (modular monolith)"]
        SEC["Authentication · Permissions · Tenant context"]
        subgraph BIZ["Business modules"]
            HR["HR management"]
            ATT["Attendance"]
            PAY["Payroll"]
            WF["Approvals"]
            WI["Work Item"]
        end
        AI["AI assistant · Analytics reports"]
        AUD["Audit log"]
        JOB["Batch jobs<br/>closing · aggregation · refresh"]
    end
    DB[("Relational DB")]
    LLM["External LLM<br/>conditional use · Q-05"]
    U --> SEC
    SEC --> BIZ
    SEC --> AI
    BIZ --> DB
    BIZ --> AUD
    AUD --> DB
    AI -->|"queries with the user's permissions"| BIZ
    AI -.->|"masked data only"| LLM
    JOB --> BIZ
```

## Diagrams

### Module dependencies

Attendance needs employee records, and payroll needs employee records and attendance aggregates before it can calculate. These dependencies decide the development order (HR → attendance → payroll → AI).

```mermaid
flowchart TD
    BASE["Foundation<br/>tenant · account · permissions · audit · work"]
    HR["HR management<br/>SYS-10 ~ 12"]
    WF["Approvals<br/>SYS-06"]
    ATT["Attendance<br/>SYS-20 ~ 25"]
    PAY["Payroll<br/>SYS-30 ~ 33"]
    RPT["AI analytics reports<br/>SYS-41"]
    AIA["AI assistant<br/>SYS-40"]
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

### Monthly closing data flow

```mermaid
flowchart LR
    A["Employee records · orders<br/>SYS-11, SYS-12"] --> B["Attendance · leave · overtime<br/>SYS-21 ~ 24"]
    B --> C["Attendance closing · aggregation<br/>SYS-25"]
    C --> D["Payroll calculation<br/>SYS-31"]
    A --> D
    E["Pay items and rules<br/>SYS-30"] --> D
    D --> F["Payroll closing · confirmation<br/>SYS-33"]
    F --> G["Payslips<br/>SYS-32"]
    F --> H["Analytics reports<br/>SYS-41"]
```

### How the AI assistant queries data

The assistant queries data only with the user's own permissions (`AIA-AC-006`), answers exactly as it would for missing data when the user has no permission (`AIA-AC-007`), and passes only masked values to the LLM (`AIA-AC-014`).

```mermaid
sequenceDiagram
    actor U as User
    participant A as AI assistant
    participant T as Query tool
    participant P as Permission check
    participant D as DB
    participant L as LLM
    U->>A: Question
    A->>L: Question and available tools
    L-->>A: Tool call request
    A->>T: Tool call (user permissions)
    T->>P: Permission check (PRIN-002)
    alt Permitted
        P-->>T: Allowed
        T->>D: Query (tenant isolation PRIN-001)
        D-->>T: Result
        T-->>A: Result and source link
    else Not permitted
        P-->>T: Denied
        T-->>A: Not found (existence hidden PRIN-003)
    end
    A->>L: Masked tool result (PRIN-008)
    L-->>A: Draft answer
    A-->>U: Answer and source links
    A->>A: Record tool call in audit log (AIA-AC-011)
```

### Planned diagrams

| Diagram | When |
|---|---|
| Class diagrams | `design.md` of each stage |
| Approval state machine | Stage 2 |
| Attendance closing state machine | Stage 3 |
| Payroll calculation and confirmation sequence | Stage 4 |
| Deployment diagram (Docker) | Stage 1 |

## ERD

> Status: **conceptual model draft**. Only representative attributes are shown; columns, relations, and normalization may change as each stage's `design.md` is finalized (stages 1 to 4).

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

Notes for reading the ERD:

- Every business table carries a `tenant_id` that identifies the company. The isolation method (shared schema or separate schemas) is decided in `Q-02`.
- `EMPLOYMENT_HISTORY` records when department and position changed. Personnel orders (`SYS-12`) update it.
- `source_type` and `source_id` on `WORK_ITEM` ensure a work item is created only once even if the same source event is delivered repeatedly (`AIA-EC-003`).
- Sensitive fields such as pay and bank accounts are protected under `PRIN-008`; the exact fields are defined in the `SYS-11` and `SYS-30` specs. By default, government-issued identifiers (national ID numbers, etc.) are not stored (`Q-11`).
- Once payroll is confirmed (`SYS-33`), `PAYSLIP` is not edited; changes are made only through separate correction records.

## Tech stack

| Area | Technology | Status |
|---|---|---|
| Language / runtime | Java (JDK 17 or later) | Candidate |
| Framework | Spring Boot | Candidate |
| Persistence | Spring Data JPA, Hibernate | Candidate |
| Database | Relational DB (type decided in the stage 1 design) | Undecided |
| Batch / scheduler | Quartz (JDBC JobStore): payroll calculation, attendance closing, work refresh | Candidate |
| Authentication | JWT or sessions (`Q-01`) | Undecided |
| File storage | AWS S3 (when attachments are needed) | Candidate (optional) |
| AI | LLM provider and call method (`Q-05`) | Undecided |
| Build | Gradle | Candidate |
| Containers | Docker, Docker Compose | Planned |
| UI | API and docs first, a thin UI (`Q-07`) | Undecided |
| Docs / diagrams | Markdown, Mermaid | Decided |
| Collaboration | GitHub, Claude Code · Codex · Cursor | Decided |

`Candidate` and `Undecided` items are finalized in each stage's `design.md` after comparing alternatives and recording the reasons.

## Getting started

> There is no runnable code yet. Below is the **shape of the run instructions** that will apply once implementation starts; it will be updated as things are decided.

### Prerequisites

| Tool | Purpose | Status |
|---|---|---|
| Git | Get the repository | Required |
| JDK 17 or later | To build and run directly | Candidate (Spring Boot 3 baseline) |
| Docker, Docker Compose | To run in containers | Planned |

### Get the repository

```bash
git clone https://github.com/james-taeil/Toy_ERP.git
cd Toy_ERP
```

### Running the project

**application.yml**

Do not commit real values. Put them in `application-local.yml` (ignored by Git) or in environment variables.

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
      ddl-auto: update # development only. Do not use in production (the migration tool is decided in the stage 1 design)
    properties:
      hibernate:
        default_batch_fetch_size: 100

  # Batch scheduler: payroll calculation, attendance closing, work refresh (candidate)
  quartz:
    auto-startup: true
    job-store-type: jdbc
    jdbc:
      initialize-schema: never
    overwrite-existing-jobs: false

# S3 properties setting (optional: when attachments are needed)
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

# JWT properties setting (candidate: the auth method is decided in Q-01)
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

> The `.jar` name above is an example. The Gradle Wrapper and build settings will be added in stage 1.

### Running with Docker (planned)

A Docker Compose setup will be added so that others can run the project in the same environment. Once added, run it like this:

```bash
# 1. Create the environment file (.env is ignored by Git, so secrets placed in it are not committed)
cp .env.example .env

# 2. Build images and start containers
docker compose up -d --build

# 3. Follow the logs
docker compose logs -f app

# 4. Stop
docker compose down
```

| Planned container | Role |
|---|---|
| `app` | API server |
| `db` | Relational DB (type decided in stage 1) |

The repository currently has no `Dockerfile`, `docker-compose.yml`, or `.env.example`. They will be added in the stage 1 design, together with the choice of database.

### Managing secrets

- Keep secrets such as API keys, DB passwords, and tokens only in `.env`, `application-local.yml`, or environment variables. These files are listed in `.gitignore`.
- Use fake data only for tests. Never commit real employee records or salaries anywhere. ([SECURITY.md](SECURITY.md))

## Development process

The project follows **Spec-Driven Development (SDD)**. The spec comes before the code, and the spec is the standard for implementation and verification.

```mermaid
flowchart LR
    S["Specify<br/>spec.md"] --> P["Plan<br/>design.md"] --> T["Tasks<br/>tasks.md"] --> I["Implement<br/>Claude builds · Codex reviews"] --> V["Verify<br/>Cursor"] --> M["Merge<br/>Owner approval"]
```

| Role | Tool | What it does |
|---|---|---|
| Author | Claude | Implements a task (T-xxx) and opens the PR |
| Reviewer | Codex | Reviews against the spec and fixes serious problems directly |
| Verifier | Cursor | Reports verification results against the spec (does not edit code) |
| Owner | Human | Approves spec and design decisions and the final merge |

Implementation is a **ping-pong of up to 3 rounds: Claude builds, Codex reviews and fixes, Claude reviews again**; it ends early if there are no serious problems. Cursor then verifies. See [`docs/workflow.md`](docs/workflow.md) and [`AGENTS.md`](AGENTS.md) for the details (written in Korean).

## Branch rules

- `main` holds only reviewed work. **Do not push directly**; every change goes in through a PR.
- Create a new branch from `main` **for each feature**, and close (delete) it together with its PR when the work is done.

```bash
$ git switch -c dev/back/feat/login
```

**Name format**

| Prefix | Area | Format | Example |
|---|---|---|---|
| `dev/back/` | Backend development | `dev/back/<type>/<feature-name>` | `dev/back/feat/login` |
| `dev/client/` | Frontend development | `dev/client/<type>/<feature-name>` | `dev/client/modify/mainpage` |
| `docs/` | Docs and specs | `docs/<feature-name>` | `docs/project-bootstrap` |

- `<type>` is the same value as the Type in the [commit rules](#commit-rules). The common ones are `feat` (adding a new feature), `fix` (fixing a bug), and `modify` (changing an existing feature).
- `<feature-name>` **follows the PR name**: take the PR title, drop the `[group]`, the `#issue numbers`, and `type:`, and turn the remaining summary into lowercase kebab-case.
  - PR title: `[Server] #2, #3, #4, #23 feat: email login, logout, signup feature`
  - Branch: `dev/back/feat/email-login-logout-signup-feature`
- `dev/back` and `dev/client` are **prefixes, not branches**. For the same reason, do not create a branch named `dev`. Git cannot hold a `dev` branch and `dev/...` branches at the same time.

**Workflow**

1. Create an issue ([Issue rules](#issue-rules))
2. Create a branch from `main`
3. Work and commit ([Commit rules](#commit-rules))
4. Open a PR ([PR rules](#pr-rules))
5. After the ping-pong review and Cursor's verification, the Owner approves and merges
6. On merge, **the PR closes, the issue closes, and the branch is deleted**

## Commit rules

**Format**

```
[Group] #issueNumber Type: summary

[Server] #3 Feat: Add login API
[Client] #14 Feat: Add mainpage
[Docs] #40 Docs: Add product spec
```

- **Group**: `Server`, `Client`, `Docs`
- **Type**: capitalize the first letter.

| Type | Meaning |
|---|---|
| `Feat` | Add a new feature |
| `Fix` | Fix a bug |
| `Docs` | Change documentation |
| `Modify` | Modify something |
| `Correct` | Fix grammar errors, change types, correct typos |
| `Update` | Update versions |
| `Move` | Move code or files |
| `Refactor` | Refactor code |

- One purpose per commit.

**Eight promises for good commit messages**

These are the common conventions for git commit messages, applied to this project's format.

| # | Promise | In this project |
|---|---|---|
| 1 | Separate the subject from the body with a blank line | Followed as is. `git log --oneline` then shows only the subject |
| 2 | Keep the subject within 50 characters | Keep the summary after `Type:` within 50 characters, and the whole subject including the prefix within 72 |
| 3 | Capitalize the first letter of the subject | Capitalize the first letter of the Type, as in `Feat` |
| 4 | No `.` at the end of the subject | Followed as is |
| 5 | Use the imperative mood in the subject | Start with a base-form verb such as `Add`, `Fix`, `Remove`. If unsure, check that it reads naturally after "If applied, this commit will …" |
| 6 | Put the issue number in the subject (or body) | The format already contains `#issueNumber` |
| 7 | Wrap the body at 72 characters | Followed as is |
| 8 | Write the body about what and why, not how | The code shows how. Write what you changed and why |

- English subjects are recommended. When you write a subject in Korean, you may apply promises 1 to 5 flexibly. Example: `[Server] #7 Modify: 인증 메서드 수정`
- The body may be written in Korean. Unlike the subject, it does not need the imperative mood; use plain statements in the past or present tense.
- Issues are closed by **`Closes #issueNumber` in the PR body**, not by commits.

Example:

```
[Server] #3 Feat: Add email login API

Issue a JWT after verifying the password so that clients do not need
to send their credentials with every request. Token expiry is read
from the settings instead of being hard-coded.
```

## Issue rules

Create an issue before starting work, following the [issue template](.github/ISSUE_TEMPLATE/task.md). Issues are linked to PRs, so they close when the PR is merged.

**Title**: `[Group] feature - detail` (example: `[Server] Profile image - implement registration and upload`)

**Body**

```
ISSUE

* Group: `server`
* Type: `feature`
* Detail: Implement profile image registration and upload

TODO

1. [ ] Implement profile image registration and upload

Estimated time
`3h`

Labels

* Estimated time: `E: 3h`
* Group: `server`
* Sprint: `Sprint3`
* Urgency: `High`
```

| Field | Values |
|---|---|
| Group | `server`, `client`, `docs` |
| Type | `feature`, `bug`, `delete`, `docs`, `refactor` |
| Estimated time | One of `0.5h`, `1h`, `1.5h`, `2h`, `2.5h`, `3h` (the label looks like `E: 1h`) |
| Sprint | `Sprint1`, `Sprint2`, `Sprint3` … |
| Urgency | `High`, `Middle`, `Low` |

- Also create the `Labels` listed in the issue as GitHub labels and attach them. Create the labels once in the repository and reuse them.
- One issue maps to one or more tasks (`T-xxx`) in `tasks.md`. Writing `(T-003)` at the end of a TODO item makes tracing easier.

## PR rules

**Title format**

```
[Server] #2, #3, #4, #23 feat: email login, logout, signup feature
[Client] #31 fix: login form validation
[Docs] #40 docs: add product spec
```

- `[group]` is one of `Server`, `Client`, `Docs`, and each `#number` is an issue this PR resolves.
- GitHub appends the PR number to the title automatically.

**Body**

- Fill in the [PR template](.github/pull_request_template.md). The requirement mapping table and the ping-pong log are mandatory.
- To close an issue, write `Closes #2` in the body, one per line. `close`/`closes`/`closed`, `fix`/`fixes`/`fixed`, and `resolve`/`resolves`/`resolved` all work the same way.

**What closes automatically**

- When the PR is merged into `main`, the PR closes, and the issues named by `Closes #issue-number` in the body close with it. (Automatic issue closing works when the PR targets the default branch.)
- The working branch is deleted automatically after the merge if you turn on the [repository admin settings](#repository-admin-settings).

**Merge method**

- Following the `main` ruleset, **only squash merges** are allowed. One PR becomes one commit on `main`, and that commit's title is the PR title. That is why keeping to the PR title format matters.
- Merge commits cannot be used because of the linear history rule. Commits inside the PR branch can be split by purpose, but they are combined into one on `main`.

## Code style

| Target | Rule | Example |
|---|---|---|
| Variable names | Camel-Case | `userName`, `payrollRun` |
| File names (except React hook files) and constructor (class) names | Pascal-Case | `LoginService.java`, `PayrollRun` |
| React hook files | Camel-Case, same as the function name, starting with `use` | `useAuth.ts` |

## Repository admin settings

These are one-time settings a repository admin makes on GitHub. They cannot be done from code, so they are kept as a checklist. The `[x]` items are applied to this repository.

- [x] **Settings → General → Pull Requests → "Automatically delete head branches"**: turn on to delete working branches after merge
- [x] **Settings → Rules → Rulesets**: create the protection ruleset for `main` (see "The `main` ruleset" below)
- [x] **Settings → in the left sidebar "Security" section, Advanced Security → Private vulnerability reporting → Enable**: turn on private vulnerability reporting (see [SECURITY.md](SECURITY.md)). Depending on the GitHub UI version, this menu may sit under a "Security and quality" section.
- [ ] Create the issue and PR labels: `E: 0.5h` to `E: 3h`, `server`, `client`, `docs`, `Sprint1` and so on, `High`, `Middle`, `Low`, and the ping-pong turn labels `turn:claude`, `turn:codex`, `turn:cursor`, `turn:owner` (see the [workflow](docs/workflow.md))
- [ ] Choose a license and add a `LICENSE` file (see [License](#license))

**The `main` ruleset**

| Setting | Value | Why |
|---|---|---|
| Enforcement status | Active | Actually applied |
| Target branches | Include default branch | If left empty, it shows "Applies to 0 targets" and applies to no branch |
| Restrict deletions | On | Prevent deleting `main` |
| Block force pushes | On | Prevent rewriting history |
| Require linear history | On | Block merge commits and keep history on one line |
| Require signed commits | On | Only signed (Verified) commits enter `main`. If an unsigned commit blocks a merge, you can turn off just this rule |
| Require a pull request before merging | On. Required approvals 0, merge method squash only, conversation resolution required | No direct pushes. The Owner is the only human user and a PR author cannot approve their own PR, so approvals are 0 |

Rules not used: requiring Code Quality results is meant for organization-owned repositories (in preview), so it is not used here. Automatic Copilot review is a reviewer that is not among the [roles](AGENTS.md), so it is not used. Once the build and tests are decided, add "Require status checks to pass".

## Folder structure

```
Toy_ERP/
├─ README.md, README.en.md        Project introduction (Korean / English)
├─ CONTRIBUTING.md                Contributing guide
├─ SECURITY.md                    Security policy
├─ AGENTS.md                      Common rules for agents (single source)
├─ CLAUDE.md                      Claude supplement (imports AGENTS.md)
├─ .cursor/rules/verify.mdc       Cursor verification rules
├─ .github/
│  ├─ ISSUE_TEMPLATE/task.md      Issue template
│  └─ pull_request_template.md    PR template
├─ docs/
│  ├─ workflow.md                 Workflow and ping-pong rules
│  └─ adr/                        Architecture decision records (ADR)
├─ specs/
│  ├─ 00-product/spec.md          Product-level spec
│  └─ <number>-<feature>/         Per-feature spec.md, design.md, tasks.md (planned)
└─ (planned) source code, build.gradle, Dockerfile, docker-compose.yml, .env.example
```

## Roadmap

| Stage | What gets built | Learning and explanation points |
|---|---|---|
| 1 | Foundation: `SYS-01`~`05` | Multi-tenancy approach, authentication and authorization, sensitive data protection, audit log |
| 2 | HR management + approvals: `SYS-10`~`12`, `SYS-06` | Point-in-time history modeling, state machines, org trees |
| 3 | Attendance: `SYS-20`~`25` | Time calculation (time zones, boundaries), leave policy rules, closing aggregation |
| 4 | Payroll: `SYS-30`~`33` | Calculation accuracy (decimals, rounding), immutability after confirmation, bulk batch processing |
| 5 | AI integration: `SYS-41`, extend `SYS-40` | Personal data protection, isolating LLM calls, cost and failure handling, evaluation |
| 6 | Extensions: `SYS-13`, `SYS-34`, etc. | Validating module boundaries |

Each stage ends with a working demo, `spec.md` · `design.md` · `tasks.md`, class diagrams, system architecture, ADRs, and passing the explanation gate.

## Contributing

Contributions are welcome. Because the spec comes before the code, please read the [product spec](specs/00-product/spec.md) and [CONTRIBUTING.md](CONTRIBUTING.md) first. To add a feature that is not in the spec, open a spec PR before the code.

## Security

This project aims to handle payroll and personnel data. Please do not report vulnerabilities in public issues; use the method in [SECURITY.md](SECURITY.md). Never commit secrets or real personal data.

## License

**Not decided yet.** Until a license is chosen, nothing grants others the right to reuse the code. To let others use it, choose a license and add a `LICENSE` file before the project is shared more widely.

## Contact

- Technical questions and feature proposals: GitHub [Issues](../../issues)
- Security: [SECURITY.md](SECURITY.md)
