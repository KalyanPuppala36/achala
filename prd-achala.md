## Plan: Achala — End-to-End Testing Platform PRD

Achala is a modern, multi-tenant SaaS testing platform built on a **React + Spring Boot + PostgreSQL** foundation, differentiating from Jira/Xray and TestRail through AI-first test generation, built-in cloud execution, and a delightful glassmorphism UI. The greenfield codebase will be developed in 6 phases across 26 weeks.

---

## 1. 🏛️ Product Vision & Hierarchy

### Organizational Hierarchy

```
Tenant (Company)
 └── Projects (Pods)
      └── Sub-projects (Subpods)
           └── Features
                └── Test Cases
                     ├── Manual Test Plans  ─┐
                     └── Automation Test Plans─┤── Test Executions
                                               └── Review/Approval Flows
```

### Core Entities & Rules

| Entity                     | Description                                                                                           |
| -------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Test Case**              | Atomic unit — title, preconditions, steps, expected result, priority, tags, linked JIRA issue         |
| **Test Plan (Manual)**     | Curated set of test cases for a sprint/milestone; requires PM or Lead approval before execution       |
| **Test Plan (Automation)** | Same, but maps to CI/CD jobs; bi-directional Jenkins sync                                             |
| **Test Execution**         | A runtime instance of a plan — records actual vs. expected, screenshots, timing                       |
| **Review/Approval**        | Workflow entity: `DRAFT → REVIEW_PENDING → APPROVED / REJECTED`; applies to plans and access requests |

---

## 2. 🔐 Complex RBAC Design

### Role Matrix

| Permission                | Non-QA (Dev/PM)             | QA                            | Lead                  | Manager | Admin |
| ------------------------- | --------------------------- | ----------------------------- | --------------------- | ------- | ----- |
| View test cases / results | ✅ (after request approval) | ✅                            | ✅                    | ✅      | ✅    |
| Create / edit test cases  | ❌                          | ✅ (after PM-approved access) | ✅                    | ✅      | ✅    |
| Create / edit test plans  | ❌                          | ✅                            | ✅                    | ✅      | ✅    |
| Approve access requests   | ❌                          | ❌                            | ✅ (own project only) | ✅      | ✅    |
| View project-wide stats   | ❌                          | ❌                            | ✅                    | ✅      | ✅    |
| Company-wide config       | ❌                          | ❌                            | ❌                    | ❌      | ✅    |
| Trigger test executions   | ❌                          | ✅                            | ✅                    | ✅      | ✅    |
| Manage team / billing     | ❌                          | ❌                            | ❌                    | ✅      | ✅    |

### Access Request Workflow

```
Dev/PM requests project access
     │
     ▼ (notification → Slack)
Lead reviews (approve / reject per project)
     │
     ▼
Access granted: READ_ONLY role activated for that project
     │
     ▼ (QA special case)
QA writes a request + PM countersigns
     │
     ▼
Lead approves → QA gets WRITE scope on that project
```

### RBAC Implementation (Spring Boot)

```
JWT Payload: { userId, tenantId, globalRole, projectRoles: [{projectId, role}] }

Spring Security custom filter extracts tenant context per request.
@PreAuthorize("@rbacService.canWrite(#projectId, authentication)")
PostgreSQL RLS enforces tenant_id isolation at DB level — no cross-tenant data leaks even on ORM bugs.
```

---

## 3. 💎 Premium (Pro) Feature Specs

### 3.1 QE-GPT (AI Assistant)

- **Test Generation**: User pastes a User Story / PRD snippet → GPT-4o generates structured test cases (title, steps, expected results, BDD Gherkin) via LangChain pipeline
- **Duplicate Detection**: pgvector embeddings on all existing test cases — RAG lookup flags semantic duplicates before save
- **Stats Narration**: Ask "Why did pass rate drop this sprint?" → LLM queries InfluxDB metrics + PostgreSQL and returns a plain-English root cause summary
- **QA Chat**: Persistent AI chat sidebar for QA queries, accessing project-level context

### 3.2 CI/CD Orchestration (Jenkins Integration)

