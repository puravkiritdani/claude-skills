# Banking Account Opening System — Architecture Design

> Authored by: System Design Architect
> Date: 2026-04-12
> Scope: Retail Banking — New Account Onboarding (Digital + Branch)

---

## Table of Contents

1. [Overview](#1-overview)
2. [High-Level Architecture](#2-high-level-architecture)
3. [Account Opening Flow](#3-account-opening-flow)
4. [Application State Machine](#4-application-state-machine)
5. [Data Model](#5-data-model)
6. [API Contract](#6-api-contract)
7. [Security Architecture](#7-security-architecture)
8. [Scalability & Resilience](#8-scalability--resilience)
9. [Architecture Decision Records](#9-architecture-decision-records)
10. [Non-Functional Requirements](#10-non-functional-requirements)

---

## 1. Overview

This document describes the end-to-end system design for a **robust, compliant, and scalable account opening platform** for a banking company. It covers digital (web/mobile) and branch-initiated account creation, incorporating KYC, AML screening, fraud risk assessment, core banking provisioning, and regulatory audit logging.

### Product Scope

| Account Type | Supported |
|---|---|
| Personal Checking | Yes |
| Personal Savings | Yes |
| Joint Account | Yes |
| Business / SME | Future phase |

### Key Constraints

- Must comply with **KYC / AML / BSA / FinCEN / GDPR / PCI-DSS**
- Must integrate with existing **Core Banking System** (Temenos / Finxact / FIS)
- Must support **99.99% availability** SLA
- PII must be **encrypted at rest and in transit**
- Audit logs must be **immutable** and retained for **7 years**

---

## 2. High-Level Architecture

```mermaid
flowchart TD
    subgraph CHANNELS["Channels"]
        WEB[Web App\nNext.js]
        MOBILE[Mobile App\niOS / Android]
        BRANCH[Branch Terminal\nInternal UI]
    end

    subgraph GATEWAY["API Layer"]
        APIGW[API Gateway\nRate Limit · Auth · TLS]
        BFF_RETAIL[BFF — Retail]
        BFF_BRANCH[BFF — Branch]
    end

    subgraph CORE["Core Services"]
        ONBOARD[Onboarding\nOrchestrator]
        KYC[KYC Service]
        AML[AML / Sanctions\nScreening]
        ACCT[Account\nProvisioning]
        NOTIF[Notification\nService]
        DOC[Document\nService]
        RISK[Risk & Fraud\nEngine]
    end

    subgraph EXTERNAL["Third-Party Integrations"]
        ID_VERIFY[Identity Verification\nOkta · Jumio · Onfido]
        CREDIT[Credit Bureau\nEquifax · Experian]
        SANCTION[Sanctions DB\nOFAC · PEP · Watchlist]
        CORE_BANK[Core Banking\nTemenos · Finxact · FIS]
        SMS_EMAIL[Comms Provider\nSendGrid · Twilio]
    end

    subgraph DATA["Data Layer"]
        PGDB[(PostgreSQL\nPrimary)]
        PGDB_RO[(PostgreSQL\nRead Replica)]
        REDIS[(Redis\nSession · Cache)]
        S3[(Object Store\nDocuments · Encrypted)]
        AUDIT[(Audit Log DB\nImmutable · WORM)]
    end

    subgraph OBS["Observability"]
        OTEL[OpenTelemetry\nTraces · Metrics]
        SIEM[SIEM\nSecurity Events]
    end

    WEB & MOBILE --> APIGW
    BRANCH --> APIGW
    APIGW --> BFF_RETAIL & BFF_BRANCH
    BFF_RETAIL & BFF_BRANCH --> ONBOARD

    ONBOARD --> KYC & AML & ACCT & RISK
    KYC --> ID_VERIFY & CREDIT & DOC
    AML --> SANCTION
    DOC --> S3
    ACCT --> CORE_BANK
    ONBOARD --> NOTIF
    NOTIF --> SMS_EMAIL

    ONBOARD & KYC & AML & ACCT --> PGDB
    PGDB --> PGDB_RO
    ONBOARD --> REDIS
    ONBOARD & KYC & AML & ACCT --> AUDIT

    CORE --> OTEL & SIEM
```

### Component Responsibilities

| Component | Responsibility |
|---|---|
| **API Gateway** | TLS termination, rate limiting, JWT validation, routing |
| **BFF (Retail)** | Shapes API for web/mobile — aggregates onboarding steps |
| **BFF (Branch)** | Shapes API for branch staff — elevated permissions |
| **Onboarding Orchestrator** | Drives the application state machine; coordinates all downstream services |
| **KYC Service** | Identity document verification, liveness detection, credit bureau lookup |
| **AML Service** | OFAC, PEP, and watchlist screening with match scoring |
| **Risk & Fraud Engine** | Behavioural scoring, device fingerprinting, velocity checks |
| **Account Provisioning** | Creates account in core banking; assigns IBAN / account number |
| **Document Service** | Encrypted upload, storage, and retrieval of identity documents |
| **Notification Service** | Email and SMS delivery for verification, decisions, and welcome comms |

---

## 3. Account Opening Flow

```mermaid
sequenceDiagram
    actor Customer
    participant BFF as BFF / API Gateway
    participant Orch as Onboarding Orchestrator
    participant KYC as KYC Service
    participant AML as AML Service
    participant Risk as Risk Engine
    participant Core as Core Banking
    participant Notif as Notification Service

    Customer->>BFF: Start Application (channel, product type)
    BFF->>Orch: Create Application (draft)
    Orch-->>Customer: Application ID + Resume Token

    Customer->>BFF: Submit Personal Details
    BFF->>Orch: Update Application
    Orch->>KYC: Initiate Identity Verification
    KYC-->>Customer: Doc Capture SDK / Redirect

    Customer->>KYC: Upload ID + Selfie
    KYC->>KYC: Liveness Check + OCR
    KYC-->>Orch: Identity Verified / Failed

    alt Identity Failed
        Orch-->>Customer: Request Retry or Manual Review
    end

    Orch->>AML: Screen against OFAC · PEP · Watchlist
    AML-->>Orch: Clear / Flagged

    alt AML Flagged
        Orch->>Risk: Escalate to Manual Review
        Risk-->>Orch: Approve / Decline
    end

    Orch->>Risk: Fraud Score (device · behaviour · velocity)
    Risk-->>Orch: Score + Decision

    alt Risk Decline
        Orch-->>Customer: Application Declined (reason code)
    end

    Orch->>Core: Provision Account (type · currency · limits)
    Core-->>Orch: Account Number + IBAN / Sort Code

    Orch->>Notif: Send Welcome + Account Details
    Notif-->>Customer: Email + SMS confirmation

    Orch-->>Customer: Application Approved — Account Active
```

### Step-by-Step Output Summary

| Step | Output Produced |
|---|---|
| Application Created | `application_id`, `resume_token`, status = `DRAFT` |
| Personal Details Submitted | Application record updated; KYC job enqueued |
| KYC Completed | `kyc_check` record; identity confidence score |
| AML Screened | `aml_screen` record; match score against watchlists |
| Risk Assessed | Fraud score (0–100); approve / review / decline decision |
| Account Provisioned | `account_number`, `iban`, `sort_code` from core banking |
| Welcome Sent | Email + SMS delivery receipt logged |
| Account Active | Status = `ACTIVE`; customer can log in |

---

## 4. Application State Machine

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Customer starts application

    DRAFT --> DETAILS_SUBMITTED : Personal info complete
    DRAFT --> ABANDONED : No activity TTL 72h

    DETAILS_SUBMITTED --> KYC_IN_PROGRESS : Docs uploaded
    DETAILS_SUBMITTED --> ABANDONED : No docs TTL 48h

    KYC_IN_PROGRESS --> KYC_PASSED : Identity verified
    KYC_IN_PROGRESS --> KYC_FAILED : Liveness / doc check fail
    KYC_FAILED --> KYC_IN_PROGRESS : Customer retries (≤3)
    KYC_FAILED --> MANUAL_REVIEW : Retries exhausted

    KYC_PASSED --> AML_SCREENING : Auto-triggered
    AML_SCREENING --> RISK_ASSESSMENT : AML clear
    AML_SCREENING --> MANUAL_REVIEW : AML flag

    MANUAL_REVIEW --> RISK_ASSESSMENT : Cleared by analyst
    MANUAL_REVIEW --> DECLINED : Analyst rejects

    RISK_ASSESSMENT --> APPROVED : Score below threshold
    RISK_ASSESSMENT --> DECLINED : Score exceeds threshold

    APPROVED --> ACCOUNT_PROVISIONED : Core banking creates account
    ACCOUNT_PROVISIONED --> ACTIVE : Welcome comms sent

    ACTIVE --> SUSPENDED : Compliance trigger
    ACTIVE --> CLOSED : Customer request / regulatory
    SUSPENDED --> ACTIVE : Investigation cleared
    SUSPENDED --> CLOSED : Confirmed breach

    DECLINED --> [*]
    ABANDONED --> [*]
    CLOSED --> [*]
```

### State Descriptions

| State | Description | TTL / Action |
|---|---|---|
| `DRAFT` | Application started, no details yet | Purge after 72h inactivity |
| `DETAILS_SUBMITTED` | Personal info saved; awaiting docs | Purge after 48h inactivity |
| `KYC_IN_PROGRESS` | Doc capture initiated | Webhook-driven transition |
| `KYC_PASSED` | Identity confirmed | Auto-triggers AML screening |
| `KYC_FAILED` | Liveness or doc check failed | Up to 3 retries allowed |
| `AML_SCREENING` | Watchlist screening running | Async; typically < 2s |
| `MANUAL_REVIEW` | Analyst queue; AML flag or KYC retries exhausted | SLA: 24h business hours |
| `RISK_ASSESSMENT` | ML fraud score computed | < 500ms real-time |
| `APPROVED` | All checks passed | Triggers core banking provisioning |
| `ACCOUNT_PROVISIONED` | Account number assigned | Triggers welcome notification |
| `ACTIVE` | Account operational | — |
| `SUSPENDED` | Frozen pending investigation | — |
| `DECLINED` | Application rejected | Reason code stored; 6-month cooling period |
| `ABANDONED` | Customer did not complete | PII purged after 30 days |
| `CLOSED` | Account permanently closed | PII purged per GDPR; audit log retained 7yr |

---

## 5. Data Model

```mermaid
erDiagram
    APPLICANT {
        uuid        id PK
        string      first_name
        string      last_name
        date        date_of_birth
        string      nationality
        string      tax_id
        string      email
        string      phone
        timestamp   created_at
    }

    APPLICATION {
        uuid        id PK
        uuid        applicant_id FK
        enum        status
        enum        product_type
        enum        channel
        int         risk_score
        timestamp   submitted_at
        timestamp   decided_at
        string      decline_reason_code
    }

    KYC_CHECK {
        uuid        id PK
        uuid        application_id FK
        string      provider
        string      provider_reference
        enum        result
        jsonb       raw_response
        timestamp   checked_at
    }

    AML_SCREEN {
        uuid        id PK
        uuid        application_id FK
        string      list_name
        bool        is_match
        float       match_score
        jsonb       matched_record
        timestamp   screened_at
    }

    DOCUMENT {
        uuid        id PK
        uuid        application_id FK
        enum        doc_type
        string      s3_key
        bool        is_encrypted
        enum        verification_status
        timestamp   uploaded_at
    }

    ACCOUNT {
        uuid        id PK
        uuid        application_id FK
        string      account_number
        string      iban
        string      sort_code
        enum        status
        enum        account_type
        string      currency
        timestamp   opened_at
    }

    AUDIT_EVENT {
        uuid        id PK
        uuid        entity_id
        string      entity_type
        string      actor_id
        string      action
        jsonb       before_state
        jsonb       after_state
        string      ip_address
        timestamp   occurred_at
    }

    APPLICANT ||--o{ APPLICATION : "submits"
    APPLICATION ||--o{ KYC_CHECK : "undergoes"
    APPLICATION ||--o{ AML_SCREEN : "screened by"
    APPLICATION ||--o{ DOCUMENT : "has"
    APPLICATION ||--|| ACCOUNT : "results in"
```

### Key Schema Notes

- All `id` fields use **UUID v7** (time-ordered) for index efficiency.
- `APPLICANT.tax_id` and `email` are **tokenised** — raw values stored in KMS-backed vault, only token in DB.
- `DOCUMENT.s3_key` references **customer-isolated S3 prefixes** with separate KMS key per applicant.
- `AUDIT_EVENT` is written to a **separate WORM-enabled database** — application DB cannot mutate it.
- Row Level Security (RLS) enforced on all tables — services only see rows scoped to their role.

---

## 6. API Contract

### Endpoints — `/api/v1/onboarding`

| Method | Path | Description | Auth |
|---|---|---|---|
| `POST` | `/applications` | Start a new application | Public + device fingerprint |
| `PUT` | `/applications/:id/details` | Submit personal information | Resume token |
| `POST` | `/applications/:id/documents` | Upload identity document | Resume token |
| `GET` | `/applications/:id/status` | Poll current status + reason code | Resume token |
| `POST` | `/applications/:id/submit` | Final submission trigger | Resume token |
| `GET` | `/applications/:id/account` | Retrieve account details post-approval | JWT (customer) |

### Async Webhooks (Bank → Customer System)

| Event | Trigger |
|---|---|
| `kyc.completed` | KYC provider returns result |
| `aml.cleared` | AML screening passes |
| `application.approved` | All checks pass, provisioning starts |
| `application.declined` | Any check results in decline |
| `account.activated` | Core banking confirms account live |

### Sample Response — `GET /applications/:id/status`

```json
{
  "application_id": "01906b3e-f1a2-7c4d-b890-1234abcd5678",
  "status": "KYC_IN_PROGRESS",
  "next_action": "AWAIT_KYC_RESULT",
  "risk_score": null,
  "account": null,
  "updated_at": "2026-04-12T10:23:45Z"
}
```

---

## 7. Security Architecture

```mermaid
flowchart TD
    subgraph PERIMETER["Perimeter"]
        WAF[WAF\nOWASP Rules]
        DDOS[DDoS Protection\nCloudflare / AWS Shield]
        TLS[TLS 1.3 Termination\nPFS Ciphers Only]
    end

    subgraph IDENTITY["Identity & Access"]
        AUTHN[Customer AuthN\nOIDC · MFA · Passkey]
        AUTHZ[RBAC / ABAC\nOPA Policy Engine]
        SECRETS[Secrets Manager\nAWS KMS / Vault]
    end

    subgraph DATA_SEC["Data Security"]
        ENCRYPT_REST[Encryption at Rest\nAES-256]
        ENCRYPT_TRANSIT[Encryption in Transit\nTLS everywhere]
        PII_MASK[PII Masking\nin logs & responses]
        TOKENISE[Sensitive Field\nTokenisation]
    end

    subgraph COMPLIANCE["Compliance Controls"]
        GDPR[GDPR\nData minimisation · Right to erasure]
        PCI[PCI-DSS\nCard data isolation]
        KYC_REG[KYC Regulation\nBank Secrecy Act · FinCEN]
        WORM[WORM Audit Logs\nImmutable · 7yr retention]
    end

    WAF --> DDOS --> TLS
    TLS --> AUTHN --> AUTHZ
    AUTHZ --> ENCRYPT_REST & ENCRYPT_TRANSIT
    ENCRYPT_REST --> PII_MASK & TOKENISE
    AUTHZ --> GDPR & PCI & KYC_REG & WORM
```

### Security Controls Summary

| Layer | Control |
|---|---|
| **Network** | WAF (OWASP Top 10), DDoS protection, TLS 1.3 with PFS |
| **Authentication** | OIDC, MFA (TOTP / SMS / Passkey), short-lived JWT (15 min) + refresh tokens (24h) |
| **Authorisation** | RBAC for internal staff; ABAC via OPA for fine-grained resource access |
| **Data at Rest** | AES-256; KMS-managed keys rotated annually; separate key per customer for documents |
| **Data in Transit** | mTLS between internal services; TLS 1.3 on public endpoints |
| **PII** | Tokenised in DB; masked in application logs and error responses |
| **Audit** | Immutable WORM log — every state change, actor, IP, before/after snapshot |
| **Secrets** | AWS Secrets Manager / HashiCorp Vault; no secrets in code or environment variables |
| **Compliance** | GDPR data minimisation; right-to-erasure flow; PCI-DSS card isolation; BSA/FinCEN KYC |

---

## 8. Scalability & Resilience

```mermaid
flowchart TD
    subgraph SCALE["Horizontal Scaling"]
        LB[Load Balancer\nALB / Nginx]
        SVC1[Onboarding Service\nPod 1]
        SVC2[Onboarding Service\nPod 2]
        SVC3[Onboarding Service\nPod N]
        LB --> SVC1 & SVC2 & SVC3
    end

    subgraph ASYNC["Async Processing"]
        MQ[Message Queue\nKafka / SQS]
        KYC_W[KYC Worker]
        AML_W[AML Worker]
        NOTIF_W[Notification Worker]
        MQ --> KYC_W & AML_W & NOTIF_W
    end

    subgraph RESILIENCE["Resilience Patterns"]
        CB[Circuit Breaker\nResilience4j / Hystrix]
        RETRY[Retry with\nExponential Backoff]
        DLQ[Dead Letter Queue\nFailed Events]
        SAGA[Saga Pattern\nDistributed Transactions]
    end

    subgraph DR["Disaster Recovery"]
        PRIMARY[Primary Region\nActive]
        STANDBY[Secondary Region\nWarm Standby]
        PRIMARY -.replication.-> STANDBY
    end

    SVC1 & SVC2 & SVC3 --> MQ
    KYC_W & AML_W --> CB --> RETRY --> DLQ
    SVC1 & SVC2 & SVC3 --> SAGA
```

### Resilience Patterns

| Pattern | Applied To | Purpose |
|---|---|---|
| **Saga (Orchestrated)** | Account provisioning flow | Coordinate multi-service transaction without distributed 2PC |
| **Circuit Breaker** | KYC / AML / Core Banking calls | Prevent cascade failure when third-party is degraded |
| **Retry + Exponential Backoff** | All external service calls | Handle transient failures gracefully |
| **Dead Letter Queue** | Kafka consumers | Capture unprocessable messages for investigation |
| **Idempotency Keys** | Account provisioning | Prevent duplicate accounts on retry |
| **Warm Standby DR** | Full stack | RPO 1 min, RTO 5 min via DB replication + pre-warmed region |

---

## 9. Architecture Decision Records

| # | Decision | Chosen | Rationale |
|---|---|---|---|
| ADR-01 | **Orchestration pattern** | Saga (orchestrated for sync, choreography for async) | Distributed transactions across KYC/AML/Core Banking without 2PC |
| ADR-02 | **KYC provider** | Pluggable adapter (Jumio / Onfido) | Avoid vendor lock-in; switch provider by config change |
| ADR-03 | **Document storage** | S3 + client-side AES-256 + KMS key per customer | GDPR data isolation; encryption at rest per applicant |
| ADR-04 | **Audit log** | Separate WORM store (S3 Object Lock / append-only DB) | Immutable evidence trail; 7-year retention; cannot be altered by app DB |
| ADR-05 | **Session management** | Redis + signed JWT (15 min access / 24h refresh) | Fast revocation on fraud signal; no DB hit per request |
| ADR-06 | **Core banking integration** | Async via Kafka + idempotent retry | Core banking SLAs are loose; decouple provisioning from application flow |
| ADR-07 | **Risk scoring** | Real-time ML model + rules engine | Combines velocity checks, device fingerprint, and behavioural signals |
| ADR-08 | **Database topology** | Shared PostgreSQL with RLS per service schema | Team size justifies monolith DB; RLS enforces service boundary |
| ADR-09 | **PII handling** | Tokenisation in DB; raw values in KMS-backed vault | Limits blast radius of DB breach; satisfies GDPR minimisation |
| ADR-10 | **Monolith vs microservices** | Modular monolith initially; extract services at scale | Faster iteration; lower ops overhead for MVP; clear seams for future extraction |

---

## 10. Non-Functional Requirements

| Concern | Target |
|---|---|
| **Availability** | 99.99% uptime SLA |
| **Latency** | Application submit p99 < 500ms; KYC async |
| **Throughput** | 10,000 concurrent applications |
| **RPO** | 1 minute |
| **RTO** | 5 minutes |
| **KYC turnaround** | < 60 seconds automated; < 24h manual review |
| **AML screening** | < 2 seconds real-time |
| **Fraud scoring** | < 500ms inline |
| **Data retention — audit** | 7 years (BSA requirement) |
| **Data retention — PII** | Deleted on account close + GDPR erasure request |
| **Compliance** | KYC · AML · GDPR · PCI-DSS · BSA · FinCEN |
| **Observability** | 100% distributed tracing; p99 latency dashboards; SIEM alerts on anomalous events |

---

## Architecture Review Checklist

- [x] Meets all functional requirements (KYC, AML, provisioning, notifications)
- [x] Scalable to 10,000 concurrent applications
- [x] Cost-effective — monolith DB with logical isolation; extract only when needed
- [x] Security best practices followed (TLS, MFA, tokenisation, WORM audit)
- [x] Developer experience — BFF pattern per channel; clear service boundaries
- [x] Deployment strategy defined — Kubernetes + Helm; blue-green deployments
- [x] Monitoring / observability planned — OpenTelemetry + SIEM
- [x] Backup / disaster recovery — warm standby; RPO 1 min / RTO 5 min
- [x] Compliance requirements mapped — GDPR, PCI-DSS, BSA, FinCEN, OFAC
