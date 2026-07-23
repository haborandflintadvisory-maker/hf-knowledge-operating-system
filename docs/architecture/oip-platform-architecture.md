# Harbor & Flint Operational Intelligence Platform Architecture

## 1. Architecture Decision Summary

Harbor & Flint's Operational Intelligence Platform (OIP) should be built as a modular, enterprise SaaS application using a monorepo and a modular monolith first. This approach gives the team strong domain boundaries, fast product iteration, simpler operations, and a clean path to extract services later only when scale or ownership boundaries justify it.

The platform should prioritize:

- Secure multi-tenant client and consultant workflows.
- Type-safe domain modeling across the full stack.
- Auditable assessment, scoring, document-generation, and implementation workflows.
- Reusable UI and workflow primitives for consultants.
- Strong data ownership boundaries between tenants.
- Incremental module delivery without rewrites.

## 2. Recommended Technology Stack

### 2.1 Application Framework

Use **Next.js with the App Router and TypeScript** for the web application.

Reasons:

- Supports server-rendered, client-rendered, and API workloads in one cohesive framework.
- Strong ecosystem for enterprise SaaS dashboards.
- Enables responsive web delivery without maintaining separate client applications initially.
- Works well with role-based authorization, document rendering workflows, and server actions or route handlers.
- TypeScript supports maintainability as the product grows.

### 2.2 Backend Architecture

Use a **modular monolith** with explicit domain modules.

Reasons:

- The first production version needs cohesive workflows across clients, assessments, briefs, proposals, agreements, and reviews.
- Distributed microservices would add operational complexity before the platform has proven scale boundaries.
- Domain modules can later be extracted into services if needed.
- A single transactional database simplifies auditability and workflow consistency.

### 2.3 Database

Use **PostgreSQL** as the primary relational database.

Reasons:

- Strong transactional guarantees for assessments, scoring, agreements, and implementation tracking.
- Mature support for indexing, constraints, JSONB, row-level security, full-text search, and reporting views.
- Good fit for multi-tenant SaaS data models.

Use **Prisma** or **Drizzle ORM** only after choosing the implementation style. The initial recommendation is **Prisma** if the team values developer speed and schema readability, or **Drizzle** if the team prefers SQL-forward control and lighter abstractions. For this platform, Prisma is the recommended default because the domain model will be broad and the team benefits from generated types and migrations.

### 2.4 Authentication and Authorization

Use **Auth.js with an enterprise identity-ready adapter** for application authentication, backed by PostgreSQL.

Support the following from the start:

- Email/password or passwordless login for early Harbor & Flint users.
- OAuth/OIDC readiness for Microsoft Entra ID and Google Workspace.
- Role-based access control.
- Tenant-scoped authorization.
- Session rotation and secure cookie defaults.

Authorization must be enforced server-side. UI hiding is not sufficient.

### 2.5 UI System

Use:

- **Tailwind CSS** for styling.
- **shadcn/ui or Radix UI primitives** for accessible components.
- **React Hook Form** for form state.
- **Zod** for runtime validation and schema reuse.

Reasons:

- Fast enterprise dashboard development.
- Strong accessibility foundation.
- Consistent component composition.
- Type-safe form and API validation.

### 2.6 Testing

Use a layered testing strategy:

- **Unit tests:** Vitest.
- **Component tests:** React Testing Library.
- **End-to-end tests:** Playwright.
- **Accessibility checks:** axe integration where practical.
- **Database migration checks:** migration generation and test database validation.

Every completed module should include tests for authorization boundaries, validation rules, and critical workflows.

### 2.7 Document Generation

Use a server-side document-generation pipeline with stored templates and generated artifacts.

Recommended approach:

- Store structured source data in PostgreSQL.
- Generate HTML-based documents for previews.
- Render PDF outputs through a controlled server-side renderer.
- Persist generated documents with immutable version metadata.
- Store files in object storage such as S3-compatible storage.

Do not rely on client-only PDF generation for official executive briefs, proposals, or agreements.