- **Fetch Allure Reports**: Poll Jenkins API → parse `allure-report/data/summary.json` → map to Achala test cases by ID
- **Trigger Builds**: UI form for dynamic parameters (branch, environment, test tags) → `POST /job/{jobName}/buildWithParameters` → WebSocket streams build log live
- **Bi-directional sync**: Test result status updates in Jenkins are pushed back to Achala executions via Jenkins webhook

### 3.3 Ecosystem Integrations

| Integration        | Capabilities                                                                                                                                  |
| ------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- |
| **JIRA Deep Link** | Link test cases to JIRA tickets; auto-create bugs from failed executions with screenshots pre-attached; JIRA webhook updates test case status |
| **Slack**          | Notify reviewers when approval is pending; daily digest to QA channel (pass/fail stats); alert channel on execution failure spike             |

### 3.4 Achala Grid (Built-in Selenium Grid)

- **Selenium Grid 4** deployed on EKS — nodes as autoscaling Kubernetes pods (HPA on queue depth)
- **Real device OS support**: Chrome/Firefox/Edge (Linux), Safari (Mac node), Android emulators, iOS simulators
- **Live streaming**: WebSocket feed from `ffmpeg` sidecar on each node → React player in the UI
- **Artifacts per execution**: screen recording (S3), network HAR file, console logs, screenshots on failure

### 3.5 Operational Excellence (OE) Dashboard

| Metric                               | Source                                  | Visualization         |
| ------------------------------------ | --------------------------------------- | --------------------- |
| Code changes vs. test coverage delta | Jenkins + Achala Git webhook            | Area chart (trend)    |
| Automation ROI                       | (Manual effort saved hrs) × hourly rate | KPI card + projection |
| Bug detection rate: manual vs. auto  | Test execution results                  | Stacked bar           |
| Developer quality score              | Bugs linked to dev commits / total bugs | Leaderboard (private) |
| Test flakiness index                 | Historical pass/fail variance per test  | Heatmap               |

---

## 4. 🛠️ Tech Stack

```
┌──────────────────────────────────────────────────────────┐
│                    ACHALA TECH STACK                     │
├─────────────────┬────────────────────────────────────────┤
│ Frontend        │ React 19 + Vite 6 + TypeScript 5       │
│                 │ shadcn/ui + Tailwind CSS v4 (glassmorphism) │
│                 │ TanStack Query v5 + Zustand 5 + Framer Motion │
│                 │ Recharts + Socket.io-client             │
├─────────────────┼────────────────────────────────────────┤
│ Core API        │ Spring Boot 4.x (Java 21 Virtual Threads) │
│                 │ Spring Security 6 + JWT + OIDC (Keycloak) │
│                 │ Spring Data JPA + jOOQ + Flyway         │
│                 │ GraphQL (Netflix DGS) + REST            │
├─────────────────┼────────────────────────────────────────┤
│ AI Service      │ Python + FastAPI + LangChain + LangGraph │
│                 │ GPT-4o + Claude Sonnet (multi-model routing) │
│                 │ pgvector RAG + LangSmith observability  │
├─────────────────┼────────────────────────────────────────┤
│ Execution Engine│ Selenium Grid 4 on EKS + HPA autoscaling │
│                 │ ffmpeg sidecar for video recording      │
│                 │ OpenTelemetry + Grafana Tempo tracing   │
├─────────────────┼────────────────────────────────────────┤
│ Database        │ PostgreSQL 17 (RDS Multi-AZ)           │
│                 │ + pgvector + TimescaleDB extensions     │
│                 │ PgBouncer + Redis 7 (ElastiCache)       │
│                 │ Hybrid multi-tenancy (RLS + schema-per-enterprise) │
├─────────────────┼────────────────────────────────────────┤
│ Messaging       │ Apache Kafka (MSK) — test lifecycle events │
├─────────────────┼────────────────────────────────────────┤
│ Infrastructure  │ AWS EKS + ECR + S3 + ALB + CloudFront  │
│                 │ Terraform + Helm + ArgoCD + Karpenter   │
│                 │ GitHub Actions CI/CD                    │
├─────────────────┼────────────────────────────────────────┤
│ Observability   │ Prometheus + Grafana + Loki + Tempo     │
└─────────────────┴────────────────────────────────────────┘
```

