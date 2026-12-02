<div align="center">

<img src="logo.png" alt="Cirrina" width="280"/>



</div>


### Cirrina — Business Running Language

**Multi-tenant business operations software**: finance, commerce, HR, hospitality, healthcare, manufacturing, and more — delivered as independently deployable modules behind a single shell.
## Why Cirrina exists

Most businesses stitch together a different tool for every function — one app for inventory, another for HR, another for finance, another for guest/resident management — and pay the integration tax between all of them. Cirrina's purpose is to be **one ERP platform that covers every core business operation**, so an organization runs its finance, commerce, people, and industry-specific operations (hospitality, healthcare, manufacturing) from a single login, a single data model per tenant, and a single admin surface — without paying for or exposing modules they don't need.

It's built multi-tenant from the ground up: each organization gets its own isolated data store, its own licensed subset of modules, and its own admins — the same platform deployment serves every customer. A single org can run as a lean back office (core + finance + HR) or as a full vertical operation (e.g. a hospitality group running front desk, housekeeping, F&B, loyalty, and finance together), just by changing what's licensed — not by changing code.

## What Cirrina is

Cirrina is a **modular ERP platform**. Each business domain (finance, commerce, HR, hospitality, healthcare, manufacturing, AI, analytics, workflow automation, connectors...) ships as its own NestJS + Next.js module with its own API, UI, and deploy lifecycle, orchestrated behind a common shell and gateway. Modules are licensed per organization, so a tenant only sees and runs what they've been provisioned — a module a tenant hasn't licensed doesn't just hide in the UI, it isn't reachable at all.

Internal staff (org admins, accountants, HR, front-desk staff...) work entirely inside the shell, module pages, and role-based permissions. External parties — vendors, clients — get their own in-product sections (vendor/client self-service inside Commerce) gated by the same RBAC rather than a separate portal stack, so there's one access model end to end instead of two.

## Repository map