### 2.8 Deployment

Recommended production deployment:

- Application hosting: Vercel, Render, Fly.io, or AWS ECS depending on Harbor & Flint's operational preferences.
- Database: managed PostgreSQL such as Supabase, Neon, RDS, or Cloud SQL.
- Object storage: S3-compatible storage.
- Background jobs: managed queue or worker process.
- Observability: structured logs, error tracking, uptime monitoring, and audit trails.

For a production consulting platform, a conservative default is:

- Vercel for the Next.js web app.
- Neon or Supabase for managed PostgreSQL.
- S3-compatible object storage for generated documents.
- Sentry for errors.
- OpenTelemetry-compatible instrumentation for future observability.

## 3. Domain Modules and Build Order

The platform should be organized by business domain, not by technical layer alone.

Required build order:

1. Architecture.
2. Authentication.
3. Dashboard.
4. Client Management.
5. Assessment Engine.
6. Scoring Engine.
7. Executive Brief Generator.
8. Proposal Generator.
9. Agreement Generator.
10. Reporting.
11. Settings.
12. Integrations.

Do not build multiple major modules at once. Each module must ship with tests, validation, authorization, and documentation before moving forward.

## 4. Recommended Repository Structure

```text
.
├── apps/
│   └── web/
│       ├── app/
│       ├── components/
│       ├── lib/
│       └── tests/
├── packages/
│   ├── database/
│   │   ├── prisma/
│   │   └── src/
│   ├── domain/
│   │   ├── auth/
│   │   ├── clients/
│   │   ├── assessments/
│   │   ├── scoring/
│   │   ├── documents/
│   │   ├── implementations/
│   │   └── reviews/
│   ├── ui/
│   ├── config/
│   └── testing/
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── runbooks/
├── scripts/
└── turbo.json
```

Rationale:

- `apps/web` contains the SaaS application shell and route composition.
- `packages/domain` contains reusable domain logic independent of framework routes.
- `packages/database` owns schema, migrations, and database access utilities.
- `packages/ui` keeps reusable visual primitives separate from business workflows.
- `docs/decisions` should contain architecture decision records as significant choices are made.

## 5. Initial Database Structure

The database should start with explicit multi-tenancy, user, client, and workflow foundations.

### 5.1 Tenancy and Identity

Core tables:

- `organizations`: Harbor & Flint and future tenant/company accounts.
- `users`: authenticated people.
- `memberships`: user-to-organization relationship.
- `roles`: role definitions.
- `membership_roles`: assigned roles.
- `sessions` and `accounts`: authentication provider support.
- `audit_events`: immutable business and security audit trail.

Recommended roles:

- `platform_admin`: full system administration.
- `hf_admin`: Harbor & Flint administrative leadership.
- `consultant`: Harbor & Flint consultant user.
- `client_stakeholder`: external client participant.
- `viewer`: read-only user.

### 5.2 Client Management

Core tables:

- `clients`: client organizations served by Harbor & Flint.
- `client_contacts`: stakeholders and contact metadata.
- `client_engagements`: active or historical consulting engagements.
- `engagement_team_members`: Harbor & Flint consultants assigned to an engagement.

### 5.3 Assessments

Core tables:

- `assessment_templates`: reusable OIA template versions.
- `assessment_sections`: grouped assessment areas.
- `assessment_questions`: question bank entries.
- `assessment_instances`: assessment runs for a client engagement.
- `assessment_responses`: captured answers and evidence.
- `assessment_evidence`: uploaded or linked evidence.

Templates must be versioned so historical assessment results remain reproducible after templates evolve.

### 5.4 Scoring

Core tables:

- `scoring_models`: versioned scoring model definitions.
- `scoring_rules`: rules mapped to questions, sections, or dimensions.
- `assessment_scores`: computed results by assessment instance.
- `score_breakdowns`: explainable score components.

Scores must be explainable. Generated executive outputs should be traceable back to source responses and scoring rules.

### 5.5 Documents