**Why this stack over alternatives:**

- **Spring Boot > Node.js** for core API: Java 21 Virtual Threads match Node concurrency without callback hell; Spring Security is the gold standard for multi-tenant RBAC; better for complex transactional workloads
- **PostgreSQL > MySQL**: Native RLS (critical for multi-tenancy), pgvector (eliminates a separate vector DB), JSONB (flexible custom fields), TimescaleDB (time-series metrics in same DB)
- **shadcn/ui**: Copy-paste ownership model — no dependency to break; Radix primitives ensure accessibility out of the box
- **Selenium Grid on EKS**: Spot instances reduce execution cost by 60–80%; HPA on queue depth means zero idle nodes

---

## 5. 🗄️ Database Schema

### Multi-Tenancy Approach

```
Free / Pro Tier → Shared schema with tenant_id + PostgreSQL RLS
Enterprise Tier → Dedicated schema per tenant (e.g., schema: "acme_corp")
Catalog DB      → Maps tenant_id → connection_string / schema_name
```

### Core Schema Snippet

```sql
-- ================================================================
-- TENANT REGISTRY (catalog database)
-- ================================================================
CREATE TABLE tenants (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    slug          VARCHAR(63) UNIQUE NOT NULL,   -- subdomain: acme.achala.io
    name          VARCHAR(255) NOT NULL,
    tier          VARCHAR(20) NOT NULL CHECK (tier IN ('FREE','PRO','ENTERPRISE')),
    schema_name   VARCHAR(63),                   -- NULL = shared schema; set for Enterprise
    created_at    TIMESTAMPTZ DEFAULT now()
);

-- ================================================================
-- RBAC (within tenant schema or shared with tenant_id)
-- ================================================================
CREATE TABLE users (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    email       VARCHAR(255) NOT NULL,
    full_name   VARCHAR(255),
    created_at  TIMESTAMPTZ DEFAULT now(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE roles (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    name        VARCHAR(50) NOT NULL,    -- ADMIN, MANAGER, LEAD, QA, NON_QA
    is_system   BOOLEAN DEFAULT false    -- true = built-in, cannot be deleted
);

CREATE TABLE permissions (
    id       UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    resource VARCHAR(50) NOT NULL,  -- TEST_CASE, TEST_PLAN, TEST_RUN, PROJECT
    action   VARCHAR(20) NOT NULL,  -- CREATE, READ, UPDATE, DELETE, EXECUTE, APPROVE
    UNIQUE(resource, action)
);

CREATE TABLE role_permissions (
    role_id        UUID REFERENCES roles(id) ON DELETE CASCADE,
    permission_id  UUID REFERENCES permissions(id) ON DELETE CASCADE,
    PRIMARY KEY(role_id, permission_id)
);

CREATE TABLE user_project_roles (
    user_id    UUID REFERENCES users(id),
    project_id UUID REFERENCES projects(id),
    role_id    UUID REFERENCES roles(id),
    granted_at TIMESTAMPTZ DEFAULT now(),
    granted_by UUID REFERENCES users(id),
    PRIMARY KEY(user_id, project_id)
);

-- ================================================================
-- PROJECT HIERARCHY: Pods → Subpods → Features → Test Cases
-- ================================================================
CREATE TABLE projects (           -- "Pods"
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id   UUID NOT NULL REFERENCES tenants(id),
    name        VARCHAR(255) NOT NULL,
    description TEXT,
    key         VARCHAR(10) UNIQUE NOT NULL,  -- e.g., "SHOP" for SHOP-TC-001
    created_by  UUID REFERENCES users(id),
    created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE sub_projects (       -- "Subpods"
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    project_id  UUID NOT NULL REFERENCES projects(id) ON DELETE CASCADE,
    name        VARCHAR(255) NOT NULL,
    created_at  TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE features (
    id             UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    sub_project_id UUID NOT NULL REFERENCES sub_projects(id) ON DELETE CASCADE,
    name           VARCHAR(255) NOT NULL,
    jira_epic_key  VARCHAR(50),
    created_at     TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE test_cases (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id),
    feature_id      UUID NOT NULL REFERENCES features(id) ON DELETE CASCADE,
    identifier      VARCHAR(30) UNIQUE NOT NULL,  -- e.g., SHOP-TC-042
    title           VARCHAR(500) NOT NULL,
    description     TEXT,
    preconditions   TEXT,
    steps           JSONB NOT NULL,  -- [{ step_no, action, expected_result }]
    priority        VARCHAR(10) CHECK (priority IN ('CRITICAL','HIGH','MEDIUM','LOW')),
    type            VARCHAR(10) CHECK (type IN ('MANUAL','AUTOMATION','HYBRID')),
    status          VARCHAR(20) DEFAULT 'ACTIVE',
    jira_ticket_key VARCHAR(50),
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now(),
    -- AI metadata
    ai_generated    BOOLEAN DEFAULT false,
    embedding       vector(1536)   -- pgvector for semantic duplicate detection
);

-- RLS Policy for shared-schema tenants
ALTER TABLE test_cases ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON test_cases
    USING (tenant_id = current_setting('app.tenant_id')::UUID);

-- ================================================================
-- TEST PLANS & EXECUTIONS
-- ================================================================
CREATE TABLE test_plans (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id    UUID NOT NULL REFERENCES tenants(id),
    project_id   UUID NOT NULL REFERENCES projects(id),
    name         VARCHAR(255) NOT NULL,
    type         VARCHAR(15) CHECK (type IN ('MANUAL','AUTOMATION')),
    status       VARCHAR(20) DEFAULT 'DRAFT',
    -- status flow: DRAFT → REVIEW_PENDING → APPROVED → ACTIVE → CLOSED
    created_by   UUID REFERENCES users(id),
    approved_by  UUID REFERENCES users(id),
    approved_at  TIMESTAMPTZ,
    jenkins_job  VARCHAR(255),   -- for AUTOMATION plans
    created_at   TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE test_plan_cases (
    plan_id      UUID REFERENCES test_plans(id) ON DELETE CASCADE,
    test_case_id UUID REFERENCES test_cases(id),
    order_index  INT DEFAULT 0,
    PRIMARY KEY(plan_id, test_case_id)
);

CREATE TABLE test_executions (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id    UUID NOT NULL REFERENCES tenants(id),
    plan_id      UUID NOT NULL REFERENCES test_plans(id),
    name         VARCHAR(255),
    environment  VARCHAR(50),
    status       VARCHAR(20) DEFAULT 'IN_PROGRESS',
    started_by   UUID REFERENCES users(id),
    started_at   TIMESTAMPTZ DEFAULT now(),
    completed_at TIMESTAMPTZ,
    total_cases  INT DEFAULT 0,
    passed       INT DEFAULT 0,
    failed       INT DEFAULT 0,
    skipped      INT DEFAULT 0
);

CREATE TABLE test_execution_results (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    execution_id    UUID NOT NULL REFERENCES test_executions(id),
    test_case_id    UUID NOT NULL REFERENCES test_cases(id),
    status          VARCHAR(10) CHECK (status IN ('PASS','FAIL','SKIP','BLOCKED')),
    actual_result   TEXT,
    notes           TEXT,
    screenshot_url  VARCHAR(500),  -- S3 pre-signed URL
    video_url       VARCHAR(500),
    duration_ms     INT,
    executed_by     UUID REFERENCES users(id),
    executed_at     TIMESTAMPTZ DEFAULT now()
);

-- ================================================================
-- REVIEW / APPROVAL SYSTEM
-- ================================================================
CREATE TABLE approval_requests (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id     UUID NOT NULL REFERENCES tenants(id),
    entity_type   VARCHAR(20) CHECK (entity_type IN ('TEST_PLAN','ACCESS_REQUEST')),
    entity_id     UUID NOT NULL,
    requested_by  UUID REFERENCES users(id),
    reviewed_by   UUID REFERENCES users(id),
    status        VARCHAR(20) DEFAULT 'PENDING',
    comment       TEXT,
    requested_at  TIMESTAMPTZ DEFAULT now(),
    reviewed_at   TIMESTAMPTZ
);
```