#### Platform foundation
| Repo | Purpose |
|---|---|
| [cirrina-infrastructure](https://github.com/cirrina-platform/cirrina-infrastructure) | Terraform topology, Docker Compose, the nginx gateway, and operator scripts (deploy, healthcheck, Mongo tooling) — provisions and runs the whole platform on AWS |
| [cirrina-module-core](https://github.com/cirrina-platform/cirrina-module-core) | The platform's spine: authentication, organizations, per-tenant licensing, and the data-access gateway every module talks to |
| [cirrina-module-shell](https://github.com/cirrina-platform/cirrina-module-shell) | The staff-facing application shell — login, dashboard home, sidebar/module routing, and the dashboard-builder entry point. Deliberately kept separate from external-facing portals so an internal bug can't take down customer-facing surfaces |
| [cirrina-module-nginx](https://github.com/cirrina-platform/cirrina-module-nginx) | Reverse-proxy config that routes requests to the right module in local/dev environments |

#### Business modules
| Repo | Purpose |
|---|---|
| [cirrina-module-commerce](https://github.com/cirrina-platform/cirrina-module-commerce) | Inventory, sales, and CRM — stock tracking across locations, bill scanning/OCR, and the vendor/client self-service experience |
| [cirrina-module-finance](https://github.com/cirrina-platform/cirrina-module-finance) | Finance, invoicing, tax/GST, regulatory compliance, and audit, consolidated into one module |
| [cirrina-module-hrm](https://github.com/cirrina-platform/cirrina-module-hrm) | HR operations — people, employee self-service, and workforce management |
| [cirrina-module-hospitality](https://github.com/cirrina-platform/cirrina-module-hospitality) | The hospitality vertical end to end: properties, rooms, reservations, front desk, folios, housekeeping, F&B, events, loyalty, and coliving/resident operations |
| [cirrina-module-healthcare](https://github.com/cirrina-platform/cirrina-module-healthcare) | Healthcare compliance and interoperability — government health-scheme integration (ABDM/ABHA), insurance policy management, telemedicine, standards-based data exchange |
| [cirrina-module-manufacturing](https://github.com/cirrina-platform/cirrina-module-manufacturing) | Manufacturing operations |

#### Automation & intelligence
| Repo | Purpose |
|---|---|
| [cirrina-module-workflow](https://github.com/cirrina-platform/cirrina-module-workflow) | Configuration-driven business process automation — captures API events across modules and runs multi-step workflows (API calls, delays, conditionals) fire-and-forget after the triggering action persists |
| [cirrina-module-connectors](https://github.com/cirrina-platform/cirrina-module-connectors) | Pulls each customer's data (Oracle first, then uploads and recordings) into that customer's own tenant store, and serves it back out to analytics and other modules through one Data API |
| [cirrina-module-analytics](https://github.com/cirrina-platform/cirrina-module-analytics) | Cross-module reporting and analytics |
| [cirrina-module-dashboard-manager](https://github.com/cirrina-platform/cirrina-module-dashboard-manager) | Self-service dashboard builder — 65+ widgets and 26 templates so tenants compose their own views over their own data without engineering involvement |
| [cirrina-module-ai](https://github.com/cirrina-platform/cirrina-module-ai) | AI/ML services supporting the platform (Python) |

#### Shared foundation & experience
| Repo | Purpose |
|---|---|
| [cirrina-shared](https://github.com/cirrina-platform/cirrina-shared) | The common ground every module builds on — shared UI components, layout/navigation, the API client, state stores, shared types, and portal-auth helpers — so modules stay consistent without re-solving the same problems |
| [cirrina-web](https://github.com/cirrina-platform/cirrina-web) | Public marketing/landing site |
| [cirrina-docs](https://github.com/cirrina-platform/cirrina-docs) | Public documentation site |

#### Quality & tooling
| Repo | Purpose |
|---|---|
| [cirrina-tests](https://github.com/cirrina-platform/cirrina-tests) | The platform's single testing surface — Playwright E2E (425+ cases across every module), unit specs, security, sanity, and coverage — so no module tests in isolation with its own inconsistent harness |
| [cirrina-toolsets](https://github.com/cirrina-platform/cirrina-toolsets) | Internal agents and developer tooling used to build and operate Cirrina |
| [cirrina-utils](https://github.com/cirrina-platform/cirrina-utils) | Seed scripts, data-migration tooling, and other operational utilities, deliberately kept as plain bash + curl/jq/mongosh rather than a Node toolchain |

#### Mobile
One native app per persona, each scoped to the module it serves and gated by the same per-module licensing as the web platform — persona is chosen at onboarding and drives client-side feature visibility, not license scope.

| Repo | Purpose |
|---|---|
| [cirrina-mobile-core](https://github.com/cirrina-platform/cirrina-mobile-core) | Shared mobile foundation — auth, navigation shell, and components the other mobile apps build on |
| [cirrina-mobile-adminitration](https://github.com/cirrina-platform/cirrina-mobile-adminitration) | Org-admin app — manage org settings, licensing, and users on the go |
| [cirrina-mobile-crm](https://github.com/cirrina-platform/cirrina-mobile-crm) | Mobile CRM for sales/commerce staff — leads, accounts, and quick capture in the field |
| [cirrina-mobile-pos](https://github.com/cirrina-platform/cirrina-mobile-pos) | Point-of-sale app for commerce/hospitality front-line staff |
| [cirrina-mobile-workforce](https://github.com/cirrina-platform/cirrina-mobile-workforce) | Facilities/workforce management app for field and operations staff |
| [cirrina-mobile-healthcare](https://github.com/cirrina-platform/cirrina-mobile-healthcare) | Role-scoped clinical/hospital-staff workspace for the healthcare vertical |
| [cirrina-mobile-patient](https://github.com/cirrina-platform/cirrina-mobile-patient) | Patient-facing companion app paired with the healthcare module |
| [cirrina-mobile-coliving](https://github.com/cirrina-platform/cirrina-mobile-coliving) | Resident-facing app for multi-property coliving operations, paired with the hospitality module |

## Architecture at a glance

- **Modular by domain** — each module is a self-contained NestJS API + Next.js app, independently deployable, selectively licensed per tenant.
- **Shared foundation** — common UI, auth, and data-access patterns live in `cirrina-shared` and `cirrina-module-core` so modules stay consistent without duplicating infra.
- **Workflow-driven automation** — cross-module business processes run through `cirrina-module-workflow`, a fire-and-forget, post-persistence engine rather than inline synchronous logic.
- **Single data layer, per-tenant isolation** — tenant data is isolated per organization/account, surfaced to modules through connectors and the core data-access gateway.
- **One quality bar** — all modules are covered by the centralized `cirrina-tests` platform (unit, E2E, security, sanity) rather than per-repo test infra.

## Tech stack

NestJS · Next.js · TypeScript · MongoDB · Terraform · Docker · Playwright

---

<div align="center">
<sub>Private organization. For access or questions, contact the platform team.</sub>
</div>