Core tables:

- `document_templates`: versioned templates for executive briefs, proposals, and agreements.
- `generated_documents`: generated document records.
- `document_versions`: immutable generated artifact versions.
- `document_approvals`: approval workflow state.

Official documents should be immutable once issued. Revisions should create new versions.

### 5.6 Implementations and Reviews

Core tables:

- `implementation_plans`: plans tied to engagements or proposals.
- `implementation_milestones`: measurable milestones.
- `implementation_tasks`: assigned work items.
- `quarterly_reviews`: QSR records.
- `review_metrics`: metric snapshots and trend data.
- `review_actions`: follow-up commitments.

## 6. Authentication Recommendation

The first authentication module should implement:

- Secure login and logout.
- Session-backed server-side authentication.
- Organization membership checks.
- Role-based authorization helpers.
- Protected route groups.
- Audit events for security-sensitive actions.

Minimum production requirements:

- Passwords must never be stored directly.
- Cookies must be `HttpOnly`, `Secure`, and `SameSite=Lax` or stricter in production.
- All protected server actions and route handlers must verify user identity and tenant access.
- Invitations should be tokenized, expiring, and single-use.
- Account recovery should be rate-limited.

Do not defer tenant scoping. Retrofitting multi-tenancy later is expensive and risky.

## 7. Scalability Concerns

### 7.1 Multi-Tenant Data Isolation

The platform should include organization or tenant identifiers on all tenant-owned records. Queries should always scope by tenant or client engagement. PostgreSQL row-level security can be considered once schema and operational model stabilize.

### 7.2 Assessment and Scoring Versioning

Assessments, templates, and scoring rules will evolve. Version everything used to produce official outputs. Never recompute historical scores against a changed model unless the user explicitly requests a new version.

### 7.3 Document Generation Workloads

PDF and agreement generation can become slow. Use background jobs for heavy generation and expose status to users. Keep generated artifacts in object storage rather than in the relational database.

### 7.4 Reporting Performance

Reporting should start with indexed relational queries. As usage grows, introduce materialized views or analytics replicas before considering a separate data warehouse.

### 7.5 Auditability and Compliance

Consulting outputs may influence executive decisions and contractual agreements. Important actions must create audit events, including assessment submission, score generation, document issuance, approval, and agreement changes.

### 7.6 Integration Boundaries

Integrations should be isolated behind provider interfaces. CRM, e-signature, storage, and identity providers should not leak vendor-specific assumptions into domain modules.

## 8. Security Baseline

Security controls required from the first implementation modules:

- Server-side authorization on every protected action.
- Tenant-scoped data access.
- Input validation with shared schemas.
- CSRF protection where applicable.
- Rate limiting for authentication and invitation endpoints.
- Audit logs for sensitive business actions.
- Secrets managed through environment-specific secret stores.
- No generated official document should be accessible without authorization.

## 9. Accessibility and Responsiveness

The interface must be usable by consultants in meetings, on laptops, tablets, and phones.

Baseline requirements:

- WCAG-aware component primitives.
- Keyboard navigability.
- Visible focus states.
- Semantic headings and landmarks.
- Responsive layouts from mobile to desktop.
- Form labels, descriptions, and validation messaging.

## 10. Delivery Workflow

Each module should be delivered as follows:

1. Confirm scope and acceptance criteria.
2. Implement the smallest production-complete slice.
3. Add tests for core behavior and authorization.
4. Run linting, type checks, tests, and build checks.
5. Fix defects.
6. Document behavior and operational notes.
7. Stop and request product approval before moving to the next module.

## 11. Recommended Next Step

The next module should be **Authentication**. Before implementation begins, the team should approve:

- Authentication provider strategy.
- Whether external client users are supported in the first release.
- Initial role definitions.
- Initial tenant model.
- Hosting target and managed PostgreSQL provider.

Recommended default decision: implement Auth.js with PostgreSQL-backed sessions, organization memberships, role-based authorization, and invitation-based user onboarding.