---

## 6. 🗓️ 6-Month MVP Roadmap

```
Month 1   Month 2   Month 3   Month 4   Month 5   Month 6
  │─────────│─────────│─────────│─────────│─────────│
  Phase 0   Phase 1       Phase 2     Phase 3     Phase 4
 (Infra)  (Core TM)  (Execution)   (AI/Pro)  (Enterprise)
```

### Phase 0 — Foundation (Weeks 1–3)

**Goal:** Zero-friction team onboarding, infra ready, CI/CD green

| Task                   | Details                                                                         |
| ---------------------- | ------------------------------------------------------------------------------- |
| Monorepo setup         | Turborepo: `apps/web` (React), `apps/api` (Spring Boot), `services/ai` (Python) |
| Spring Boot skeleton   | JWT auth, tenant context filter, Flyway baseline migration, health endpoints    |
| PostgreSQL + RLS setup | Shared schema with `tenant_id`, RLS policies, PgBouncer pool                    |
| React scaffold         | Vite + shadcn/ui + Tailwind v4, glassmorphism design tokens, routing structure  |
| Keycloak OIDC          | Local dev: Docker Compose; Prod: EKS pod; SSO + social login ready              |
| CI/CD pipeline         | GitHub Actions → Docker → ECR → ArgoCD to EKS (dev namespace)                   |
| Terraform infra        | EKS cluster, RDS PostgreSQL, ElastiCache Redis, S3 bucket, ALB                  |

### Phase 1 — Core Test Management (Weeks 4–10)

**Goal:** Fully functional test management MVP — shippable to early testers

| Module                | Features                                                                                         |
| --------------------- | ------------------------------------------------------------------------------------------------ |
| **Auth & RBAC**       | Login/SSO, role assignment per project, access request workflow, Lead approval UI                |
| **Project Hierarchy** | Pod → Subpod → Feature → Test Case CRUD; project key generation (e.g. `SHOP-TC-001`)             |
| **Test Cases**        | Rich-text steps editor (Tiptap), priority, type, tags, JIRA key linkage, custom fields (JSONB)   |
| **Test Plans**        | Manual plan creation, add/reorder test cases, `DRAFT → APPROVED` workflow, reviewer notification |
| **Dashboard**         | Project overview cards, pass/fail donut, recent executions, team activity feed                   |
| **Manual Execution**  | Inline step-by-step execution UI, PASS/FAIL/SKIP per step, screenshot upload, notes              |
| **Reporting**         | Export to PDF/CSV, milestone reports, filterable execution history                               |

**UI/UX target:** Deep indigo-to-purple gradient background, glass card components (`backdrop-blur-xl bg-white/10`), electric cyan for pass states, red/rose for fail, Inter font.

### Phase 2 — Automation & Execution Engine (Weeks 11–16)

**Goal:** Achala Grid live; Jenkins CI/CD integration shipped as Pro feature

| Module                      | Features                                                                                             |
| --------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Achala Grid**             | Selenium Grid 4 on EKS, Chrome/Firefox/Edge nodes, HPA autoscaling, Spot instances                   |
| **Live Execution UI**       | WebSocket streaming of test steps as they run, progress bar, real-time pass/fail feed                |
| **Artifacts**               | ffmpeg video recording per execution, screenshot on failure, logs → S3, pre-signed URLs              |
| **Jenkins Integration**     | Add Jenkins server (URL + API token), browse jobs, trigger with dynamic params, Allure report import |
| **Automation Test Plans**   | Link plan to Jenkins job, auto-map Allure results to Achala test case IDs                            |
| **Multi-tenancy hardening** | Per-tenant Grid namespace in EKS, resource quotas, execution time limits                             |

### Phase 3 — AI & Premium Features (Weeks 17–22)

**Goal:** QE-GPT and OE Dashboard shipped — primary Pro tier differentiators

| Module                  | Features                                                                                              |
| ----------------------- | ----------------------------------------------------------------------------------------------------- |
| **QE-GPT Generation**   | FastAPI + LangChain service; User Story → test cases; BDD Gherkin export; streaming SSE to UI         |
| **Duplicate Detection** | pgvector embeddings on save; show similarity % to existing cases; merge suggestion                    |
| **AI Stats Narration**  | Ask "why did coverage drop?" → LLM queries metrics + plain-English answer in sidebar                  |
| **QA Chat**             | Persistent chat widget with project context injection (RAG over test case corpus)                     |
| **JIRA Integration**    | OAuth 2.0 JIRA connection; deep-link test cases to issues; auto-create bugs from failed executions    |
| **Slack Integration**   | OAuth Slack app; approval reminders; daily digest; execution failure alerts                           |
| **OE Dashboard**        | Code change vs. coverage chart, automation ROI card, manual vs. auto bug detection, flakiness heatmap |

### Phase 4 — Enterprise & GA (Weeks 23–26)

**Goal:** Production-ready for enterprise sales; self-serve onboarding live

| Module                       | Features                                                                               |
| ---------------------------- | -------------------------------------------------------------------------------------- |
| **Enterprise multi-tenancy** | Schema-per-tenant provisioning for Enterprise tier; Flyway per-schema migrations       |
| **Billing (Stripe)**         | Subscription tiers (Free / Pro / Enterprise), usage metering, seat-based pricing       |
| **Onboarding wizard**        | 5-step setup: company → invite team → connect JIRA → connect Jenkins → first test case |
| **Public API + Webhooks**    | REST API with API key auth; webhooks for `execution.completed`, `plan.approved` etc.   |
| **SSO / SAML**               | Enterprise SAML 2.0 via Keycloak (Okta, Azure AD, Google Workspace)                    |
| **Audit logs**               | Immutable tamper-evident log of all RBAC changes, approvals, and data mutations        |
| **Docs + Marketing site**    | `/docs` (Docusaurus), marketing landing page, pricing page                             |

---

## 7. 🚀 Unique Selling Proposition (USP)

> **"The only testing platform where AI writes your tests, your cloud runs them, and your data tells you why quality failed — all without leaving one tab."**

### The 3 "Stickiness" Pillars vs. Jira/TestRail

| Jira/TestRail Pain Point                                                                      | Achala Solution                                                                             | Why It's Sticky                                                                 |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| **Jira lock-in** — Xray costs Jira + Xray licenses; migrating means rebuilding                | Achala is standalone + offers _optional_ Jira sync — teams can start without Jira           | No vendor dependency; reduces licensing cost by 40–60% for mid-market           |
| **Execution is external** — TestRail has no grid; you need BrowserStack/Sauce Labs separately | Achala Grid is built-in — one platform, one bill                                            | Consolidation play; reduces toolchain from 4 tools to 1                         |
| **Zero AI insight** — test management tools show _what_ failed, never _why_                   | QE-GPT explains root causes, suggests coverage gaps, writes new tests in seconds            | Time-to-insight drops from days to minutes; QA teams become 2x more productive  |
| **Approvals are email/Slack gymnastics**                                                      | First-class approval workflows with audit trail baked into every plan                       | Compliance teams love it; reduces QA cycle time by eliminating approval chasing |
| **No developer accountability**                                                               | OE Dashboard ties code commits to quality degradation, surfacing developer-specific metrics | Engineering Managers become buyers — expands ICP beyond QA into EM/VP Eng       |

### The "Network Effect" Moat

Once QE-GPT learns the **vocabulary and patterns of a tenant's test suite** via fine-tuning on their historical data, the AI becomes progressively more accurate for _their specific domain_. Migrating away means losing that institutional AI memory — creating durable lock-in that is product-driven, not contractual.

---

## Further Considerations

1. **Monorepo vs. polyrepo?** Turborepo monorepo is recommended for a small initial team — shared types between frontend and API, single CI pipeline; split into polyrepo only when teams scale past ~15 engineers.

2. **Spring Boot vs. full Node.js stack?** The above recommends Spring Boot for the core API given the complex RBAC and transactional requirements. However, if your team is more comfortable in TypeScript, a **NestJS + Prisma** backend is a viable alternative — the schema and architecture remain the same.

3. **Selenium Grid vs. Playwright Service for Achala Grid?** Selenium Grid 4 supports the widest automation framework compatibility (Selenium, WebdriverIO, Appium). If targeting Playwright-native teams, consider offering a parallel **Playwright Connect** endpoint on the same execution nodes.
