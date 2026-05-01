# Quickmart Platform — Comprehensive Technical Architecture

> **Working title.** Replace "Quickmart" with your actual product name throughout. The architecture is the substance; the name is a placeholder.

**Document version:** 4.0
**Date:** 2026-04-30
**Audience:** Founders, engineers, and AI coding agents implementing the platform.
**Reading order:** Linear from Part 0 to Part 30 on first read. Subsequent reads can jump to specific parts via the table of contents.

**Changes from v3.0 (this revision):**

This revision is a senior-engineer-review pass — four reviewers (Senior ERPNext developer, Senior mobile developer, Senior backend engineer, Senior frontend engineer) read v3.0 critically and the architecture has been corrected to address their concrete implementation concerns. v3.0 was good at *why*; v4.0 fixes *how*. The primary changes:

- **Backend simplification.** Two backend services for v1, not five. Storefront API and Bridge are kept; Notification Service, Tenant Provisioning Service, and AI Gateway are collapsed into modular packages within the Storefront API monolith for v1. They graduate to separate services only at scale-driven boundaries (defined in Part 23). Single backend language: TypeScript everywhere except `connector_app` (which must be Frappe Python). See ADR-030 and ADR-040.
- **Temporal deferred to v2.** The order-creation saga is implemented as a Postgres-backed state machine with a transactional outbox for v1. Temporal Cloud, the Mumbai-region uncertainty, and the operational lift are not justified by the v1 saga surface. Reopens ADR-008; see ADR-031.
- **Bridge HA architecture made explicit.** Bridge is no longer a single point of failure — minimum two stateless instances behind a load balancer, with shared Postgres + Redis. Tenant credential cache uses TTL-bounded read-through with explicit pub/sub invalidation rather than process-local `lru_cache`. See Part 7.4 (revised).
- **Race conditions at checkout fixed via reservation-before-payment.** The saga now reserves stock first, charges second, commits third. The previous charge-then-create order produced refund-after-payment for any stock loss between cart-add and place-order. See ADR-035 and Part 7.7 (revised).
- **Unified idempotency framework.** Single specification for HTTP `Idempotency-Key`, inbound event `event_id`, and saga deduplication. Single table (`idempotency_record`), single TTL policy, single replay semantic. See Part 11.8 (new).
- **`connector_app` event hooks rewritten as queue-only.** Hooks never make outbound HTTP calls; they enqueue to a local Frappe DocType and a cron flush worker drains. A Bridge outage cannot stall a cashier's bill. See Part 6.3 (revised).
- **Stage 1 Frappe upgrade runbook added.** Per-site backup, per-site migrate with smoke test, automatic rollback on failure. Closes the gap that R-28 mitigation only applied at Stage 2. See Part 4.6 (revised).
- **Tenant Provisioning Service security surface specified.** No SSH; no host shell access. Provisioning runs as a privileged service inside the bench host, accepting RPC over an mTLS-pinned channel, with audited operations. See Part 21.9 (new).
- **Setup Wizard call signature fixed.** `frappe.get_doc("Setup Wizard").update(...)` removed; the correct API `erpnext.setup.setup_wizard.setup_wizard.setup_complete(args)` is the only documented form. See Part 4.5.
- **Mobile state management decided.** Riverpod across all three Flutter apps. The "Riverpod or BLoC" hedge in v3.0 is closed. See ADR-032.
- **Background location architecture rewritten** for Android 12+ foreground-service requirements and OEM battery management on MIUI/ColorOS/RealmeUI/FuntouchOS. Includes per-OEM permission onboarding flow and a polling fallback for FCM-dropped events. See Part 16.2.4 (revised) and Part 18.8 (new).
- **Hardware driver duplication eliminated.** A small `store-edge-service` runs on the in-store LAN and is the single integration point for scales, scanners, and printers. Both POS and Picker App consume it via a stable HTTP/WS contract. See ADR-034 and Part 5.6 (revised).
- **POSNext offline conflict resolution specified.** "Server rejected" is a defined cashier-facing UX with rules for partial-bill, customer-already-served, and reconciliation-required cases. See Part 5.4 (revised).
- **Delivery OTP scheme specified as HOTP.** Per-order seed delivered to customer at order placement and to rider at assignment, with explicit handling of order edits between assignment and delivery. See ADR-036 and Part 16.2.5 (revised).
- **JWT force-logout-all-devices made enforceable.** Server-side `jti` blocklist in Redis with TTL = access-token TTL, plus refresh-token revocation by user. WebSocket connections subscribe to a per-user logout channel. See ADR-037 and Part 12.9 (revised).
- **WebSocket token refresh protocol specified.** Refresh-over-WS using a `auth.refresh` frame; 15-minute access-token expiry no longer breaks long-lived connections. See ADR-038 and Part 11.6 (revised).
- **Unified image upload service.** Single `/v1/uploads/*` API surface used by all clients. Pre-signed S3 PUT, EXIF stripping, virus scan, content-type validation. See ADR-039 and Part 11.9 (new).
- **Postgres → Meilisearch sync via outbox.** No more "we'll figure out the sync." Master_product changes write to an outbox; a worker drains to Meilisearch with bounded staleness (≤30 sec p99). See Part 8.12 (revised).
- **Design system tokens shared across Flutter and React via Style Dictionary.** Single source of truth for typography, color, spacing. See ADR-033 and Part 22.7 (new).
- **Smart search synonym ownership clarified.** Synonyms are content artifacts owned by the onboarding team, versioned in `packages/search-synonyms/`, with a measurement loop on what queries fall through to Gemini. See Part 15.5 (revised).
- **Operator dashboard tech specified.** Next.js App Router, TanStack Query for server state, Zustand for client state, virtualized tables for 100K-row reports, RHF + Zod for forms, Mapbox GL JS for polygon editor. Accessibility section added (WCAG AA, keyboard nav, screen reader). See Part 15.7 (revised) and Part 15.13 (new).
- **Onboarding wizard form state machine specified.** XState chart per Act, autosave to server every 5 sec, magic-link resume for the 1–4 hour Pre-Act-4 worksheet gap. See Part 14.2.4 (revised).
- **Magic List quality gate added.** Phase 4 ship gate measures end-to-end accuracy on real Kerala grocery lists; if <70% per-item match rate, the feature is reframed as a v2 beta until matching improves. See Part 27 (revised).
- **App release engineering plan added.** Two Flutter apps, four Next.js apps, signing-key custodianship, staged rollout cadence, crash-reporting integration, app-version-deprecation policy, and the iOS-rider-app deferral logic. See Part 24.9 (new).
- **Risk register expanded** with R-29 (India Compliance dependency), R-30 (FCM/OEM battery management), R-31 (mTLS in production cert rotation friction), R-32 (Postgres → Meilisearch sync drift), and R-33 (Magic List quality gate failure).
- **New ADRs 030–040** added to Appendix B documenting the above decisions.

**Changes from v2.0 (preserved from v3.0):**

This revision is a critical-review pass after reading the document against Fowler/Cartwright/Horn/Lewis on legacy displacement (https://martinfowler.com/articles/patterns-legacy-displacement/). The whole platform IS a legacy displacement project for InfoSHOPPE / Marg / Tally and must be designed as one. The primary changes:

- **New Part 4.9 — Transitional Architecture and Legacy Coexistence.** Defines parallel-run mode, Legacy Mimic for InfoSHOPPE-format exports, the reconciliation gate, rollback procedure, and hardware pre-flight. Closes the "big bang cutover" gap that v2.0 had.
- **Part 14.2 onboarding wizard restructured.** The five acts become seven: a new Act 0 (hardware pre-flight) before any data is touched; a re-specified Act 4 with proper GST-aware opening balances; a new Act 6 (reconciliation gate) that is non-skippable and produces a trial-balance match against the legacy software before the store goes live. The "15–25 minute" framing is replaced with an honest split between wizard time and data-preparation time.
- **Part 15 reframed away from feature parity.** Per Fowler's warning, "feature parity with InfoSHOPPE" is an explicit anti-goal. The dashboard now defines "earn retirement" criteria for each legacy report instead of trying to match all ~50 of them.
- **Part 3 gains three missing models:** multi-branch tenancy via an `organization` layer, the store-hours data model (was load-bearing for routing but undefined), and the explicit `stock_confidence` maintenance protocol.
- **Phantom-inventory contradiction resolved.** Routing math is updated to bound its dependence on stock data of `stock_confidence < 0.7` and falls back to value-weighted partial-fulfillment scoring when confidence is low. Documented in Part 9.
- **Bridge integration patterns canonicalized.** One write path (saga, now Postgres-backed in v4.0), one read path (mirror with explicit freshness tier), one event path (idempotent inbound from `connector_app` keyed on `event_id`). Documented in Part 7.
- **Several internal contradictions resolved:** `tenant_id` type unified to UUID; "no commission" reframed honestly; POSNext fork upstream-merge position decided; storefront-activation gate enforced rather than aspirational; Open Questions reduced where ADRs already settled them.
- **ADRs 021–029** added to Appendix B documenting the above decisions.
- **Risk register expanded** with R-23 through R-28 (parallel-run divergence, legacy-mimic drift, reconciliation gate failure, multi-region Temporal residency, Gemini cross-border DPDP, multi-tenant ERPNext upgrade blast radius). R-01 reframed with proper time bucketing.

**Changes from v1.0 (preserved from v2.0):**
- New Part 5: The POSNext Fork (rationale and design for replacing ERPNext's built-in POS).
- New Part 15: The Extended Operator Dashboard.
- ADRs 014-020 added to Appendix B.
- Build Plan (Part 23) updated to reflect POSNext as Phase 1 critical path.

---

## Table of Contents

- [Part 0 — How to Use This Document](#part-0--how-to-use-this-document)
- [Part 1 — Vision and Strategy](#part-1--vision-and-strategy)
- [Part 2 — System Overview](#part-2--system-overview)
- [Part 3 — Domain Model](#part-3--domain-model) *(v3.0: §3.8 organizations, §3.9 hours, §3.10 stock confidence)*
- [Part 4 — The ERPNext Layer](#part-4--the-erpnext-layer) *(v3.0: §4.9 Transitional Architecture)*
- [Part 5 — The POSNext Fork](#part-5--the-posnext-fork)
- [Part 6 — The Custom Frappe App (`connector_app`)](#part-6--the-custom-frappe-app-connector_app)
- [Part 7 — The Bridge Layer](#part-7--the-bridge-layer) *(v3.0: §7.1a canonical patterns, §7.1b idempotency)*
- [Part 8 — The Universal Catalog](#part-8--the-universal-catalog)
- [Part 9 — The Routing Engine](#part-9--the-routing-engine) *(v3.0: §9.4 phantom-inventory fix, §9.7a unfulfillable cart)*
- [Part 10 — Address Resolution](#part-10--address-resolution)
- [Part 11 — The Storefront API](#part-11--the-storefront-api)
- [Part 12 — Authentication and Authorization](#part-12--authentication-and-authorization)
- [Part 13 — The Customer App](#part-13--the-customer-app)
- [Part 14 — Supermarket-Side Apps](#part-14--supermarket-side-apps) *(v3.0: §14.2 seven-act wizard)*
- [Part 15 — The Extended Operator Dashboard](#part-15--the-extended-operator-dashboard) *(v3.0: earned retirement framing)*
- [Part 16 — The Delivery Layer](#part-16--the-delivery-layer)
- [Part 17 — Payments and Settlement](#part-17--payments-and-settlement)
- [Part 18 — Notifications](#part-18--notifications)
- [Part 19 — AI Integration (Gemini)](#part-19--ai-integration-gemini)
- [Part 20 — Observability](#part-20--observability)
- [Part 21 — Security and Compliance](#part-21--security-and-compliance)
- [Part 22 — Tech Stack and Build/Buy Decisions](#part-22--tech-stack-and-buildbuy-decisions)
- [Part 23 — Build Plan and Sequencing](#part-23--build-plan-and-sequencing)
- [Part 24 — Operational Runbook](#part-24--operational-runbook)
- [Part 25 — Risk Register](#part-25--risk-register) *(v3.0: R-23 through R-28 added)*
- [Part 26 — Open Questions and Future Work](#part-26--open-questions-and-future-work)
- [Part 27 — The Magic List Feature](#part-27--the-magic-list-feature)
- [Part 28 — agency-agents Integration](#part-28--agency-agents-integration)
- [Part 29 — Documentation Protocol](#part-29--documentation-protocol)
- [Part 30 — Production-Grade Repo and CI/CD Tutorial](#part-30--production-grade-repo-and-cicd)
- [Appendix A — Glossary](#appendix-a--glossary)
- [Appendix B — Decision Log](#appendix-b--decision-log) *(v3.0: ADRs 021–029 added)*


---

## Part 0 — How to Use This Document

### 0.1 Audience

This document is written for three audiences simultaneously, in priority order:

1. **AI coding agents** (Claude, Gemini, Cursor, etc.) that will implement parts of this platform. Sections are self-contained where possible. Cross-references use stable section names. Decisions are written with explicit rationale so an agent does not need to guess intent.
2. **Founders and product owners** making strategic decisions. The Vision, Strategy, Risk, and Build Plan parts are written for them.
3. **Engineers** who will own and extend the system. Domain models, API contracts, and schemas are precise.

When in conflict, the agent-friendliness goal wins. Where a sentence has to choose between being beautiful and being unambiguous, it is unambiguous.

### 0.2 Conventions

- **Imperative voice (must / will / never).** Used for binding architectural decisions.
- **Conditional voice (should / typically).** Used for guidance with explicit room to deviate.
- **"v1" / "v2".** v1 = first production release. v2 = post-pilot improvements (typically 6–12 months later). v3 = scale features (year 2+).
- **Money in INR (₹).** Currency precision: 2 decimal places everywhere except payment gateway records, which use paise (integer).
- **Time in IST.** All user-visible times are IST. All stored timestamps are UTC.
- **IDs are UUIDs unless stated.** External-facing IDs (order numbers, etc.) use a structured format (see Part 3.4). Specifically, `tenant_id` is `UUID` everywhere — every table, every API parameter, every event payload. v2.0 of this document had inconsistencies (`TEXT` in some Bridge schemas vs `UUID` elsewhere); v3.0 normalizes to `UUID`. The Frappe site name (e.g., `krishna.erp.qm.internal`) is a separate human-readable slug derived from `tenant_id` at provisioning time and stored in `tenant_config`.
- **"The platform" = your SaaS.** "The store" = a supermarket. "The customer" = end user buying groceries. "The owner" = supermarket owner. "The picker" = staff who picks orders. "The rider" = delivery person. "The agent" = AI assistant working on this codebase.

### 0.3 What this document is NOT

- Not a product spec for v3 features (loyalty programs, B2B, white-label) — those are explicitly out of scope and listed in [Part 26](#part-26--open-questions-and-future-work).
- Not a UX design document. UI/UX flows are described at the level needed to build them; visual design lives in Figma.
- Not a hiring plan or fundraising deck.
- Not a legal document. Compliance topics are flagged but a lawyer must review final terms.

### 0.4 Reading order for an agent

If an AI agent is implementing a single component, read in this order:
1. [Part 0](#part-0--how-to-use-this-document) (this part) — conventions
2. [Part 2](#part-2--system-overview) — where this component fits
3. [Part 3](#part-3--domain-model) — shared vocabulary
4. The specific Part(s) for the component being built
5. [Part 12](#part-12--authentication-and-authorization) if the component is user-facing
6. [Part 20](#part-20--observability) — every component must emit logs/metrics
7. [Appendix A](#appendix-a--glossary) when unfamiliar terms appear

---

## Part 1 — Vision and Strategy

### 1.1 Problem statement

Local independent supermarkets in tier-2 and tier-3 Indian cities are operationally invisible to digital commerce:

- They run on broken or pirated legacy POS software with no GST compliance, no inventory accuracy, and no analytics.
- They have no online presence. Customers can only buy by walking in.
- They cannot afford to build apps or hire developers. They cannot afford Swiggy/Blinkit's commission rates (15–25%) which would erase their already-thin grocery margins (~5–8%).
- Their owners are not technical and have no time to learn complex software.

Meanwhile, Indian quick-commerce players (Blinkit, Zepto, Swiggy Instamart) operate via dark stores in metros, do not serve smaller cities meaningfully, and when they do, they extract commissions from sellers and customer data from shoppers.

**There is a gap:** millions of local supermarkets, billions of rupees in monthly revenue, and no software stack that lets them digitize without losing margin or control.

### 1.2 Product positioning

The platform is **two products that share infrastructure**:

#### Product A — The ERPNext Migrator

A non-technical-friendly onboarding tool that:
- Migrates supermarkets from legacy POS to ERPNext in a guided, AI-driven flow (15–20 minutes for a basic store).
- Sets up GST, HSN, item categorization, opening balances, POS profiles, and printing.
- Cleans messy legacy data automatically (deduplication, missing fields, HSN suggestion).
- Provides a simplified operator UI (the supermarket never sees ERPNext directly).

This is the wedge. It solves an urgent, paid-for problem and is valuable on its own.

#### Product B — The Quick-Commerce Storefront

A consumer-facing app (UI inspired by Swiggy Instamart) that:
- Presents a single unified catalog of items, store-agnostic to the customer.
- Routes orders behind the scenes to the nearest partner supermarket with stock.
- Uses the supermarket's own staff for picking and their own riders (or contracted) for delivery.
- Charges no commission. Stores pay a flat SaaS fee.

This is the moat. It only works because Product A exists — without ERPNext-clean inventory data, the storefront cannot route reliably.

### 1.3 Comparison to incumbents

| Dimension | Swiggy Instamart / Blinkit | Quickmart Platform |
|---|---|---|
| Inventory ownership | Owns dark stores (Blinkit) or rents them (Instamart) | Independent supermarkets retain ownership |
| Revenue model | Commission on every order (15–25%) | Flat SaaS fee, no per-order commission |
| Geographic focus | Metros, dense residential | Tier-2/3 cities, neighborhood stores |
| Customer relationship | Captured by platform | Shared with store (store can market to repeat customers via the platform) |
| Catalog | Centrally curated, fixed | Universal master + per-store local items |
| Delivery promise | 10 min | Honest 30–45 min |
| Store-side software | Proprietary picker/dispatch app only | Full ERPNext for accounting + storefront layer |

The platform is not racing Instamart on speed. It is racing on **economics for stores** and **reach into smaller cities**.

### 1.4 Business model

**Pricing tiers (illustrative; finalize before launch):**

| Tier | Monthly fee | Order limit | Features |
|---|---|---|---|
| Free | ₹0 | 100 lifetime app orders | Full ERPNext, basic storefront |
| Starter | ₹5,000 | Unlimited | Full storefront, basic analytics |
| Growth | ₹15,000 | Unlimited | Multi-branch, advanced analytics, priority support |
| Chain | Custom | Unlimited | White-label option, central management |

The ERPNext migrator portion is **free for all tiers**. Migration is the loss-leader; the storefront is the monetized product.

**Key business-model rules:**
- **Never take a percentage of order value (GMV).** No "platform fee on COD," no per-item commission, no spread on prices.
- **Subscription fee is the primary revenue source from supermarkets.** Some auxiliary revenue exists (see below) and is disclosed honestly rather than rhetorically denied.
- **Auxiliary revenue, if any:** A fixed per-order delivery fee paid by the customer flows through the platform (the platform clears it as a pass-through). The platform may retain a small fixed amount per delivered order to cover payment processing and routing infrastructure cost — this is a fixed cost recovery, not a percentage of cart. If the platform ever introduces this, it is published, capped at ₹X per order, and shown as a line item to the store.
- **Razorpay processing fees and gateway fees are deducted from the store's settlement** — these are payment-rail costs, not platform revenue. Communicated clearly during Razorpay Route onboarding (Part 17.2).
- **Free tier exists permanently. New stores in new geographies start free.** Anti-gaming: free-tier orders are deduplicated by `customer_phone_hash + tenant_id` to prevent self-ordering loops. Stores observed processing >50% same-customer orders in their free-tier window are flagged for manual review, not auto-suspended.

The earlier rhetoric that "subscription fee is the only revenue source" was overclaim. The substance the platform actually defends is: **no percentage of cart value, ever.** That is the moat against Swiggy/Blinkit.

### 1.5 Go-to-market: phased geographic expansion

Detailed in [Part 23](#part-23--build-plan-and-sequencing). Summary:

- **Phase 0 (months 0–1):** Architecture, design, prototyping. No customers.
- **Phase 1 (months 2–4):** First 3 stores in a single Kerala town (Perumbavoor / Kochi outskirts). ERPNext only, no storefront yet.
- **Phase 2 (months 5–7):** Stores 4–7. Storefront launches in soft mode for those stores.
- **Phase 3 (months 8–10):** Stores 8–15. First 1,000 organic delivery orders.
- **Phase 4 (months 11–14):** Validation gate. Expand to a second city only if KPIs hit.
- **Phase 5 (year 2):** Multi-city. Hire team. Raise capital.

### 1.6 Key strategic principles

These principles should resolve any ambiguity not addressed elsewhere in this document:

1. **The supermarket owns its business.** The platform is a tool, not a marketplace that intermediates.
2. **The customer's data is co-owned by the store, with explicit asymmetry between browse and post-purchase.** While browsing, the customer sees a single unified storefront — the fulfilling store is invisible (ADR-004). Once an order is delivered, the receipt, packaging, and follow-up communications identify the fulfilling store by name. From that moment, that customer is on the store's marketing list (DPDP-compliant opt-out always available). This resolves the apparent tension between ADR-004 and Principle 2: discovery is platform-led, fulfillment is store-led, and the customer learns who served them at exactly the moment when service quality is being evaluated.
3. **Catalog quality over catalog completeness.** A 5,000-item perfect catalog beats a 50,000-item mostly-wrong catalog.
4. **Routing fairness is more important than routing optimality.** Stores will tolerate sub-optimal allocation; they will not tolerate hidden algorithms.
5. **The owner never sees ERPNext directly during normal operation.** ERPNext is an implementation detail. The owner's accountant, however, may legitimately need ERPNext-shaped or InfoSHOPPE-shaped exports — see Part 4.9 (Legacy Mimic).
6. **Build in vertical slices that ship.** Avoid backend-only or frontend-only sprints longer than 2 weeks.
7. **Compliance is not optional.** GST, DPDP Act, FSSAI obligations are first-class concerns from day one.
8. **Migration is a displacement, not a cutover.** Adopt parallel run, transitional architecture, and a rollback path. See Part 4.9.

---

## Part 2 — System Overview

### 2.1 The architecture in one diagram

```
┌──────────────────────────────────────────────────────────────────────────┐
│                            END USERS                                     │
│                                                                          │
│  ┌──────────────┐  ┌────────────────┐  ┌──────────────┐  ┌────────────┐  │
│  │ Customer App │  │ Operator       │  │ Picker App   │  │ Rider App  │  │
│  │ (Flutter)    │  │ Dashboard      │  │ (Flutter)    │  │ (Flutter)  │  │
│  │              │  │ (Next.js PWA)  │  │              │  │            │  │
│  └──────┬───────┘  └───────┬────────┘  └──────┬───────┘  └─────┬──────┘  │
└─────────┼──────────────────┼──────────────────┼────────────────┼─────────┘
          │                  │                  │                │
          │      HTTPS / WSS │                  │                │
          ▼                  ▼                  ▼                ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       THE STOREFRONT API LAYER                           │
│                            (Node.js + NestJS)                            │
│                                                                          │
│  Auth │ Cart │ Catalog │ Orders │ Payments │ Notifications │ Reviews     │
│  Search │ Routing │ Settlement │ Tenant Mgmt │ Admin                     │
└─────────────────────────────┬────────────────────────────────────────────┘
                              │
                              │ (internal RPC, message queue)
                              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                          THE BRIDGE LAYER                                │
│                              (Python)                                    │
│                                                                          │
│  Tenant Resolver │ Sync Workers (per-tenant) │ Webhook Receivers         │
│  Write Queue + Saga Engine │ Read Cache (Postgres + Redis)               │
│  Catalog Mirror │ Order Translator                                       │
└─────────────────────────────┬────────────────────────────────────────────┘
                              │
                              │ (REST API + custom RPC + event stream)
                              ▼
┌──────────────────────────────────────────────────────────────────────────┐
│                       MULTI-TENANT ERPNEXT                               │
│                                                                          │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐                   │
│  │  Tenant 1     │ │  Tenant 2     │ │  Tenant N     │   ...             │
│  │  ─────────    │ │  ─────────    │ │  ─────────    │                   │
│  │  ERPNext      │ │  ERPNext      │ │  ERPNext      │                   │
│  │  + connector  │ │  + connector  │ │  + connector  │                   │
│  │  MariaDB      │ │  MariaDB      │ │  MariaDB      │                   │
│  └───────────────┘ └───────────────┘ └───────────────┘                   │
└──────────────────────────────────────────────────────────────────────────┘

         External integrations:
         ┌─────────────┐ ┌──────────────┐ ┌────────────┐ ┌─────────────┐
         │  Razorpay   │ │  MapmyIndia  │ │   Gemini   │ │  MSG91/FCM  │
         │  (payments) │ │  (geocoding) │ │   (AI)     │ │  (notifs)   │
         └─────────────┘ └──────────────┘ └────────────┘ └─────────────┘
```

### 2.2 Component inventory

The complete set of components that must be built. Each is detailed in a later part.

#### Customer-facing
| ID | Component | Tech | Detailed in |
|----|----|----|----|
| C1 | Customer Mobile App | Flutter | [Part 13](#part-13--the-customer-app) |
| C2 | Customer PWA (web) | Next.js | [Part 13](#part-13--the-customer-app) |

#### Supermarket-facing
| ID | Component | Tech | Detailed in |
|----|----|----|----|
| S1 | Onboarding Wizard | Next.js | [Part 14.2](#142-the-onboarding-wizard) |
| S2 | Operator Dashboard | Next.js PWA | [Part 14.3](#143-the-operator-dashboard) |
| S3 | Picker App | Flutter | [Part 14.4](#144-the-picker-app) |
| S4 | Owner Portal | Next.js | [Part 14.5](#145-the-owner-portal) |

#### Delivery-facing
| ID | Component | Tech | Detailed in |
|----|----|----|----|
| D1 | Rider App | Flutter | [Part 16](#part-16--the-delivery-layer) |

#### Backend services (v4.0 modular monolith — see ADR-040 and Part 11.1)
| ID | Component | Tech | Detailed in |
|----|----|----|----|
| B1 | Storefront API (modular monolith) | Node.js + NestJS | [Part 11](#part-11--the-storefront-api) |
| B2 | Bridge Layer | Node.js (Fastify + BullMQ) | [Part 7](#part-7--the-bridge-layer) |
| B3 | Custom Frappe App `connector_app` | Python (Frappe) | [Part 6](#part-6--the-custom-frappe-app-connector_app) |
| B4 | Provisioning Module (in B1) + Provisioning Agent (per-bench-host) | Node.js + privileged agent | [Part 21.9](#219-tenant-provisioning-service--security-surface) |
| B5 | Catalog Module (in B1) | Node.js | [Part 8](#part-8--the-universal-catalog) |
| B6 | Routing Module (in B1) | Node.js | [Part 9](#part-9--the-routing-engine) |
| B7 | Notification Module (in B1) | Node.js | [Part 18](#part-18--notifications) |
| B8 | Payment Module (in B1) | Node.js | [Part 17](#part-17--payments-and-settlement) |
| B9 | AI Gateway Module (in B1) | Node.js | [Part 19](#part-19--ai-integration-gemini) |
| B10 | `store-edge-service` (per-store, in-LAN) | Node.js | [Part 5.6](#56-hardware-integration-via-the-store-edge-service) |

#### Internal tooling
| ID | Component | Tech | Detailed in |
|----|----|----|----|
| I1 | Platform Admin Dashboard | Next.js | [Part 24.5](#245-platform-admin) |
| I2 | Catalog Moderation Queue | Next.js (part of I1) | [Part 8.6](#86-moderation-and-quality) |

#### Infrastructure
| ID | Component | Detailed in |
|----|----|----|
| F1 | Multi-tenant ERPNext deployment | [Part 4](#part-4--the-erpnext-layer) |
| F2 | Observability stack | [Part 20](#part-20--observability) |
| F3 | CI/CD pipelines | [Part 24.2](#242-deployment) |
| F4 | Secrets management | [Part 21.4](#214-secrets-and-key-management) |

### 2.3 Data flow at a glance

A single customer order traverses these systems in order:

1. **Customer App** → location resolution → Storefront API
2. **Storefront API** → catalog read (its own Postgres mirror) → returns item list
3. **Customer App** → adds items to cart → Storefront API (Redis-backed cart)
4. **Customer App** → checkout → Storefront API runs **routing engine** → picks store → **payment** via Razorpay
5. **Storefront API** → enqueues "create order" job → **Bridge**
6. **Bridge** → calls `connector_app` RPC inside the chosen tenant's ERPNext → Sales Order created
7. **ERPNext** → `connector_app` hooks fire → push events → Bridge → WebSocket push to **Operator Dashboard** and **Customer App**
8. **Picker** → uses **Picker App** → marks items found/substituted → Bridge → ERPNext updates
9. **Rider** → uses **Rider App** → marks delivered → Bridge → ERPNext finalizes Sales Invoice + Payment Entry + Delivery Note
10. **Storefront API** → notifies customer of completion
11. **End of day:** Bridge runs reconciliation worker → compares Storefront orders vs ERPNext records → produces settlement report → Razorpay payout

### 2.4 Architectural principles (binding)

These principles override any ambiguity in later parts.

1. **The Bridge is the only path between Storefront and ERPNext.** Storefront never calls ERPNext directly. ERPNext never calls Storefront directly.
2. **ERPNext is the system of record for accounting; Storefront is the system of record for customer experience.** When they disagree, ERPNext wins on financial questions; Storefront wins on UX questions (cart state, ratings, browsing history).
3. **Per-tenant isolation is absolute.** No tenant's data leaks into another tenant's queries. Multi-tenancy is enforced at the Bridge boundary, not relied on inside ERPNext.
4. **Idempotency everywhere.** Every cross-system write operation must be idempotent via a stable external ID.
5. **Eventually-consistent reads, strongly-consistent writes.** Stock data shown to customers can be 30 seconds stale. Stock decrement on order placement must be atomic.
6. **Soft-fail visible, hard-fail invisible.** Customer-facing errors should always be human-readable. System-internal errors should be logged with full context but never surfaced raw.
7. **Catalog is platform-owned, listings are store-owned.** The Master Product belongs to Quickmart. The Store Listing (price, stock, store-specific image override) belongs to the store.

---

## Part 3 — Domain Model

### 3.1 Core entities

The platform's domain has 14 primary entities. Every other entity is a supporting structure (line items, status enums, etc.).

| Entity | Owner | Lives in |
|---|---|---|
| **User** (customer) | Platform | Storefront DB |
| **Address** | Platform | Storefront DB |
| **Tenant** (supermarket) | Platform | Platform Tenant DB |
| **TenantMembership** (user-role-tenant) | Platform | Platform Tenant DB |
| **Brand** | Platform | Catalog DB |
| **Category** | Platform | Catalog DB |
| **MasterProduct** | Platform | Catalog DB |
| **StoreListing** (per-store price/stock for a master) | Platform (data sourced from ERPNext) | Catalog DB |
| **LocalItem** (store-only, no master) | Platform (data sourced from ERPNext) | Catalog DB |
| **Cart** | Platform | Redis (transient) |
| **Order** | Platform | Storefront DB |
| **OrderLine** | Platform | Storefront DB |
| **Payment** | Platform | Storefront DB |
| **DeliveryAssignment** | Platform | Storefront DB |

ERPNext additionally owns: `Item`, `Item Price`, `Bin` (stock), `Customer`, `Sales Order`, `Sales Invoice`, `Delivery Note`, `Payment Entry`, and accounting entities. These are mirrored or referenced from the Bridge but never owned by the platform DB.

### 3.2 Entity-relationship overview

```
User ─┬─ has many ─→ Address
      │
      ├─ has many ─→ Order ─┬─ has many ─→ OrderLine ─→ MasterProduct (or LocalItem)
      │                     │
      │                     ├─ has one ──→ Tenant (the fulfilling store)
      │                     │
      │                     ├─ has one ──→ Payment
      │                     │
      │                     └─ has one ──→ DeliveryAssignment ─→ Rider (User w/ rider role)
      │
      └─ has many ─→ TenantMembership ─→ Tenant
                          │
                          └─ role ∈ {owner, manager, picker, rider}

Tenant ─┬─ has many ─→ TenantMembership
        ├─ has one ──→ ServicePolygon (geo)
        ├─ has many ─→ StoreListing ─→ MasterProduct
        ├─ has many ─→ LocalItem (no master)
        └─ has one ──→ ERPNextInstance (connection details)

MasterProduct ─┬─ has one ── Brand
               ├─ has one ── Category
               ├─ has many → StoreListing (one per tenant that stocks it)
               └─ has many → variants (other MasterProducts in same family)
```

### 3.3 Identity model

A **User** is the universal identity unit. The same `user_id` represents:
- A customer ordering groceries
- A supermarket owner managing their store
- A picker working at one or more stores
- A rider delivering for one or more stores

Roles are assigned via **TenantMembership**, which represents `(user_id, tenant_id, role, status)`.

```
Example:
  User U1 has memberships:
    (U1, T_Krishna, owner, active)
    (U1, T_Krishna, picker, active)   ← owner can also pick if needed
    (U1, T_Devi, owner, active)       ← runs two stores

  User U2 has memberships:
    (U2, NULL, customer, active)       ← pure customer, no tenant
    (U2, T_Krishna, customer_marketing_optin, active)  ← opted into Krishna's marketing
```

The same phone number identifies one User across all roles. Switching roles in the app is a UI-level concept, not an identity-level one.

### 3.4 ID schemes

Every external-facing ID follows a structured format for human readability and routability:

| Entity | Format | Example |
|---|---|---|
| Order (platform) | `QM-O-YYMMDD-XXXXXX` | `QM-O-260429-A7B4C1` |
| Order (per-tenant in ERPNext) | ERPNext's native naming | `SAL-ORD-2026-00482` |
| Tenant | `QM-T-XXXX` | `QM-T-0042` |
| User | UUIDv4 (internal); phone is external identifier | — |
| MasterProduct | `MP-XXXXXXXX` | `MP-A8F4C2D1` |
| Payment | `QM-P-YYMMDD-XXXXXX` | `QM-P-260429-XYZ012` |
| Delivery | `QM-D-YYMMDD-XXXXXX` | `QM-D-260429-RID001` |

All internal database primary keys are UUIDv7 (time-sortable). External IDs are derived from the UUID + a short hash for human use.

### 3.5 Status / lifecycle enums

#### Order status (canonical)

```
draft → payment_pending → payment_confirmed → routed →
  → accepted_by_store → picking → packed → out_for_delivery →
  → delivered → completed
                             OR
draft → payment_pending → payment_failed
                             OR
any_state → cancelled
                             OR
any_state → returned (after delivered)
```

Each state transition is recorded with timestamp and actor. Backwards transitions are forbidden except:
- `payment_pending → draft` (within 5 min of cart abandonment)
- Explicit administrative override (audited)

#### Tenant status

```
trial → active → past_due → suspended → terminated
```

#### Item availability (per StoreListing)

```
in_stock → low_stock → out_of_stock → discontinued
```

Computed from `stock_qty + stock_confidence + manual_override`.

### 3.6 Multi-tenancy boundaries

Three tenant-scope rules:

1. **Tenant data is scoped at the Bridge.** All Bridge operations require an explicit `tenant_id`. There is no "default tenant."
2. **Catalog is global.** Master products and brands are shared across all tenants.
3. **Customer data is global, but tenant-marketing-opted-in is scoped.** A customer ordering from Krishna does not appear in Devi's customer list unless they explicitly order from Devi. Stores never see other stores' customers.

### 3.7 Currency, units, and time

- **Currency:** INR throughout. Stored as decimal (10, 2). Payment gateway numbers are paise (integer).
- **Quantity units:** Stored with explicit unit (e.g., `{value: 5.0, unit: "kg"}`). Display formatted by client. Unit conversion factors live on `MasterProduct`.
- **Time:** Stored as UTC ISO-8601 timestamps. Displayed in IST. Day boundaries for business logic (settlement, daily limits) are IST midnight.

### 3.8 Organizations and multi-branch tenants

A `tenant` represents one operating store. Some businesses run multiple stores (chains, family-run multi-branch). The platform models this with an `organization` layer above tenant:

```sql
CREATE TABLE organization (
  id UUID PRIMARY KEY,
  legal_name TEXT NOT NULL,
  primary_gstin TEXT,            -- if same GSTIN across branches
  billing_contact_user_id UUID REFERENCES "user"(id),
  billing_tier TEXT NOT NULL,    -- free | starter | growth | chain
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

ALTER TABLE tenant ADD COLUMN organization_id UUID REFERENCES organization(id);
ALTER TABLE tenant ADD COLUMN branch_label TEXT;   -- "Perumbavoor Main", "Kochi Branch 2"
```

Rules:
- A solo store has its own `organization` row with one tenant attached. The owner barely sees this distinction.
- A chain has one `organization` and N tenants, one per branch. Each branch has its own ERPNext site (data isolation at branch level), its own service polygon, its own staff, its own settlement Razorpay Linked Account.
- Billing rolls up to the `organization`. The Growth tier "multi-branch" pricing means one `organization` subscription covers all attached `tenant` rows.
- Some reports cross branches (e.g., consolidated P&L for the chain owner). These are explicit cross-tenant queries handled by the Bridge with `organization_id`-scoped permissions; they are the exception, not the default. The "tenant data is scoped" rule still holds for everything else.

For v1, only one branch per organization is supported in the wizard. Multi-branch onboarding is a Phase 5 feature.

### 3.9 Store hours and availability

Routing requires `tenant.is_open_now`. That value is computed, not stored, from a per-tenant operating-hours model:

```sql
CREATE TABLE tenant_hours (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL REFERENCES tenant(id),
  day_of_week SMALLINT NOT NULL,   -- 0 = Monday ... 6 = Sunday
  open_time TIME NOT NULL,
  close_time TIME NOT NULL,
  delivery_open_time TIME,         -- optional: app-delivery hours, often narrower than walk-in hours
  delivery_close_time TIME,
  UNIQUE (tenant_id, day_of_week)
);

CREATE TABLE tenant_hours_override (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL REFERENCES tenant(id),
  date DATE NOT NULL,
  is_closed BOOLEAN DEFAULT false,
  open_time TIME,
  close_time TIME,
  reason TEXT,                     -- "Holiday", "Inventory day", "Power outage"
  UNIQUE (tenant_id, date)
);
```

Two separate hour bands (`open_time` for walk-in, `delivery_open_time` for app delivery) reflect that many Kerala stores accept walk-in customers from 7am but only have a picker on duty from 9am.

Manual override (paused store) is layered on top via the existing `pause/resume` flow in Part 14.3.4. The complete predicate:

```
is_open_now(tenant) =
    NOT tenant.is_paused
  AND NOT (override exists for today AND override.is_closed)
  AND now_ist BETWEEN effective_open AND effective_close
```

A 30-second TTL cache on `is_open_now` is acceptable; the routing engine reads from this cache. When `pause` or `resume` is invoked, the cache is invalidated synchronously.

### 3.10 Stock confidence: definition and update protocol

`store_listing.stock_confidence` is a number in `[0, 1]` representing how trustworthy the recorded `stock_qty` is. It is **not** an opinion — it is computed from observed events. The full update protocol:

| Event | Effect on confidence |
|---|---|
| Successful pick (picker found expected qty) | `+= 0.05`, capped at 1.0 |
| Picker not-found event ("shelf empty though system says 3") | `-= 0.20`, floored at 0.0 |
| Cycle count / physical inventory match | Reset to 1.0 |
| Cycle count / physical inventory mismatch | Reset to 0.4 (mismatch is bigger trust hit than a single not-found) |
| Stock receipt (purchase invoice posted in ERPNext) | `+= 0.10`, capped at 1.0 |
| 7 days without any pick or count event | Decay by 0.05 |
| Customer-reported missing item (post-delivery complaint) | `-= 0.15` for the affected item |

Confidence is per `(tenant_id, erp_item_code)`, persisted on `store_listing.stock_confidence`. A nightly job decays stale confidences and a Bridge worker writes confidence updates as picker events arrive.

This field is **load-bearing** for routing (Part 9) — when `stock_confidence < 0.7`, the routing engine de-weights `fulfillment_completeness` for that listing and falls back to value-weighted partial-fulfillment scoring. See Part 9.4 (revised) for the math.

---

## Part 4 — The ERPNext Layer

### 4.1 Why ERPNext

ERPNext is chosen as the backend because:
- It handles full accounting (GST, HSN, double-entry, Indian compliance) which is mandatory for any Indian supermarket.
- It is open-source — no per-tenant license costs.
- It has a mature multi-tenant deployment story (Frappe sites).
- Its Python codebase allows custom apps with deep integration (`connector_app`).
- It includes inventory, purchase, and delivery management — saving the platform from rebuilding these.

It is **not** suitable as the customer-facing layer because:
- Its UI is too complex for non-technical owners and far too slow for end consumers.
- Its API is not designed for high-frequency public use.
- Its data model is too granular for a clean customer experience.

ERPNext's built-in POS module is **not** used. See Part 5 for the rationale and the POSNext fork that replaces it.

The platform thus uses ERPNext as a **headless backend**, accessed only through the Bridge.

### 4.2 Multi-tenant deployment topology

#### Stage 1 (1–10 tenants): Single Frappe bench

```
┌────────────────────────────────────────────┐
│  Single VPS (e.g., 8 vCPU, 16 GB RAM)      │
│  ┌──────────────────────────────────────┐  │
│  │ Frappe Bench                         │  │
│  │  ├── site krishna.erp.qm.local        │  │
│  │  ├── site devi.erp.qm.local           │  │
│  │  ├── site lulu.erp.qm.local           │  │
│  │  └── ...                              │  │
│  ├── MariaDB (one DB per site)           │  │
│  ├── Redis (queue + cache)               │  │
│  └── Nginx (reverse proxy)               │  │
└────────────────────────────────────────────┘
```

- Each site has its own MariaDB database. Database isolation is enforced by Frappe.
- All sites share the same bench (= same code version).
- Sites accessed by hostname: `krishna.erp.qm.internal`, etc.
- DNS for these hostnames is internal (private network) — the public internet cannot reach them directly.

#### Stage 2 (10–50 tenants): Multiple benches, sharded by region

```
Bench-Kerala (server A)    Bench-Karnataka (server B)    ...
  ├── 20 tenant sites         ├── 20 tenant sites
  └── ...                     └── ...
```

Sharding by region keeps latency low (Kerala stores' bridge talks to Kerala server, etc.) and limits blast radius of upgrades.

#### Stage 3 (50+ tenants): Kubernetes

```
K8s cluster
  ├── Namespace: tenant-001 → Frappe pod + MariaDB statefulset
  ├── Namespace: tenant-002 → ...
  └── Shared services: ingress, monitoring, backups
```

Each tenant gets its own namespace for isolation. Resource quotas prevent noisy-neighbor problems.

**The platform must support all three stages with the same codebase.** The connection layer (Bridge) reads tenant connection details from a config table, so the underlying topology is opaque to other services.

### 4.3 Required ERPNext apps per tenant

Every tenant ERPNext instance has these apps installed:

1. **erpnext** (core)
2. **india_compliance** (GST, HSN, e-invoicing, e-way bill)
3. **connector_app** (your custom app — see [Part 6](#part-6--the-custom-frappe-app-connector_app))
4. **payments** (only if the store accepts non-Razorpay payments; not v1)

### 4.4 Tenant provisioning

Provisioning a new tenant must complete in under 10 minutes end-to-end. The process:

```
INPUT: { business_name, owner_name, owner_phone, owner_email, gstin (optional),
         address, city, state, pincode }

PROCESS:
  1. Validate GSTIN if provided (against india_compliance lookup or GST API).
  2. Generate tenant_id and subdomain slug (e.g., "krishna-supermarket-perumbavoor").
  3. Provision Frappe site:
       bench new-site <slug>.erp.qm.internal \
         --db-name <db> --admin-password <random>
  4. Install apps:
       bench --site <slug> install-app erpnext
       bench --site <slug> install-app india_compliance
       bench --site <slug> install-app connector_app
  5. Run setup wizard programmatically (see Part 4.5):
       Country: India
       Currency: INR
       Fiscal year: 1 April – 31 March
       Chart of Accounts: India template
       Company: <business_name>
  6. Apply India Compliance settings (GST, HSN, e-invoicing thresholds).
  7. Create platform service user with API key/secret.
  8. Configure connector_app settings (Bridge endpoint, API key).
  9. Insert tenant row in Platform Tenant DB with status=trial.
 10. Insert TenantMembership for owner with role=owner.
 11. Trigger initial catalog matching pipeline (asynchronous).
 12. Send welcome email with operator dashboard URL.

OUTPUT: { tenant_id, operator_dashboard_url, status: "trial" }
```

The provisioning service is **idempotent** — running it twice with the same inputs produces no duplicates and either advances or resumes a half-complete provisioning.

Failure recovery: each step records its completion in a `tenant_provisioning_log` table. If step 5 fails, retrying the provisioning resumes from step 5 without re-running steps 1–4.

### 4.5 ERPNext setup wizard automation

ERPNext's first-time setup is normally a UI flow. The provisioning service runs it programmatically via the canonical Frappe entry point:

- `erpnext.setup.setup_wizard.setup_wizard.setup_complete(args)` — runs the canonical setup flow programmatically. This is the **only** documented form. v3.0 erroneously listed `frappe.get_doc("Setup Wizard").update(...)` alongside; that is not a real API (Setup Wizard is not a DocType you `get_doc` on) and has been removed.

The provisioning service invokes `setup_complete` via the bench's RPC channel (Part 21.9), not by directly importing the Frappe runtime, because the provisioning service runs out-of-process from the bench.

The full setup payload structure (passed as `args`):

```python
{
  "language": "en",
  "country": "India",
  "currency": "INR",
  "timezone": "Asia/Kolkata",
  "company_name": "Krishna Supermarket",
  "company_abbr": "KS",
  "company_tagline": "",
  "fy_start_date": "2026-04-01",
  "fy_end_date": "2027-03-31",
  "chart_of_accounts": "Standard with Numbers - India",
  "domains": ["Retail"],
  "first_name": "<owner_name>",
  "email": "<owner_email>",
  ...
}
```

After `setup_complete`, the provisioning service applies India-specific overrides:

- Enable "Enable Perpetual Inventory" in Stock Settings
- Set default warehouse, expense account, income account
- Configure POS Profile defaults
- Apply default Tax Templates for GST 0/5/12/18/28%
- Configure Invoice naming series with a Year-suffixed pattern (e.g., `INV-26-####`)

### 4.6 Backup, recovery, and upgrades

#### Backup schedule

| Frequency | What | Where | Retention |
|---|---|---|---|
| Hourly | MariaDB transaction log | Same server | 24 hours |
| Daily | Full DB dump per tenant | Object storage (S3-compatible) | 30 days |
| Weekly | Full DB dump + files (`bench backup --with-files`) | Object storage, different region | 90 days |
| Monthly | Cold archive | Object storage, Glacier-equivalent | 7 years (compliance) |

Backups are tested by a monthly automated restore-to-staging job. If the restore job fails, an alert fires.

#### Disaster recovery RPO/RTO

- **RPO (Recovery Point Objective):** 1 hour — at most 1 hour of data loss in worst case.
- **RTO (Recovery Time Objective):** 4 hours — worst case, a tenant is down for 4 hours.

For data loss scenarios involving accounting (Sales Invoices, Payment Entries), the platform reconstructs from the Storefront DB's order history if the ERPNext backup is unavailable.

#### Upgrade path

ERPNext releases major versions roughly annually. The platform's upgrade strategy depends on which deployment stage the platform is in.

**General principles (all stages):**

1. **Stay 1 version behind latest stable.** Cutting-edge ERPNext often has regressions.
2. **Upgrade staging first.** Run for 2 weeks. Validate `connector_app` compatibility.
3. **Maintenance windows scheduled outside business hours** (03:00–06:00 IST).
4. **Per-tenant smoke test gates progression** to the next tenant; one failure halts the run.
5. **Rollback plan tested quarterly** in staging — not just documented.

**Stage 1 (single bench, 1–10 tenants) — the v1 reality:**

A `bench migrate` runs all patches against all sites in sequence. Frappe does NOT have transactional cross-site migration semantics — if patch #47 fails on site #6, sites #1–5 are upgraded and #6–10 are not. The Stage 1 runbook handles this explicitly:

```
For each upgrade:

1. Pre-flight (the day before)
   - Restore latest staging backup of each production site to staging bench
   - Run target version's `bench migrate` against staging
   - Run connector_app integration smoke suite (creates a sales invoice,
     verifies event lands in Bridge, verifies stock decrement)
   - If any failure → abort upgrade, file bug, retry next cycle

2. Production run (during maintenance window)
   - Stop incoming connector_app event delivery (Bridge holds events in queue)
   - For each site, in order, smallest-tenant-first:
     a. bench backup --site <site>          # full backup, includes files
     b. bench --site <site> migrate          # site-scoped migrate
     c. Run smoke test against <site>        # synthetic sales invoice
     d. If smoke test fails:
          → bench --site <site> restore <backup>
          → Halt run; alert operator; this site stays on old version
          → Do NOT continue to next site (mixed-version state on shared
            bench code is unsupported — see note below)
   - Resume Bridge event delivery
   - Verify replay of held events drains within 10 minutes

3. Post-flight (within 1 hour)
   - Per-tenant health dashboard green for all upgraded tenants
   - Bridge → ERPNext error rate at baseline
   - Sample 5 tenants and verify a manual order completes end-to-end
```

**The shared-bench mixed-version constraint:** because Stage 1 uses a single bench with shared Frappe and ERPNext code, all sites on that bench MUST run the same code version after a successful upgrade. If site #6 fails to migrate, the bench is held at the old version for ALL sites — sites #1–5 get rolled back to the old version too (they ran with the new code for a few minutes; their data is structurally OK but the audit log is messy). This is acceptable cost because Stage 1 tenants are early customers who accept this fragility; it is also the strongest argument for moving to Stage 2 (multi-bench) by tenant 15, before the blast radius gets uncomfortable.

**Stage 2 (multi-bench, 10–50 tenants):**

Per-bench batches: first batch = internal test bench, second batch = 1 customer bench (5% of tenants), wait 48 hours, then 25%, then rest. Each bench upgrade is independent — failure on one bench does not affect others.

**Stage 3 (Kubernetes, 50+ tenants):**

Per-namespace canary deploys. The full standard rolling-upgrade story applies.

**Rollback drills:** quarterly, the team runs the rollback procedure on a real staging restore. The drill is logged and the duration is tracked — RTO is not aspirational, it's measured.

### 4.7 Custom DocTypes added by `connector_app`

The custom Frappe app adds these DocTypes to each ERPNext instance:

| DocType | Purpose | Detailed in |
|---|---|---|
| `Platform Connector Settings` | Single doc storing Bridge URL, API key, sync flags | [Part 6.4](#64-platform-connector-settings-doctype) |
| `Platform Sync Log` | Log of inbound/outbound sync events (debug) | [Part 6.5](#65-sync-log-doctype) |
| `Platform Order Map` | Maps platform order ID → ERPNext SO/SI | [Part 6.6](#66-order-mapping-doctype) |

It also adds **custom fields** to existing DocTypes (e.g., `Sales Order.platform_order_id`). See [Part 6.7](#67-custom-fields-on-existing-doctypes).

### 4.8 What the supermarket owner can and cannot do directly in ERPNext

Most owners will never see ERPNext. But for specific power-user cases (filing GST returns, custom reports), they may be given direct ERPNext access via a separate URL.

Permissions for owner-direct access:

| Permission | Access | Reason |
|---|---|---|
| Item, Item Price, Item Group | Read/write | Catalog management |
| Sales Invoice, Sales Order, Delivery Note | Read | Reports |
| Sales Invoice, Sales Order, Delivery Note | Write | Forbidden — only via platform |
| Customer | Read/write | Customer master |
| Stock Reconciliation | Read/write | Periodic stocktaking |
| Chart of Accounts | Read | Reports |
| Chart of Accounts | Write | Forbidden — would break accounting |
| Setup / DocType / Custom Fields | None | Forbidden — system-level changes |
| `connector_app` DocTypes | None | Platform-managed |

This is enforced by ERPNext role permissions assigned at provisioning.

### 4.9 Transitional Architecture and Legacy Coexistence

> This section was added in v3.0. It exists because the platform IS a legacy displacement project, and v2.0 of this document treated migration as a one-shot cutover — a pattern Fowler/Cartwright/Horn/Lewis call out as the most common cause of failed legacy modernizations. This section installs the missing scaffolding.

#### 4.9.1 The principle: displacement, not cutover

A new store does not "switch" from InfoSHOPPE/Marg/Tally to the platform. It runs both systems in parallel for a defined period, the new system mimics the artifacts the old system produced, and the old system is retired only after the new system has demonstrably matched it. The store's accountant, suppliers, and tax filings see continuity throughout.

This is implemented through four mechanisms, drawn directly from Fowler's pattern catalog:

1. **Parallel-run mode** (Section 4.9.2) — the old POS keeps running for a configurable number of days while the platform shadows it.
2. **Reconciliation gate** (Section 4.9.3) — the wizard does not declare onboarding complete until the new system's trial balance matches the old system's to within tolerance.
3. **Legacy Mimic** (Section 4.9.4) — the platform produces InfoSHOPPE-shaped exports for as long as the store's accountant or tax consultant needs them.
4. **Rollback path** (Section 4.9.5) — at any point in the first 30 days, the owner can elect to roll back; the legacy data is never destroyed until the rollback window closes.

#### 4.9.2 Parallel-run mode

For the first 14 days after onboarding (configurable, 7–30), the store operates in `parallel_run_mode = true`. In this mode:

- **Walk-in billing happens on the platform's POSNext fork** as designed — this is the new system serving real transactions.
- **The owner is asked to also enter the day's totals into InfoSHOPPE** (or whatever legacy software they use) at end-of-day. This is a 5-minute task; the platform helps by producing a same-day summary in InfoSHOPPE-compatible format (see Legacy Mimic, 4.9.4).
- **The platform shadows nothing automatically into InfoSHOPPE** — there is no integration that writes into the legacy system. Coupling to legacy internals would be a Fowler "Legacy Mimic gone too far" anti-pattern. The owner does the dual-entry; the platform makes it easy.
- **Daily reconciliation report**: every morning, the operator dashboard shows yesterday's totals from the platform alongside the totals the owner entered into InfoSHOPPE. Differences are flagged and explained where possible ("3 transactions in InfoSHOPPE, 5 on platform — possibly walk-in billed twice; check transaction IDs"). The owner can mark each day as "reconciled" before it disappears from the surface.

The point of parallel run is not redundancy. It is **trust calibration.** Owners who have been running InfoSHOPPE for ten years do not believe a new system's books until they've watched it match for two weeks. The platform's value depends on the owner's confidence; the parallel run is what generates the confidence.

`parallel_run_mode` is a flag on `tenant_config`. It can be extended once (by the owner) up to 30 days, then it auto-expires.

#### 4.9.3 The reconciliation gate

Onboarding (Part 14.2) does not complete on Act 5 ("test sale"). It completes on Act 6 ("reconciliation"), which is non-skippable. The gate runs at Day 7 of parallel run by default.

The gate produces three reconciliation reports:

1. **Trial balance match.** The platform's ledger (per ERPNext) is exported in InfoSHOPPE's chart-of-accounts shape. Side-by-side with the legacy system's TB. Acceptable variance: ≤ 0.5% of total revenue, attributable to documented timing differences. Larger variances block completion and trigger a remediation flow with the onboarding specialist.
2. **Stock count match.** A spot count of the top 30 SKUs by value, comparing platform stock to physical shelf. Acceptable: ≥ 95% match. Mismatches reset `stock_confidence` per the protocol in Part 3.10.
3. **GST output match.** Sample 10 invoices from the parallel-run period; verify HSN, GST rate, and tax amount on platform-generated invoices match what InfoSHOPPE would have produced for the same transaction. Acceptable: 100% (any mismatch is a tax compliance risk and is fixed before the gate passes).

If the gate fails, the wizard branches to remediation (typically a 30–60 minute call with the onboarding specialist, with the platform highlighting the specific mismatched accounts/items). The store does not exit `parallel_run_mode` until the gate passes.

The gate is an explicit Fowler "earn retirement" mechanism — InfoSHOPPE is retired (= the dual-entry burden is lifted) only after the new system has earned the right.

#### 4.9.4 Legacy Mimic — InfoSHOPPE-format exports

For as long as the store's accountant or tax consultant requires it, the platform produces exports in the legacy software's expected shapes. These are read-only artifacts; the platform does not pretend to be the legacy system, only to produce the artifacts that downstream consumers (accountants, auditors) are accustomed to.

Initial mimic targets (priority order, by frequency of use observed in pilot stores):

| Legacy artifact | Format | Cadence | Consumer |
|---|---|---|---|
| Day-end Z report | InfoSHOPPE PDF layout | Daily | Owner / accountant |
| GSTR-1 working sheet | Tally XML or Excel | Monthly | Tax consultant |
| Stock summary | InfoSHOPPE Excel | Weekly | Owner |
| Day book | InfoSHOPPE PDF | On demand | Accountant |
| Sales register | Tally Excel | Monthly | Tax consultant |

Each mimic is implemented as a transformation from the platform's canonical data to the target shape. Transformations live in `bridge/mimics/<format_name>.py` and are versioned. When the legacy software updates its format (rare for mature tools like InfoSHOPPE, but it happens for Tally), the mimic is updated and the date of the format change is logged.

**Risk explicitly accepted (R-24):** Legacy mimics drift over time as new platform features create data the legacy format cannot represent. Drift is monitored — if a transformation has to drop or fudge fields, that is logged and surfaced to the consumer. The platform never silently misrepresents data to mimic legacy.

**The mimic is retired per consumer.** When a store's accountant says "stop sending me InfoSHOPPE Z reports, the platform's report is fine," that consumer is opted out. The platform does not lobby for opt-out; the accountant decides when they're ready.

#### 4.9.5 Rollback path

Within 30 days of onboarding, the owner can elect to roll back. The rollback procedure:

1. **Pause new app orders** (existing orders complete normally).
2. **Export all platform data** — every order, every invoice, every stock movement, every customer — in InfoSHOPPE-importable format.
3. **Provide reconciliation report** showing the delta between Day 0 (migration start) and rollback day.
4. **The owner's legacy data is preserved.** The wizard never overwrote InfoSHOPPE; it only read from it. The owner re-enters the delta into InfoSHOPPE manually (or with a CSV import the platform provides).
5. **Tenant termination** per Part 24.6, with the data export window extended to 90 days for rollback cases.

Rollback is rare in practice if onboarding is good, but its existence changes the perceived risk of trying the platform — which materially affects sales conversion. R-01 (4-hour onboarding) becomes much less scary when "and you can roll back" is part of the pitch.

After 30 days, rollback is no longer a wizard-driven flow but a custom support engagement. The platform commits to honoring it; the timeline becomes weeks rather than hours.

#### 4.9.6 Hardware compatibility pre-flight

Hardware integration failure (R-22) is the highest-likelihood operational risk in Phase 1. Wasted onboarding sessions where the printer driver, scale protocol, or scanner format turns out to be incompatible are demoralizing and produce false negatives in the migration thesis.

The platform addresses this with a **pre-flight check** that runs *before* the wizard starts:

```
Pre-flight (5 min, runs at the store, before wizard Act 1):
  ✓ Connect to thermal printer (test print "Hello, Krishna Supermarket")
  ✓ Connect to barcode scanner (scan any barcode, confirm decoded)
  ✓ Connect to networked weighing scale (place known-weight item, confirm reading)
  ✓ Verify cash drawer trigger (printer firing kicks open the drawer)
  ✓ Verify network: stable connection to platform API for 60 seconds
  ✓ Verify printer paper width (58mm vs 80mm) and configure bill template

If any check fails:
  - Specific remediation page (driver download, cable check, firmware update)
  - Onboarding specialist can be called from the same screen
  - Wizard refuses to start if any check is unresolved
```

This is implemented in the POSNext fork (Part 5) since the hardware drivers live there. The result is persisted as `tenant.hardware_profile` and reused on every subsequent device pairing.

The pre-flight is also re-run automatically when any hardware is replaced (firmware tells us a new device serial is connected → re-run the relevant check).

#### 4.9.7 The transitional architecture as code

Concretely, Part 4.9 adds these components:

| Component | Owner | Lives in |
|---|---|---|
| Parallel-run flag and daily reconciliation report | Bridge | `bridge/parallel_run/` |
| Reconciliation gate (TB / stock / GST checks) | Bridge | `bridge/reconciliation/` |
| InfoSHOPPE / Marg / Tally mimic transforms | Bridge | `bridge/mimics/` |
| Rollback orchestrator | Tenant Provisioning Service | `provisioning/rollback/` |
| Hardware pre-flight | POSNext fork | `posnext/preflight/` |

These are part of the v1 build plan (Part 23 updated accordingly) and are decommissioned per-tenant when no longer needed (mimics) or are permanent (parallel-run, gate, rollback, pre-flight).

#### 4.9.8 What this section deliberately does NOT do

A few legacy-displacement patterns are out of scope for v1, deliberately:

- **No automated read-back from InfoSHOPPE.** Building integrations to read InfoSHOPPE's database (or scrape its reports) is brittle, version-specific, and creates a coupling that is hard to remove. Manual dual-entry during parallel run is the lower-risk choice. If a chain customer demands automated read-back later, that becomes a paid integration project.
- **No "Event Interception" of POS events.** The platform's POSNext fork is not subordinate to InfoSHOPPE. Walk-in transactions go to one system or the other, not both. This means Fowler's Event Interception pattern doesn't apply directly; what we have instead is end-of-day reconciliation, which is coarser but operationally sane.
- **No "Critical Aggregator" implementation in v1.** That pattern is for the case where multiple legacy systems must be combined to produce a unified view. For our pilot stores, there's typically one legacy system per store, so the pattern doesn't earn its complexity yet. Revisit when a chain has stores on different legacy stacks.

---

## Part 5 — The POSNext Fork

### 5.1 Why a fork, not the stock POS

The Architecture Document originally implied that ERPNext's built-in POS would be sufficient as the in-store billing application. After analyzing the legacy software that target supermarkets actually use today (the InfoSHOPPE 8i family, Marg ERP, Tally with retail add-ons), this assumption is wrong.

Three distinct kinds of friction make ERPNext's stock POS a non-starter for Indian supermarkets:

The first is **input speed friction**. ERPNext's built-in POS is a web UI optimized for clicks. A Kerala supermarket cashier processes 200–400 transactions a day with their hands resting on the keyboard, never the mouse. Every workflow — adding items, applying a discount, voiding a line, switching payment mode, finalizing the bill, printing — must be a single keystroke. Stock ERPNext POS requires multiple clicks for most of these. Across 300 transactions a day, the difference compounds into hours.

The second is **integration friction**. Real supermarkets have hardware: barcode scanners that emit price-embedded barcodes for produce (EAN-13 prefix 20–29 with weight and price encoded inline), networked weighing scales at deli counters that publish current per-kg prices over LAN, label printers for repacked items, cash drawer relays connected to bill finalization, and customer-facing displays. Stock ERPNext POS does not handle price-embedded barcode parsing natively, has no scale-integration hooks, and has limited cash drawer support. A fork can wire all of this in cleanly.

The third is **workflow friction**. Indian supermarkets have specific operational patterns that don't exist in ERPNext POS as designed: khata (running credit) for regular customers tracked at the bill level rather than as a separate account flow; suspended bills where a customer leaves to fetch a forgotten item and the cashier serves three more customers before resuming the original; loose-item billing where weight is captured at the counter and the per-kg rate is pulled from a daily-pricing table; multilingual item search where the cashier types Malayalam or English interchangeably and finds the right SKU. ERPNext POS supports none of these as first-class flows.

The combined cost of these frictions is not "slightly slower POS." It is an unusable product for the target market. Any Kerala supermarket asked to switch from InfoSHOPPE to stock ERPNext POS will refuse, regardless of how good the rest of the platform is.

### 5.2 The decision

Fork **POSNext** (Frappe's separate POS application, designed for retail and built on the Frappe framework) and customize it heavily for Indian supermarkets. POSNext is a better starting point than stock ERPNext POS because it already has retail-specific structure: barcode-first scanning, faster item lookup, offline-first design, and split-payment handling. The fork inherits these and adds the Indian-supermarket-specific surface listed above.

This decision is recorded as **ADR-019** in Appendix B.

### 5.3 What the fork inherits from POSNext

POSNext provides the foundation and is not rebuilt. Its native capabilities — barcode-first item lookup, fast cart manipulation, split payment across cash, card, UPI, and wallet, integration with Frappe's authentication and role permissions, basic offline support, native printing through Frappe's print formats — all carry forward unchanged.

The relationship to ERPNext is also unchanged. POSNext writes Sales Invoices to the underlying ERPNext instance through the standard Frappe APIs. Stock decrements happen via ERPNext's perpetual inventory. GST is computed via India Compliance. The custom Frappe app `connector_app` (Part 6) sees these Sales Invoices via its event hooks and propagates them to the Bridge as it does today.

The fork is purely additive — it changes the cashier-facing UX without changing the data model below.

### 5.4 What the fork adds

Eight major additions distinguish the Quickmart POSNext fork from upstream POSNext.

**Keyboard-first action layer.** Every cashier action gets a single-key shortcut. The defaults match InfoSHOPPE muscle memory wherever sensible — F1 for help, F2 for new bill, F3 for customer search, F4 for discount, F5 for finalize, F9 for void line, F10 for suspend bill, F11 for resume suspended, F12 for print last bill. The mapping is configurable per tenant because some stores have decade-old conventions they want preserved. Numeric keypad shortcuts handle quantity entry without moving the right hand. Mouse usage during a normal transaction is zero.

**Price-embedded barcode parsing.** When a barcode beginning with the GS1 in-store-reserved range (typically prefix 20–29 in EAN-13) is scanned, the fork parses the embedded fields inline rather than failing the lookup. The encoding varies by store — some encode item code plus weight, others encode item code plus price, others encode price-times-100 — so parsing rules are configurable per tenant. The parsed values populate the cart line directly, with the per-kg rate validated against the current price master. This is the produce-counter and deli-counter pattern from the supermarket retail patterns research.

**Networked weighing scale integration.** The fork supports two scale-integration modes. In direct mode, the cashier weighs the item on a scale connected to the POS terminal via serial or USB and presses a hotkey to capture the weight; the fork pulls the weight from the scale driver. In networked mode (CAS, Essae, and similar brands that expose a small HTTP server on the LAN), the fork polls the scale's API and reads the most recent weight. Either way the cashier flow is identical: scan or select item, weigh, hit hotkey, line populated.

**Khata / credit-customer billing.** Regular customers who buy on running credit are linked to a Customer record with a credit limit. The cashier triggers credit billing via a single hotkey and a phone-number lookup. The bill is finalized as a Sales Invoice with payment method "Credit" and the customer's outstanding balance updates atomically. Credit limits are enforced at billing time — exceeding the limit requires manager override (a separate hotkey plus PIN). The credit ledger is visible to both the cashier (during billing) and the owner (in the operator dashboard, Part 15).

**Suspended bill management.** A bill in progress can be suspended (hotkey F10) without losing state. The cashier serves the next customer and can resume the suspended bill at any time (F11) by selecting from a list of active suspensions. Suspended bills persist to local storage during the session and synchronize to the server when finalized. Stale suspensions (older than 24 hours) are auto-cleared.

**Offline-first operation hardened for Indian conditions.** POSNext's native offline support assumes brief network blips. The fork extends this to handle multi-hour outages. All item master, customer master, and pricing data is cached locally. New transactions during an outage are queued in local storage, signed with a deterministic offline transaction ID (UUIDv7 generated locally), and replayed in order when connectivity returns. Conflict resolution semantics — which v3.0 left as one sentence — are spelled out below because the operational consequences are real.

**Conflict resolution rules and cashier UX:**

When the POS reconnects after an offline period and replays queued transactions, the server may reject a transaction. The defined cases:

| Server response | Cause | What the cashier sees |
|---|---|---|
| 200 OK | Transaction applied normally | No notification (silent success) |
| 200 OK with `partial_apply` flag | Transaction applied but stock decrement failed for ≥1 line (item shows 5 in stock locally, server has 0) | Banner: "Bill #1234 saved, but stock for [item] is now flagged for cycle count. Please count [item] before next sale." Stock confidence for that item drops per Part 3.10. |
| 409 Conflict (`stock_oversold`) | Cumulative offline sales exceeded available stock; the system can't safely back-date all of them | Banner: "Bill #1234 was billed offline at 2:30 PM. Stock records show only 3 units were actually available, but 5 were sold offline. We've recorded what we can; please run cycle count for [items] today." The bill is NOT voided — the customer already received the goods. The discrepancy goes to a Reconciliation Required queue in the operator dashboard. |
| 422 Unprocessable (`item_discontinued`) | Item was discontinued centrally during the offline window | Banner: "Bill #1234 included [item] which was discontinued. The bill is preserved as-is for your records but the item won't appear on subsequent restock orders." |
| 401 Unauthorized | API token rotated during offline window; tokens out of date | POS auto-refreshes token; if refresh fails, cashier prompted to re-login. Buffered transactions remain queued. |

**Critical principle: the cashier's bill is never silently rejected.** A transaction that completed at the counter — customer paid, customer left with goods — must always be preserved server-side, even if the stock numbers are wrong. The reconciliation surface in the operator dashboard handles the discrepancy after the fact. Telling a cashier "your bill from 2 hours ago is rejected" produces an unrecoverable customer-experience failure; we never do this.

**Reconciliation Required queue:** every partial-apply or stock-oversold case lands here. The owner sees, per item, the count of times this happened, and is prompted to run cycle count. After cycle count, stock confidence resets per Part 3.10 and the queue clears.

**Token expiry during offline.** API tokens expire every 90 days. If the POS is offline at the moment of expiry (rare but possible — vacation, store closure, ISP outage), reconnect produces 401 on every queued transaction. The fork detects this case and surfaces a "Re-authenticate to upload offline transactions" prompt with the manager's PIN — buffered transactions are not lost.

**Multilingual quick search.** The item search bar accepts English, Malayalam, and Hindi item names interchangeably and returns matching products with typo tolerance. The catalog's multilingual fields (canonical_name_ml, canonical_name_hi, colloquial_names_*) added per Part 27 (Magic List) feed the search index. A cashier can type "atta" and get all atta SKUs across brands; type "ആട്ട" (Malayalam) and get the same results. Search is local — no network round-trip during billing.

**Kerala-specific bill print template.** The bill print format follows the conventions Kerala customers and accountants expect: shop header with GSTIN and FSSAI license, itemized lines with HSN codes, GST breakdown by tax rate (CGST/SGST/IGST), MRP-vs-actual-price column when there's a discount, footer with thanks-message and any FSSAI mandatory disclosures. The template is a Frappe print format and editable per tenant via the operator dashboard. The fork ships sensible defaults; tenants customize as needed.

### 5.5 What the fork explicitly does NOT add

To keep the fork maintainable and the divergence from upstream POSNext bounded, several things are out of scope.

The fork does not change the underlying data model — still standard ERPNext Sales Invoice, Item, Customer, etc. No custom doctypes for transactions.

The fork does not handle reporting. All reports (the dashboard from Part 15) are operator-dashboard concerns, not POS concerns.

The fork does not handle inventory operations beyond billing. Stock receipts, transfers, damages, and purchase entries happen in the operator dashboard (Part 15), not in the POS. The cashier is not a stock manager.

The fork does not implement any customer-facing storefront features. The customer app, picker app, rider app, and operator dashboard are entirely separate codebases.

The fork does not handle accounting beyond what ERPNext does natively for POS transactions. Cash denomination capture at day-end is a POS feature; everything else is ERPNext.

### 5.6 Hardware integration via the `store-edge-service`

v3.0 specified hardware drivers in two places — the POS (Part 5.6) and the Picker App (Part 14.4.6). That duplication produces drivers that diverge over time: the CAS DS-415 works in one app, fails in the other, debugging takes days. v4.0 eliminates the duplication via a small dedicated service.

**`store-edge-service`** is a tiny Node.js service (~3 MB Docker image) that runs on a Raspberry Pi 4 or any always-on Linux box on the in-store LAN. It is the single integration point for all in-store hardware:

- USB/Bluetooth barcode scanners (HID input — passes through, no driver needed for these; the service exposes a `/scanner/listen` WebSocket for apps that want raw scan events)
- Networked weighing scales (CAS CL-5000 series, GP-7100, Essae DS-415, Avery Berkel) — service polls each configured scale's brand-specific endpoint and exposes a normalized `/scales/:scale_id/current` HTTP endpoint plus a WS push channel
- Bill printers (ESC/POS-compatible thermal printers) — service exposes `/printers/:printer_id/print` accepting a structured bill payload, handles drawer kick, paper width detection
- Label printers (TSC, Zebra, Argox) — service exposes `/labels/:printer_id/print` with template-rendering
- Customer-facing displays — service mirrors current bill state to a configured second-display browser

Both the POS (running on the cashier counter PC) and the Picker App (running on a tablet) consume `store-edge-service` over the LAN via the same HTTP/WS contract. Adding a new scale brand means updating one service, not two apps.

**Deployment.** `store-edge-service` is deployed as part of hardware pre-flight (Part 4.9.6). The platform ships a pre-imaged Raspberry Pi SD card or a single shell script that installs the service on any Linux box the store already has. The service auto-discovers scales/printers via mDNS where supported and falls back to a config wizard.

**Failure mode.** If `store-edge-service` is down, the POS falls back to manual entry (cashier types weight; cashier types barcode digits) and prints fail with a clear error. The POS does not block on `store-edge-service` health — it degrades. The Picker App falls back to manual weight entry too.

**Network constraint.** `store-edge-service` listens only on the in-store LAN (RFC1918 ranges); it is not exposed to the public internet. mTLS between POS/Picker App and `store-edge-service` is configured at deploy time via a per-store CA generated by the Tenant Provisioning Service (Part 21.9).

See ADR-034 for the architectural rationale.

### 5.7 Deployment model

The POSNext fork is a Frappe app, like `connector_app`. It is installed on every tenant ERPNext site at provisioning time (Part 4.4). The same site hosts ERPNext, India Compliance, `connector_app`, and the POSNext fork. There is no separate deployment topology; the fork inherits the Stage 1 / Stage 2 / Stage 3 multi-tenant deployment described in Part 4.2.

Updates to the fork are rolled out per the same upgrade cadence as `connector_app` (Part 6.10): semantic versioning, batched rollout, staging-first validation. Because the POS is the most cashier-visible part of the platform, fork updates are extra cautious — staging is run for two full weeks before production rollout, and rollouts are staged 5% / 25% / 100% over a week with active monitoring.

### 5.8 Relationship to the rest of the platform

The POS is the in-store billing surface. It does not interact with the customer app, the picker app, or the rider app. Customer-app orders flow through the Storefront API and the Bridge to ERPNext directly; they never pass through the POS.

However, the picker app and the POS share a common ancestor: both eventually create Sales Invoices in ERPNext. A bill scanned at the cashier counter and a bill picked-and-packed for app delivery are the same DocType. They differ only in the `is_pos` flag, the `pos_profile` field, and the `customer` field (walk-in customer vs registered app user).

The operator dashboard (Part 15) reads from the same ERPNext instance the POS writes to. A counter-wise sales report in the dashboard pulls Sales Invoice records the POS created earlier in the day. There is no separate POS database.

### 5.9 Build phasing

POSNext fork is a Phase 1 critical path item. The Build Plan in Part 23 places it explicitly: weeks 5–14 of Phase 1, alongside the connector_app and Bridge work, with the foundational slice gated on the POS being usable for at least one walk-in transaction end-to-end.

The reason it cannot be deferred is operational. The first stores onboarded use the platform's POS for daily walk-in billing from day one. They will not switch from InfoSHOPPE if the replacement POS is friction-laden — the migrator wedge depends on the POS being demonstrably faster than what they're replacing. A working POS in Phase 1 is what makes the first three stores possible.

A minimum-viable POS for Phase 1 includes: keyboard-first action layer (the F-key shortcuts), price-embedded barcode parsing, basic offline support, multilingual item search, the Kerala bill print template, and one validated weighing-scale integration. The full surface (khata, suspended bills, advanced offline conflict resolution, all hardware integrations) ships across Phases 2 and 3.

### 5.10 Testing strategy specific to the POS

POS testing has three layers.

The first is **unit and integration tests** of the fork's custom Python and JavaScript code, run in CI per the existing connector_app test pattern (Part 6.11).

The second is **scripted human testing** — a list of ~50 cashier scenarios (normal sale, item void, bill suspension, scale-weighed item, price-embedded barcode, credit customer, partial payment with cash + UPI, discount application, return, etc.) executed manually before each release. The scripts live in the test plan and produce a checklist.

The third is **shadow-mode parallel running**. For at least one pilot store, the new POSNext fork is run alongside their existing software for two weeks before cutover. Each transaction is billed on both systems; receipts are compared; discrepancies are investigated before the store cuts over. This is a high-effort process used only for the first 2-3 pilot stores; subsequent stores rely on the validated fork plus the standard release process.

### 5.11 Risk register additions

Part 25 (Risk Register) gets two additions specific to the fork: the risk that the fork drifts too far from upstream POSNext to merge improvements (mitigated by minimizing modifications to upstream files and isolating customizations to clearly separated modules), and the risk that hardware integration breaks on a specific store's setup (mitigated by the supported-hardware list and the Phase 1 pilot's exposure to real hardware).

## Part 6 — The Custom Frappe App (`connector_app`)

### 6.1 Purpose and scope

`connector_app` is a Frappe app installed on every tenant's ERPNext instance. It provides:

1. **Event capture:** Hooks into ERPNext's document events (Sales Invoice submitted, stock changed, item updated) and forwards them to the Bridge.
2. **Atomic write APIs:** Whitelisted Python methods that perform multi-document operations atomically (e.g., create Sales Order + Customer + reservation in one transaction).
3. **Bulk read APIs:** Optimized methods for catalog and stock sync that the Bridge invokes periodically.
4. **Custom DocTypes:** Configuration storage and audit logging for platform-specific concerns.
5. **Custom fields on standard DocTypes:** Adds platform IDs and visibility flags.

It is **the most important custom code on the ERPNext side**. It is versioned, tested, and deployed as a real product, not a script.

### 6.2 Repository structure

```
connector_app/
├── connector_app/
│   ├── __init__.py            # version
│   ├── hooks.py               # event subscriptions, app metadata
│   ├── api.py                 # whitelisted RPC endpoints
│   ├── events/
│   │   ├── sales_invoice.py
│   │   ├── stock_ledger_entry.py
│   │   ├── item.py
│   │   └── ...
│   ├── doctype/
│   │   ├── platform_connector_settings/
│   │   ├── platform_sync_log/
│   │   └── platform_order_map/
│   ├── fixtures/
│   │   └── custom_field.json   # custom fields on standard doctypes
│   ├── patches/                # version migration scripts
│   └── utils/
│       ├── http_client.py      # Bridge HTTP client with retry
│       ├── queue.py            # Outbound event queue
│       └── idempotency.py
├── setup.py
├── requirements.txt
├── tests/
└── README.md
```

### 6.3 Event hooks (`hooks.py`) — strictly enqueue-only

**Architectural rule, non-negotiable:** event hooks NEVER make outbound HTTP calls. They write a row to a local Frappe DocType (`Platform Outbound Event`) inside the same transaction as the original document submit, and a separate cron-driven flush worker drains the queue to the Bridge. This is what protects the cashier's POS from a Bridge outage — saving a Sales Invoice cannot fail because the platform is having a bad day.

```python
# connector_app/hooks.py

app_name = "connector_app"
app_title = "Quickmart Connector"
app_publisher = "Quickmart"
app_description = "Connects ERPNext to the Quickmart platform"
app_email = "engineering@quickmart.example"
app_license = "Proprietary"

# Document events — every handler is a thin enqueuer
doc_events = {
    "Sales Invoice": {
        "on_submit": "connector_app.events.sales_invoice.enqueue_on_submit",
        "on_cancel": "connector_app.events.sales_invoice.enqueue_on_cancel",
    },
    "Sales Order": {
        "on_submit": "connector_app.events.sales_order.enqueue_on_submit",
        "on_cancel": "connector_app.events.sales_order.enqueue_on_cancel",
        "on_update_after_submit": "connector_app.events.sales_order.enqueue_on_update",
    },
    "Stock Ledger Entry": {
        "on_submit": "connector_app.events.stock_ledger_entry.enqueue_on_submit",
    },
    "Item": {
        "on_update": "connector_app.events.item.enqueue_on_update",
        "after_insert": "connector_app.events.item.enqueue_on_insert",
    },
    "Item Price": {
        "on_update": "connector_app.events.item_price.enqueue_on_update",
    },
    "Customer": {
        "after_insert": "connector_app.events.customer.enqueue_on_insert",
        "on_update": "connector_app.events.customer.enqueue_on_update",
    },
    "Delivery Note": {
        "on_submit": "connector_app.events.delivery_note.enqueue_on_submit",
    },
}

# Scheduler tasks — these are the workers that actually talk to the Bridge
scheduler_events = {
    "cron": {
        "*/1 * * * *": [
            "connector_app.workers.outbound_flush.flush_pending_events",
        ],
        "*/5 * * * *": [
            "connector_app.workers.outbound_flush.retry_failed_events",
        ],
        "0 * * * *": [
            "connector_app.tasks.hourly_snapshot",
        ],
    }
}

# Fixtures (custom fields)
fixtures = ["Custom Field"]
```

The reference enqueuer:

```python
# connector_app/events/sales_invoice.py
import frappe
from connector_app.utils.idempotency import generate_event_id

def enqueue_on_submit(doc, method=None):
    """Called inline during Sales Invoice submit. Must be fast and never raise."""
    try:
        frappe.get_doc({
            "doctype": "Platform Outbound Event",
            "event_id": generate_event_id(),                   # UUID v7
            "event_type": "sales_invoice.submitted",
            "tenant_id": frappe.db.get_single_value(
                "Platform Connector Settings", "tenant_id"
            ),
            "reference_doctype": "Sales Invoice",
            "reference_name": doc.name,
            "payload": frappe.as_json(_build_payload(doc)),
            "status": "pending",
            "occurred_at": frappe.utils.now_datetime(),
            "schema_version": "1.0",
        }).insert(ignore_permissions=True)
    except Exception as e:
        # The hook MUST NOT propagate exceptions to the parent transaction.
        # The original Sales Invoice save must succeed even if the connector
        # cannot enqueue. Log and move on; reconciliation worker (Part 7.6)
        # will catch any sync gap.
        frappe.log_error(
            title="connector_app enqueue failure",
            message=f"Sales Invoice {doc.name}: {e}",
        )
```

**`Platform Outbound Event` DocType:**

```
Platform Outbound Event
├── event_id: Data (unique)            # UUIDv7, generated locally
├── event_type: Data                    # e.g., "sales_invoice.submitted"
├── tenant_id: Data
├── reference_doctype: Data
├── reference_name: Data
├── payload: Long Text (JSON)
├── status: Select [pending, sending, sent, failed, dead]
├── occurred_at: Datetime (indexed)
├── attempt_count: Int (default 0)
├── last_attempt_at: Datetime
├── last_error: Long Text
├── next_retry_at: Datetime
├── schema_version: Data
```

**Flush worker semantics:**

- Picks up `status='pending'` rows, oldest first, in batches of 100.
- POSTs to Bridge `/v1/events/inbound` with the payload from Part 7.1b.
- On 2xx response: `status='sent'`.
- On 4xx response (other than 409 already-processed): `status='dead'` with error logged. P3 alert.
- On 5xx or network error: `status='failed'`, `attempt_count++`, `next_retry_at` set per exponential backoff (1m, 5m, 30m, 2h, 12h capped). After 10 attempts: `status='dead'`.
- 409 (already processed) is treated as success — Bridge dedup based on `event_id` worked correctly.

**Manual replay tooling:** the Frappe Desk shows the `Platform Outbound Event` list view. A platform staff user can filter `status='dead'`, inspect, and click "Retry" to reset the row to `pending`. This is the manual recovery path for the 0.01% of cases where automatic retry doesn't drain.

### 6.4 Platform Connector Settings (DocType)

A single-instance DocType per ERPNext site holding integration configuration.

```
Platform Connector Settings (Single)
├── platform_endpoint_url: Data       # e.g., https://bridge.qm.internal
├── platform_api_key: Password         # Bridge → ERPNext key (Bridge auths to ERPNext using ERPNext's standard API key/secret)
├── platform_api_secret: Password
├── erpnext_to_platform_token: Password # ERPNext → Bridge auth token (HMAC key)
├── tenant_id: Data                    # Quickmart tenant ID assigned at provisioning
├── sync_enabled: Check                # Master switch
├── sync_items: Check
├── sync_stock: Check
├── sync_orders: Check
├── push_events_enabled: Check
├── last_full_sync_at: Datetime
├── last_event_pushed_at: Datetime
├── debug_mode: Check                  # Verbose logging
└── max_event_retries: Int (default 5)
```

This DocType is created at provisioning time and edited rarely. It is read by every event hook.

### 6.5 Sync Log (DocType)

```
Platform Sync Log
├── direction: Select [Inbound, Outbound]
├── event_type: Data                   # e.g., "stock_change"
├── reference_doctype: Data
├── reference_name: Data
├── payload: Long Text (JSON)
├── status: Select [Pending, Sent, Failed, Retrying]
├── attempt_count: Int
├── error: Long Text
├── timestamp: Datetime (indexed)
```

Retained for 30 days, then auto-purged. Used for debugging sync issues.

### 6.6 Order Mapping (DocType)

```
Platform Order Map
├── platform_order_id: Data (unique, indexed)
├── erp_sales_order: Link → Sales Order
├── erp_sales_invoice: Link → Sales Invoice
├── erp_delivery_note: Link → Delivery Note
├── erp_customer: Link → Customer
├── platform_user_id: Data
├── created_at: Datetime
└── status: Select [Open, Closed, Cancelled]
```

The lookup table for idempotency. Before creating any document for a platform order, `connector_app` checks this table.

### 6.7 Custom fields on existing DocTypes

Loaded via `fixtures/custom_field.json`:

| DocType | Field name | Type | Purpose |
|---|---|---|---|
| `Sales Order` | `platform_order_id` | Data (indexed) | External ID for idempotency |
| `Sales Invoice` | `platform_order_id` | Data (indexed) | Same |
| `Delivery Note` | `platform_order_id` | Data (indexed) | Same |
| `Customer` | `platform_user_id` | Data (indexed) | Cross-tenant customer linkage |
| `Item` | `is_app_visible` | Check (default 1) | Hide item from app while keeping in POS |
| `Item` | `platform_master_id` | Data | Link to MasterProduct |
| `Item` | `app_image_override` | Attach | Use this image instead of master's |

### 6.8 Outbound event flow

When a document event fires (e.g., Sales Invoice submitted), the hook does **not** synchronously call the Bridge. Synchronous calls would block the user's POS.

Instead:

```python
# connector_app/events/sales_invoice.py

import frappe
from connector_app.utils.queue import enqueue_event

def on_submit(doc, method=None):
    settings = frappe.get_single("Platform Connector Settings")
    if not settings.sync_enabled or not settings.push_events_enabled:
        return

    payload = {
        "tenant_id": settings.tenant_id,
        "event_type": "sales_invoice.submitted",
        "occurred_at": frappe.utils.now_datetime().isoformat(),
        "data": {
            "name": doc.name,
            "platform_order_id": doc.get("platform_order_id"),
            "customer": doc.customer,
            "grand_total": float(doc.grand_total),
            "items": [
                {
                    "item_code": item.item_code,
                    "qty": float(item.qty),
                    "rate": float(item.rate),
                    "amount": float(item.amount),
                }
                for item in doc.items
            ],
            "is_pos": bool(doc.is_pos),
        }
    }
    enqueue_event(payload)
```

`enqueue_event` writes to a Redis stream local to the ERPNext server. A separate background worker (`flush_pending_events`, scheduled every 5 minutes) drains the stream and POSTs batches to the Bridge. Events that fail to deliver are retried with exponential backoff.

For latency-critical events (stock changes for hot items), an async direct push is also fired:

```python
# connector_app/utils/queue.py

import requests
from requests.adapters import HTTPAdapter, Retry

session = requests.Session()
session.mount('https://', HTTPAdapter(max_retries=Retry(
    total=3,
    backoff_factor=0.5,
    status_forcelist=[502, 503, 504],
)))

def push_immediate(payload):
    """Best-effort immediate push. Falls back to queue if it fails."""
    settings = frappe.get_single("Platform Connector Settings")
    try:
        session.post(
            f"{settings.platform_endpoint_url}/v1/events",
            json=payload,
            headers={
                "Authorization": f"Bearer {settings.get_password('erpnext_to_platform_token')}",
                "X-Tenant-ID": settings.tenant_id,
            },
            timeout=2.0,
        )
    except Exception as e:
        # Silently fall back to queue
        enqueue_event(payload, source="failed_immediate")
```

### 6.9 Whitelisted RPC API

The Bridge calls these Python functions via `/api/method/connector_app.api.<function_name>`. All require authentication.

```python
# connector_app/api.py
import frappe
from frappe import _

@frappe.whitelist()
def create_app_order(payload):
    """
    Atomically creates Customer (if new) + Sales Order for a platform order.

    Idempotent via platform_order_id.

    Input:
      payload: {
        platform_order_id: str,
        platform_user_id: str,
        customer_name: str,
        customer_phone: str,
        delivery_address: { ... },
        items: [{ item_code, qty, rate }],
        order_total: float,
        payment_method: str,
        payment_reference: str,    # Razorpay payment_id
      }

    Output:
      {
        sales_order: str,        # ERPNext SO name
        customer: str,           # ERPNext customer name
        already_existed: bool,   # True if idempotency hit
      }

    Raises:
      ValidationError if payload is invalid.
      OutOfStockError if any item is out of stock at time of call.
    """
    # 1. Idempotency check
    existing = frappe.db.get_value(
        "Platform Order Map", {"platform_order_id": payload["platform_order_id"]},
        ["erp_sales_order", "erp_customer"], as_dict=True
    )
    if existing:
        return {
            "sales_order": existing.erp_sales_order,
            "customer": existing.erp_customer,
            "already_existed": True
        }

    # 2. Find or create Customer
    customer = _find_or_create_customer(payload)

    # 3. Create Sales Order
    so = frappe.get_doc({
        "doctype": "Sales Order",
        "customer": customer,
        "platform_order_id": payload["platform_order_id"],
        "delivery_date": frappe.utils.add_days(frappe.utils.nowdate(), 0),
        "items": [
            {
                "item_code": item["item_code"],
                "qty": item["qty"],
                "rate": item["rate"],
            } for item in payload["items"]
        ],
        # ... other fields
    })
    so.insert()
    so.submit()

    # 4. Record in Order Map
    frappe.get_doc({
        "doctype": "Platform Order Map",
        "platform_order_id": payload["platform_order_id"],
        "erp_sales_order": so.name,
        "erp_customer": customer,
        "platform_user_id": payload["platform_user_id"],
        "status": "Open",
    }).insert()

    return {
        "sales_order": so.name,
        "customer": customer,
        "already_existed": False
    }


@frappe.whitelist()
def update_order_status(platform_order_id, new_status, metadata=None):
    """Updates the platform order status, advancing the linked ERPNext docs."""
    ...


@frappe.whitelist()
def get_stock_snapshot(item_codes, warehouse=None):
    """Bulk stock query. Returns { item_code: qty } for given items."""
    ...


@frappe.whitelist()
def bulk_get_items(modified_since=None, limit=500, offset=0):
    """Catalog sync. Returns paginated items modified after timestamp."""
    ...


@frappe.whitelist()
def create_substitution(platform_order_id, line_id, new_item_code, new_qty, new_rate):
    """Records a substitution decision in the Sales Order."""
    ...


@frappe.whitelist()
def finalize_order(platform_order_id, final_payment_amount, delivery_proof=None):
    """Creates Sales Invoice, Payment Entry, Delivery Note from the SO."""
    ...
```

All RPC methods return JSON-serializable dicts. Errors are raised as Frappe exceptions and translated by the framework into structured HTTP responses.

### 6.10 Versioning and migration

`connector_app` follows semantic versioning: `MAJOR.MINOR.PATCH`.

- **Patch:** Bug fixes. No payload changes. No DocType schema changes.
- **Minor:** New events / new RPC methods / new optional fields. Backward-compatible at the wire level.
- **Major:** Breaking changes. Requires Bridge update first.

**The shared-bench constraint (Stage 1):** because all sites on a single bench share the same code version, the staged-rollout-by-tenant pattern only works at Stage 2 (multi-bench) and beyond. At Stage 1, every `connector_app` upgrade affects all tenants on that bench simultaneously. The mitigations:

1. **Bridge version compatibility window.** The Bridge accepts inbound events at any of the last three minor versions. A `connector_app` minor bump can roll out without simultaneous Bridge release; a major bump requires Bridge to be on a compatible version BEFORE the bench upgrades.
2. **Staging dwell time scales with version delta.** Patch: 24-hour staging dwell. Minor: 7-day staging dwell. Major: 14-day staging dwell with synthetic load.
3. **Stage 2 graduation criterion:** at tenant 15, the platform splits to multi-bench, after which staged rollout becomes possible. This is in the Build Plan (Part 23).

Migrations between versions live in `patches/`:

```python
# patches/v0_2/add_substitution_field.py

def execute():
    """Adds custom field 'substitution_status' to Sales Order Item."""
    from frappe.custom.doctype.custom_field.custom_field import create_custom_field
    create_custom_field("Sales Order Item", {
        "fieldname": "substitution_status",
        "label": "Substitution Status",
        "fieldtype": "Select",
        "options": "\nProposed\nAccepted\nRejected",
    })
```

Patches are listed in `patches.txt` and run automatically during `bench migrate`. **Every patch must be idempotent** — runnable twice with no ill effect — because the Stage 1 upgrade runbook (Part 4.6) may re-run patches during partial-failure recovery. CI for `connector_app` includes a "run all patches twice in sequence" test that verifies idempotency.

**Custom DocType field renames are forbidden in minor versions.** A field rename is a major version change. The migration path for a rename is: minor 1 adds the new field and writes both, minor 2 deprecates reads of the old field, major 3 drops the old field.

### 6.11 Testing

`connector_app` has three test layers:

1. **Unit tests** (`tests/unit/`): Test pure functions (idempotency check, payload building) with mocked Frappe.
2. **Integration tests** (`tests/integration/`): Run against a real Frappe site with seeded data. Test end-to-end flows like "create order via RPC, verify Sales Order exists, verify event fires."
3. **Contract tests** (`tests/contract/`): Verify the JSON shape of outbound events matches what the Bridge expects.

CI runs all three on every PR.

---

## Part 7 — The Bridge Layer

### 7.1 Purpose

The Bridge is the **only path** between the Storefront API and any ERPNext instance. Its responsibilities:

1. **Tenant resolution.** Maps tenant IDs to ERPNext connection details.
2. **Read mirroring.** Maintains a fast, always-fresh copy of ERPNext data (items, prices, stock) in the platform's own DB.
3. **Write translation.** Converts platform domain operations (place order, cancel order, update item visibility) into ERPNext RPC calls.
4. **Event ingestion.** Receives events from `connector_app` and updates the platform's read mirror + triggers downstream actions (notifications, etc.).
5. **Failure isolation.** When a tenant's ERPNext is down, the Bridge fails gracefully without affecting other tenants.

### 7.1a Canonical integration patterns (added in v3.0)

v2.0 of this document mixed three integration patterns (synchronous RPC, async events, periodic polling) without saying which was canonical for which case. v3.0 picks one path per data direction:

| Direction | Pattern | When | Source of truth |
|---|---|---|---|
| Bridge → ERPNext (writes) | **Saga via Temporal** for any multi-step operation; single Frappe RPC for atomic single-doctype writes | Order placement, cancellation, refund, opening-balance setup | The Sales Order / Journal Entry once committed to ERPNext |
| ERPNext → Bridge (reads, hot path) | **Event-driven push** from `connector_app` (idempotent, with `event_id` keying) | Stock changes, price changes, item visibility flips | The mirror table, updated on event receipt |
| ERPNext → Bridge (reads, cold path / safety net) | **Polling reconciliation** at the cadence in 7.6 | Hourly catalog sync, daily stock-master sweep | Reconciles drift in the mirror |
| Storefront → Bridge | **Synchronous RPC** | All catalog reads, cart operations, checkout | The Bridge mirror (or, on miss, falls through to ERPNext via the Bridge) |
| `connector_app` → Bridge (events) | **Idempotent HTTP POST** with `event_id`, `tenant_id`, `event_type`, `payload`. The Bridge dedupes on `(tenant_id, event_id)` in the `inbound_event_log` table for 7 days | All ERPNext-side state changes | The Bridge mirror after dedup + apply |

The push path is the source of truth for read freshness; the polling path is a safety net to recover from missed events. When the two disagree (rare), the polling reconciliation wins because it is a full read; the resulting correction emits a `mirror_drift_detected` metric for monitoring.

#### 7.1b Idempotency contract for inbound events

Every event from `connector_app` to the Bridge MUST carry:

```json
{
  "event_id": "uuid",                  // unique per event, generated in connector_app
  "tenant_id": "uuid",
  "event_type": "stock_changed | price_changed | item_visibility | ...",
  "occurred_at": "iso-8601 utc timestamp",
  "payload": { ... },
  "schema_version": "1.0"
}
```

Bridge processing rules:

1. On receipt, write `inbound_event_log` row with status=`received` keyed on `(tenant_id, event_id)`. If the unique constraint fires, return 200 OK immediately — already processed.
2. Apply the event to the mirror within a transaction. On success, update `inbound_event_log.status = applied`. On failure, status = `failed` with retry counter.
3. Failed events retry up to 5 times with exponential backoff. After 5 failures, status = `dead` and a P3 alert fires for the on-call to investigate.
4. `connector_app` retries unacknowledged events up to 10 times then writes to its local `Sync Log` for manual replay.

This guarantees at-least-once delivery with exactly-once-effective application (because of dedup on `event_id`).

### 7.2 Tech stack

- **Language:** TypeScript (Node.js 20 LTS). The Bridge and the Storefront API share the same runtime to eliminate the dual-ecosystem cost called out in v3.0's review (separate dependency policies, separate CI lanes, separate observability shims, type-sharing friction). Pydantic-style runtime validation is provided by **Zod**. See ADR-030.
- **Web framework:** Fastify (lower overhead than Express; native JSON Schema validation).
- **Background workers:** BullMQ (Redis-backed). Sagas use a Postgres-backed state machine — see §7.7. Temporal is deferred to v2 per ADR-031.
- **Cache / queue:** Redis 7+
- **DB:** Postgres 15+ (the platform's primary DB; PostGIS extension)
- **HTTP client to ERPNext:** `undici` (Node's built-in fetch client, faster than `node-fetch`) with retry/circuit-breaker via a small custom wrapper.

**High availability — Bridge is no longer a SPOF.** The Bridge runs as a minimum of two stateless instances behind an internal load balancer (nginx or AWS ALB depending on hosting). Both instances share Postgres and Redis. Long-lived connections (WebSockets are not on the Bridge — they're on the Storefront API) are not a concern; HTTP request affinity is unnecessary because nothing in-process is request-scoped beyond the request itself.

A Bridge instance failure causes its in-flight requests to fail (the load balancer health-checks remove it within 5 seconds), but no other Bridge instance is affected. The Storefront API retries via its own Bridge client circuit breaker.

### 7.3 Service structure

```
services/bridge/
├── src/
│   ├── main.ts                # Fastify entrypoint
│   ├── config.ts
│   ├── tenant/
│   │   └── resolver.ts        # Tenant credential resolver (see §7.4)
│   ├── erpnext/
│   │   └── client.ts          # Per-tenant ERPNext HTTP client
│   ├── routes/
│   │   ├── events.ts          # Inbound from connector_app
│   │   ├── orders.ts          # From Storefront
│   │   ├── catalog.ts
│   │   └── admin.ts
│   ├── workers/
│   │   ├── catalog-sync.ts
│   │   ├── stock-sync.ts
│   │   ├── reconciliation.ts
│   │   └── snapshot.ts
│   ├── sagas/
│   │   ├── state-machine.ts   # Generic Postgres-backed state machine
│   │   ├── order-creation.ts  # Step definitions for order saga
│   │   └── refund.ts
│   ├── outbox/
│   │   └── publisher.ts       # Drains transactional outbox to events
│   ├── models/                # Zod schemas matching ERPNext doctypes
│   └── utils/
├── test/
└── package.json
```

### 7.4 Tenant resolution

The Bridge has a `TenantConfig` table in Postgres:

```sql
CREATE TABLE tenant_config (
  tenant_id UUID PRIMARY KEY REFERENCES tenant(id),
  site_slug TEXT UNIQUE NOT NULL,      -- e.g., "krishna-supermarket-perumbavoor", used for ERPNext site naming
  erpnext_url TEXT NOT NULL,           -- internal URL
  erpnext_api_key_encrypted TEXT NOT NULL,
  erpnext_api_secret_encrypted TEXT NOT NULL,
  encryption_key_version INT NOT NULL,    -- which KMS data key encrypted these
  status TEXT NOT NULL DEFAULT 'active', -- active | degraded | suspended
  region TEXT NOT NULL,                -- for sharding
  parallel_run_mode BOOLEAN NOT NULL DEFAULT true,
  parallel_run_started_at TIMESTAMP,
  parallel_run_expires_at TIMESTAMP,   -- usually started_at + 14 days
  reconciliation_gate_passed_at TIMESTAMP,
  rollback_window_expires_at TIMESTAMP, -- 30 days post-onboarding
  last_health_check_at TIMESTAMP,
  last_health_check_ok BOOLEAN,
  config_version BIGINT NOT NULL DEFAULT 1,  -- bumped on every UPDATE
  ...
);
```

Every Bridge operation receives `tenant_id` as input. The resolver loads the config, decrypts the API credentials, and returns a configured `ERPNextClient`.

**Cache architecture (replacing v3.0's process-local `lru_cache`):**

The v3.0 design used Python's `@lru_cache(maxsize=1024)` decorator with the comment "cache invalidates when a tenant's config changes via Redis pub/sub." That is incorrect — `lru_cache` has no pub/sub awareness, and across multiple worker processes each holds an independent cache. Cache staleness collides directly with the 90-day API key rotation policy in Part 21.4.

The v4.0 design:

1. **L1 — process-local LRU with bounded TTL.** Each Bridge instance holds a `Map<tenantId, {client, fetchedAt}>` with `maxSize=2048` and `ttlMs=60000` (1 minute). Reads check TTL on every get; expired entries are evicted lazily.
2. **L2 — Redis-backed shared cache.** Resolver checks L1; on miss/expired, checks Redis at key `tenant:config:<tenant_id>`; on Redis miss, reads Postgres and populates both. Redis TTL = 5 minutes.
3. **Invalidation — pub/sub on config change.** Whenever `tenant_config` is `UPDATE`d (by the Tenant Provisioning Service or admin tooling), a message is published to the `tenant.config.invalidated` Redis channel with `{tenantId, configVersion}`. Every Bridge instance subscribes to this channel at startup; on message receipt, it deletes the L1 entry and the L2 key.
4. **Version-stamped reads.** Every cached entry stores `configVersion`. If a saga starts with version N and the config changes mid-saga, the saga's next ERPNext call uses version N+1 — there is no "stale credentials in flight" window because credential fetches happen per-call, not per-saga. The cache only saves the round-trip to Postgres; it never holds operations.
5. **Failure mode.** If Redis is unreachable, L1 still works; resolver falls through to direct Postgres reads. The platform degrades gracefully.

Reference implementation:

```typescript
// services/bridge/src/tenant/resolver.ts

import { LRUCache } from 'lru-cache';
import type { Redis } from 'ioredis';
import { decryptCredential } from '../utils/kms';

interface CachedConfig {
  client: ERPNextClient;
  configVersion: bigint;
  fetchedAt: number;
}

export class TenantResolver {
  private readonly l1 = new LRUCache<string, CachedConfig>({
    max: 2048,
    ttl: 60_000, // 1 minute
  });

  constructor(
    private readonly db: Pool,
    private readonly redis: Redis,
  ) {
    // Subscribe to invalidations once at construction.
    const sub = redis.duplicate();
    sub.subscribe('tenant.config.invalidated');
    sub.on('message', (_, raw) => {
      const { tenantId } = JSON.parse(raw);
      this.l1.delete(tenantId);
      this.redis.del(`tenant:config:${tenantId}`);
    });
  }

  async getClient(tenantId: string): Promise<ERPNextClient> {
    const l1Hit = this.l1.get(tenantId);
    if (l1Hit) return l1Hit.client;

    const l2Raw = await this.redis.get(`tenant:config:${tenantId}`);
    if (l2Raw) {
      const cfg = JSON.parse(l2Raw);
      const client = await this.buildClient(cfg);
      this.l1.set(tenantId, {
        client,
        configVersion: BigInt(cfg.config_version),
        fetchedAt: Date.now(),
      });
      return client;
    }

    const cfg = await this.fetchFromDb(tenantId);
    if (!cfg) throw new TenantNotFoundError(tenantId);

    await this.redis.set(
      `tenant:config:${tenantId}`,
      JSON.stringify(cfg),
      'EX', 300, // 5 minutes
    );
    const client = await this.buildClient(cfg);
    this.l1.set(tenantId, {
      client,
      configVersion: BigInt(cfg.config_version),
      fetchedAt: Date.now(),
    });
    return client;
  }

  private async fetchFromDb(tenantId: string) {
    const row = await this.db.query(
      `SELECT * FROM tenant_config WHERE tenant_id = $1 AND status != 'suspended'`,
      [tenantId],
    );
    return row.rows[0] ?? null;
  }

  private async buildClient(cfg: any): Promise<ERPNextClient> {
    return new ERPNextClient({
      baseUrl: cfg.erpnext_url,
      apiKey: await decryptCredential(cfg.erpnext_api_key_encrypted, cfg.encryption_key_version),
      apiSecret: await decryptCredential(cfg.erpnext_api_secret_encrypted, cfg.encryption_key_version),
      tenantId: cfg.tenant_id,
    });
  }
}
```

### 7.5 The ERPNext client

Wraps `undici` with:

- **Authentication:** Frappe's `Authorization: token <key>:<secret>` header.
- **Retry:** 3 attempts with exponential backoff for 5xx responses.
- **Circuit breaker:** After 5 consecutive failures, the client opens for 60 seconds (refuses calls, returns immediately). Prevents cascading failure.
- **Timeout:** 5s for reads, 15s for writes.
- **Logging:** Every call logged with tenant_id, endpoint, latency, outcome.
- **Metrics:** Histograms exported to Prometheus.

```typescript
interface ERPNextClient {
  getDoc(doctype: string, name: string): Promise<Doc>;
  listDocs(doctype: string, opts?: ListOpts): Promise<Doc[]>;
  createDoc(doctype: string, data: object): Promise<Doc>;
  updateDoc(doctype: string, name: string, data: object): Promise<Doc>;
  submitDoc(doctype: string, name: string): Promise<Doc>;
  cancelDoc(doctype: string, name: string): Promise<Doc>;
  callMethod<T = unknown>(method: string, args: object): Promise<T>;
  // Calls a whitelisted RPC method like connector_app.api.create_app_order
}
```

### 7.6 Read mirroring strategy

The Bridge maintains a **per-tenant cache** of ERPNext data, refreshed via a combination of polling and event-driven updates.

#### Three tiers of freshness

| Data | Tier | Refresh policy | Stale-read tolerance |
|---|---|---|---|
| Item master fields (name, brand, category, image) | Slow | Hourly poll + on-event | 1 hour |
| Item Price | Medium | 5 min poll + on-event | 5 min |
| Item Tax / HSN | Slow | Hourly poll + on-event | 1 day |
| Stock (Bin) — hot items | Fast | Event-driven + 5 min poll safety net | 30 sec |
| Stock (Bin) — cold items | Medium | Event-driven + 10 min poll safety net | 10 min |
| Item visibility flag | Medium | On-event | 5 min |

v2.0 had cold-item stale-read tolerance at 30 minutes. Combined with the platform's 30–45 minute delivery promise, that meant the cart could be wrong by an hour or more for a cold-item-heavy basket. v3.0 tightens cold polling to 10 minutes; combined with event-driven push, the mirror is normally near-real-time and the polling acts as a safety net for missed events.

"Hot" vs "cold" items are determined by sales velocity in the last 7 days. Top 20% by sales = hot.

#### Mirror tables

```sql
-- Catalog mirror (one row per (tenant, item))
CREATE TABLE store_listing (
  id UUID PRIMARY KEY,
  tenant_id UUID NOT NULL REFERENCES tenant(id),
  erp_item_code TEXT NOT NULL,
  master_product_id UUID,             -- nullable for local-only items
  selling_price NUMERIC(10,2) NOT NULL,
  mrp NUMERIC(10,2),
  stock_qty NUMERIC(12,3) NOT NULL DEFAULT 0,
  stock_confidence NUMERIC(3,2) DEFAULT 0.5,  -- 0..1, maintained per Part 3.10
  is_available BOOLEAN NOT NULL DEFAULT true,
  velocity_class TEXT NOT NULL DEFAULT 'cold',  -- hot | warm | cold
  custom_image_url TEXT,
  custom_name TEXT,
  last_synced_at TIMESTAMP NOT NULL,
  last_stock_event_at TIMESTAMP,
  UNIQUE (tenant_id, erp_item_code)
);

CREATE INDEX idx_store_listing_tenant ON store_listing(tenant_id);
CREATE INDEX idx_store_listing_master ON store_listing(master_product_id);
CREATE INDEX idx_store_listing_velocity ON store_listing(velocity_class);
```

#### Sync workers

- **`catalog_full_sync(tenant_id)`** — Hourly. Pulls all items via `bulk_get_items` paginated. Upserts into `store_listing`.
- **`stock_hot_sync(tenant_id)`** — Every 30 sec. Pulls stock for hot items only.
- **`stock_full_sync(tenant_id)`** — Every 5 min. Pulls stock for all items as safety net.
- **`event_consumer(tenant_id)`** — Always running. Subscribes to inbound events from `connector_app` and updates the mirror.

Each worker is a BullMQ job (Redis-backed). They run with rate limiting (max 4 concurrent per tenant) and respect the circuit breaker.

### 7.7 The saga engine — Postgres-backed state machine

For multi-step operations that span the Bridge and ERPNext (e.g., place order = reserve stock + charge payment + create SO + send notification), the Bridge uses a **Postgres-backed state machine with a transactional outbox** to orchestrate.

**Why not Temporal in v1.** v3.0 specified Temporal Cloud. The senior-engineer-review pass concluded this is overkill for v1: the order saga has 4 meaningful steps, all complete within seconds, with no human-in-the-loop pauses. Temporal's strengths (long-running workflows, replayable history, sophisticated retry policies, signals) don't earn their cost (Temporal Cloud subscription, Mumbai region uncertainty per ADR-024, learning curve, workflow versioning discipline) for the v1 saga surface. ADR-031 defers Temporal to v2 when the saga catalog actually multiplies.

**Saga state model:**

```sql
CREATE TABLE saga_run (
  id UUID PRIMARY KEY,
  saga_type TEXT NOT NULL,                -- e.g., 'order_creation'
  tenant_id UUID NOT NULL,
  state TEXT NOT NULL,                    -- current step name
  status TEXT NOT NULL,                   -- running | succeeded | failed | compensating | compensated
  context JSONB NOT NULL,                 -- accumulating per-step results
  idempotency_key TEXT NOT NULL UNIQUE,   -- prevents duplicate saga starts
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW(),
  completed_at TIMESTAMP,
  failure_reason TEXT,
  retry_count INT NOT NULL DEFAULT 0,
  next_attempt_at TIMESTAMP
);

CREATE INDEX idx_saga_run_pending ON saga_run(next_attempt_at)
  WHERE status IN ('running', 'compensating');

CREATE TABLE saga_step_log (
  id UUID PRIMARY KEY,
  saga_run_id UUID NOT NULL REFERENCES saga_run(id),
  step_name TEXT NOT NULL,
  direction TEXT NOT NULL,                -- forward | compensate
  status TEXT NOT NULL,                   -- attempted | succeeded | failed
  payload_in JSONB,
  payload_out JSONB,
  error TEXT,
  attempt INT NOT NULL,
  started_at TIMESTAMP NOT NULL,
  completed_at TIMESTAMP
);
```

**Order creation saga — corrected ordering (reservation-before-payment).**

The v3.0 saga charged payment first and created the ERP order second. That ordering means: customer pays, then 8 seconds later we discover the stock is gone, then we refund. This is the textbook race condition between cart-add and place-order. The corrected ordering is:

```
Step 1: reserve_stock        (forward)  → ERPNext: tentative reservation in connector_app
Step 2: charge_payment       (forward)  → Razorpay
Step 3: commit_erp_order     (forward)  → ERPNext: convert reservation to Sales Order, submit
Step 4: persist_platform     (forward)  → Storefront DB: order row
Step 5: notify               (forward)  → Notification Service publish

Compensations (run in reverse on failure):
  notify           → no-op (notifications already sent are not unsent)
  persist_platform → mark order failed
  commit_erp_order → cancel Sales Order (always safe; ERPNext supports this)
  charge_payment   → refund via Razorpay (T+1 to T+7 days)
  reserve_stock    → release reservation (free up the stock)
```

**Stock reservation specifics.** `connector_app` exposes `create_reservation(tenant_id, items, ttl_seconds)` which writes a `Stock Reservation Entry` (a custom DocType) and decrements available stock by the reserved quantity. The reservation has a TTL (default 120 seconds — enough for the saga to complete with margin); if the saga doesn't `commit` or `release` within the TTL, a Frappe scheduler reaps expired reservations.

This pattern is standard in retail/booking systems and decouples "available to promise" from "physically on shelf." It does add complexity to ERPNext (a custom DocType, a reaper job), but the alternative is the post-payment refund problem at every checkout race.

**Reference saga implementation:**

```typescript
// services/bridge/src/sagas/order-creation.ts

import { defineSaga, type Step } from './state-machine';

export const orderCreationSaga = defineSaga({
  type: 'order_creation',
  steps: [
    {
      name: 'reserve_stock',
      forward: async (ctx) => {
        const result = await ctx.erpClient.callMethod(
          'connector_app.api.create_reservation',
          { items: ctx.input.cart, ttl_seconds: 120 },
        );
        return { reservationId: result.reservation_id };
      },
      compensate: async (ctx) => {
        if (ctx.context.reservationId) {
          await ctx.erpClient.callMethod(
            'connector_app.api.release_reservation',
            { reservation_id: ctx.context.reservationId },
          );
        }
      },
      timeoutMs: 10_000,
      maxAttempts: 3,
    },
    {
      name: 'charge_payment',
      forward: async (ctx) => {
        const r = await ctx.razorpay.captureOrder({
          orderId: ctx.input.razorpay_order_id,
          paymentId: ctx.input.razorpay_payment_id,
          signature: ctx.input.razorpay_signature,
        });
        return { paymentId: r.payment_id, capturedAmount: r.amount };
      },
      compensate: async (ctx) => {
        if (ctx.context.paymentId) {
          await ctx.razorpay.refund({
            paymentId: ctx.context.paymentId,
            amount: ctx.context.capturedAmount,
            reason: 'saga_compensation',
          });
        }
      },
      timeoutMs: 30_000,
      maxAttempts: 2, // Razorpay capture is more sensitive to retries
    },
    {
      name: 'commit_erp_order',
      forward: async (ctx) => {
        const r = await ctx.erpClient.callMethod(
          'connector_app.api.commit_reservation_as_order',
          {
            reservation_id: ctx.context.reservationId,
            payment_id: ctx.context.paymentId,
            customer: ctx.input.customer,
          },
        );
        return { erpSalesOrder: r.sales_order, erpCustomer: r.customer };
      },
      compensate: async (ctx) => {
        if (ctx.context.erpSalesOrder) {
          await ctx.erpClient.cancelDoc('Sales Order', ctx.context.erpSalesOrder);
        }
      },
      timeoutMs: 15_000,
      maxAttempts: 3,
    },
    {
      name: 'persist_platform',
      forward: async (ctx) => {
        const order = await ctx.platformDb.orders.create({
          tenant_id: ctx.input.tenant_id,
          erp_sales_order: ctx.context.erpSalesOrder,
          razorpay_payment_id: ctx.context.paymentId,
          status: 'payment_confirmed',
          ...ctx.input.orderFields,
        });
        return { orderId: order.id };
      },
      compensate: async (ctx) => {
        if (ctx.context.orderId) {
          await ctx.platformDb.orders.markFailed(ctx.context.orderId);
        }
      },
      timeoutMs: 5_000,
      maxAttempts: 5,
    },
    {
      name: 'notify',
      forward: async (ctx) => {
        // Notifications are best-effort; saga succeeds even if notify fails
        try {
          await ctx.notifications.publish('order.placed', { orderId: ctx.context.orderId });
        } catch (e) {
          ctx.logger.warn({ err: e }, 'notify step failed; continuing');
        }
        return {};
      },
      compensate: async () => {
        // No-op; we don't unsend notifications
      },
      timeoutMs: 5_000,
      maxAttempts: 1,
    },
  ],
});
```

**State machine driver (`saga-runner` worker):**

A BullMQ worker pulls `saga_run` rows where `status='running' AND next_attempt_at <= NOW()`, locks them with `SELECT ... FOR UPDATE SKIP LOCKED`, executes the current step, updates the row, and commits. The same worker handles compensation: on step failure, status flips to `compensating` and steps run in reverse.

Crash recovery is automatic — a saga in `running` state gets picked up by any healthy worker on the next poll cycle. The state machine is at-least-once; idempotency keys at each step (per ADR via the unified idempotency framework, Part 11.8) ensure exactly-once-effective execution.

**Observability.** Every step transition is logged to `saga_step_log` with start/end timestamps. A Grafana dashboard shows saga duration p50/p95/p99 by saga type, success rate, and longest-running open sagas. P3 alert fires when a saga is open for more than 10 minutes (orders sagas should never take that long).

### 7.8 Failure modes

| Failure | Detection | Response |
|---|---|---|
| ERPNext returns 5xx | Per-call retry | Retry 3× with backoff. After 5 consecutive, open circuit breaker. |
| ERPNext is slow (timeout) | Timeout exceeded | Same as 5xx. Log latency separately. |
| Network partition Bridge ↔ ERPNext | Health check fails | Mark tenant as `degraded`. Customer app shows "store unavailable." Reads served from cache; writes queued. |
| `connector_app` not installed / wrong version | API responds 404 on RPC | Mark tenant as `misconfigured`. Page on-call. |
| Event delivery from ERPNext fails | Bridge endpoint 5xx | `connector_app` retries with backoff (managed inside the app). |
| Bridge DB down | Connection error | All Bridge operations fail. Storefront shows generic outage message. Page on-call. |
| Idempotency clash (two simultaneous create-order calls for same `platform_order_id`) | DB unique constraint | Second caller gets back the first call's result. |

### 7.9 Per-tenant rate limiting

To protect ERPNext from being overwhelmed:

- Max 30 concurrent Bridge → ERPNext requests per tenant
- Max 1000 requests/min per tenant (sliding window)
- Bulk operations counted as 1 (regardless of items returned)

Rate limits enforced via Redis token bucket. When exceeded, requests are queued (not rejected) up to a max queue depth of 500 per tenant.

### 7.10 Observability requirements

Every Bridge operation emits:

- **Trace span** (OpenTelemetry) with `tenant_id`, `operation`, `result`.
- **Metrics:** counter for operations by (tenant, operation, outcome); histogram for latency.
- **Log:** structured JSON with all relevant IDs.

Dashboards required (Grafana):
- Bridge → ERPNext call success rate per tenant
- Sync lag per tenant (time since last successful sync per data type)
- Queue depths
- Circuit breaker state per tenant

Alerts (PagerDuty):
- Tenant in `degraded` state for >15 min → P2
- Sync lag >1 hour for any tenant → P3
- Bridge process restart loop → P1
- Aggregate error rate >5% across all tenants → P1

---

## Part 8 — The Universal Catalog

### 8.1 Why a universal catalog

Without a universal catalog:
- Every supermarket onboarding requires manually photographing and naming 5,000–10,000 items.
- Each customer-facing search must be per-store, fragmented and inconsistent.
- The "customer doesn't see the store" UX is impossible — different stores show the same product with different names, photos, and structure.

With a universal catalog:
- Onboarding becomes "match my store's items to your master in 5 minutes."
- Search is global and consistent.
- Network effect: every onboarded store improves the catalog for every other store.

The catalog is the platform's most durable asset.

### 8.2 Two-layer model

```
Layer 1 — Master (universal, platform-owned)
    ▼
MasterProduct (one per real-world SKU, keyed by GTIN/EAN/UPC barcode)
   ├── canonical name, brand, category, pack size
   ├── canonical image
   ├── HSN code, default GST rate
   └── status, confidence, source

Layer 2 — Listing (per-store, platform-mirrored from ERPNext)
    ▼
StoreListing (one per (tenant, item))
   ├── master_product_id (nullable for local-only items)
   ├── erp_item_code (the store's internal code)
   ├── selling_price, mrp
   ├── stock_qty, stock_confidence
   ├── is_available
   ├── velocity_class (hot/warm/cold)
   └── optional overrides (custom_name, custom_image_url)

LocalItem (no master, store-specific)
    ▼
Same shape as StoreListing but master_product_id is NULL
   and the listing carries name, image, etc. directly.
```

A customer querying "show me atta options" does:
1. Search the **MasterProduct** table (universal).
2. Join with **StoreListing** filtered by the customer's resolved tenant.
3. Combine with **LocalItem** for the same tenant.
4. Render results with master image + tenant price.

### 8.3 MasterProduct schema (full)

```sql
CREATE TABLE master_product (
  id UUID PRIMARY KEY,
  external_id TEXT UNIQUE NOT NULL,           -- MP-XXXXXXXX format

  -- Identification
  barcode_gtin TEXT UNIQUE,                   -- primary external key
  barcode_alts JSONB DEFAULT '[]',            -- alternative codes
  canonical_name TEXT NOT NULL,
  short_name TEXT,                             -- for compact UI
  brand_id UUID REFERENCES brand_master(id),
  category_id UUID REFERENCES category(id),

  -- Physical attributes
  pack_size_value NUMERIC(10,3),
  pack_size_unit TEXT,                        -- kg, g, ml, l, piece, dozen, etc.
  is_loose BOOLEAN DEFAULT false,             -- true for produce, loose grains
  shelf_life_days INTEGER,
  storage_requirement TEXT,                   -- ambient | refrigerated | frozen

  -- Tax/compliance
  hsn_code TEXT,
  default_gst_rate NUMERIC(5,2),              -- 0.00, 5.00, 12.00, 18.00, 28.00
  is_packaged BOOLEAN DEFAULT true,

  -- Media
  primary_image_url TEXT,
  alt_image_urls JSONB DEFAULT '[]',
  description TEXT,

  -- Variant grouping
  family_id UUID,                             -- soft grouping (same product, different sizes)
  variant_label TEXT,                         -- "5kg", "Magic Masala", etc.

  -- Provenance
  source TEXT NOT NULL,                       -- seed | manufacturer | store_contributed | ai_extracted | manual
  contributed_by_tenant_id TEXT,
  confidence_score NUMERIC(3,2) DEFAULT 0.5,  -- 0..1
  approved_at TIMESTAMP,
  approved_by UUID REFERENCES "user"(id),

  -- Lifecycle
  status TEXT NOT NULL DEFAULT 'pending',     -- pending | active | deprecated | merged
  merged_into UUID REFERENCES master_product(id),
  version INTEGER NOT NULL DEFAULT 1,

  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_mp_barcode ON master_product(barcode_gtin) WHERE barcode_gtin IS NOT NULL;
CREATE INDEX idx_mp_brand ON master_product(brand_id);
CREATE INDEX idx_mp_category ON master_product(category_id);
CREATE INDEX idx_mp_family ON master_product(family_id);
CREATE INDEX idx_mp_status ON master_product(status) WHERE status = 'active';

-- Full-text search
CREATE INDEX idx_mp_search ON master_product
  USING GIN (to_tsvector('english', canonical_name || ' ' || COALESCE(short_name, '')));
```

### 8.4 Brand and Category masters

```sql
CREATE TABLE brand_master (
  id UUID PRIMARY KEY,
  canonical_name TEXT UNIQUE NOT NULL,        -- "Aashirvaad"
  aliases JSONB DEFAULT '[]',                 -- ["Ashirvaad", "AASHIRVAD"]
  logo_url TEXT,
  manufacturer TEXT,                          -- "ITC Limited"
  country_of_origin TEXT,
  is_verified BOOLEAN DEFAULT false,
  created_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE TABLE category (
  id UUID PRIMARY KEY,
  parent_id UUID REFERENCES category(id),
  slug TEXT UNIQUE NOT NULL,                  -- "atta-flour"
  name TEXT NOT NULL,                         -- "Atta & Flour"
  display_order INTEGER DEFAULT 0,
  icon_url TEXT,
  is_active BOOLEAN DEFAULT true,
  -- Path stored materialized for fast display
  path_ids UUID[],                            -- [food, staples, atta-flour]
  path_names TEXT[],
  depth INTEGER NOT NULL                       -- 0 = root
);

CREATE INDEX idx_cat_parent ON category(parent_id);
CREATE INDEX idx_cat_path ON category USING GIN (path_ids);
```

Categories form a tree, max depth 3. Examples:

```
Food
├── Staples
│   ├── Atta & Flour
│   ├── Rice
│   ├── Pulses & Dals
│   └── Sugar & Salt
├── Dairy
│   ├── Milk
│   ├── Curd
│   ├── Butter & Cheese
│   └── Paneer
├── Snacks
│   ├── Biscuits
│   ├── Chips
│   └── Namkeen
└── ...

Personal Care
├── Bath & Hygiene
├── Hair Care
└── ...

Household
├── Cleaning
├── Detergent
└── ...
```

The full taxonomy (probably 50–80 leaf categories) is finalized in Phase 0. It is not user-editable.

### 8.5 Ingest pipelines

Five sources of catalog data, in priority order (high priority overrides low):

#### Pipeline 1: Seed ingest (one-time, then refresh quarterly)

Sources:
- **Open Food Facts** (CC-BY-SA license; bulk download). Indian product coverage is moderate but growing.
- **GS1 India** (paid, authoritative for GTINs).
- **Manufacturer data** (request via email/forms from HUL, ITC, Nestle, Britannia, Parle, Patanjali, Amul). Many will provide a CSV.

Ingest script:
```python
def ingest_open_food_facts():
    """Quarterly full refresh from OFF dump."""
    products = fetch_off_india_products()
    for p in products:
        master = MasterProduct(
            barcode_gtin=p["code"],
            canonical_name=normalize_name(p["product_name"]),
            brand_id=resolve_or_create_brand(p["brands"]),
            category_id=map_off_category_to_ours(p["categories_tags"]),
            pack_size_value=parse_quantity(p["quantity"])[0],
            pack_size_unit=parse_quantity(p["quantity"])[1],
            primary_image_url=p["image_url"],
            source="seed_off",
            confidence_score=0.7,
            status="active",
        )
        upsert_master(master, conflict_on="barcode_gtin")
```

Confidence 0.7 because OFF data has quality issues. Higher-quality sources (manufacturer claims) override.

#### Pipeline 2: Manufacturer claim portal

A web form where verified brand representatives can:
- Claim products by GTIN
- Upload official images and descriptions
- Confirm pack size, HSN code

Verified claims override seed data (confidence 0.95). Verification process:
1. Brand rep signs up with company email matching the brand's domain.
2. Provides company GST/PAN.
3. Platform staff verifies and grants brand-claim privilege.

This is a Year-2 priority but the data model accommodates it from day 1 (`source="manufacturer"`, `is_verified=true`).

#### Pipeline 3: Store onboarding match

When a supermarket onboards, their item list goes through a matching pipeline. **Detailed in Part 8.6 below.**

#### Pipeline 4: Crowd contribution (post-onboarding)

When a store adds a new item locally (via their ERPNext), the Bridge captures it. If it has a GTIN that doesn't exist in master, it's queued for review and potential promotion.

#### Pipeline 5: AI extraction from images

Fallback when no structured data is available. The store uploads photos of products on shelves; the platform uses Gemini Vision to extract:
- Name, brand
- Pack size
- Estimated category

This produces low-confidence (0.4–0.6) entries that go to a moderation queue.

### 8.6 Moderation and quality

A **catalog moderation queue** is a core internal tool (component I2). Items enter it when:
- A new master is proposed (from any pipeline) with confidence <0.85.
- A store reports an error ("wrong image," "wrong name").
- A merge candidate is flagged by the dedup job.
- A customer reports an error.

The queue is staffed by 1–2 part-time content reviewers from day 1. As scale grows, this becomes a small team.

Moderation actions:
- **Approve as-is** — promotes to active.
- **Edit and approve** — fix typos, swap image, then approve.
- **Reject** — mark as duplicate or invalid; redirect linked listings to canonical master.
- **Merge** — combines two masters; relinks all `StoreListing` rows.
- **Defer** — needs more info; ping store/brand.

Moderation actions are audited (who, when, why).

### 8.7 Store-onboarding catalog matching pipeline

The most operationally important pipeline. Runs when a store's ERPNext item list is imported.

#### Inputs
- ERPNext `Item` records: `{ item_code, item_name, brand, item_group, barcode, standard_rate, hsn_code, ... }`

#### Process

```
For each store item:
  Step 1: Exact GTIN match
    If item.barcode is provided and matches a master.barcode_gtin
      → LINK store_listing.master_product_id = master.id
      → confidence = 1.0
      → done

  Step 2: AI-assisted fuzzy match (Gemini)
    Build candidates: top 20 master products with similar
      (cleaned_name, brand, pack_size).
    Send candidates + the store item to Gemini for matching:

      Prompt:
        You are matching a supermarket's item to a master product database.

        Store item: {item_name} | Brand: {brand} | Pack: {pack_size}

        Candidates:
        A) {master_a.canonical_name} | {master_a.brand} | {master_a.pack_size} | GTIN {master_a.gtin}
        B) ...
        ...

        Output JSON: { "match": "A" | "B" | ... | "none", "confidence": 0.0..1.0, "reason": "..." }

    Parse response.
    If confidence >= 0.92 → auto-link.
    If 0.75 <= confidence < 0.92 → queue for human review with the AI's suggestion.
    If confidence < 0.75 → treat as new candidate.

  Step 3: New master proposal
    If no match found:
      If item has GTIN → propose new master (status=pending, source=store_contributed)
      If item has no GTIN → mark as LocalItem (no master, store-specific)

  Step 4: HSN/GST inference
    If master_product_id is linked, inherit hsn_code and default_gst_rate from master.
    If not, ask Gemini to suggest HSN based on (name, category).
    Store as suggestion; require human confirmation only if confidence < 0.85.
```

#### Match prompt (Gemini specifics)

```python
PROMPT = """You are matching a supermarket inventory item to a master product database.

STORE ITEM:
  Name: {item_name}
  Brand: {brand}
  Pack size: {pack_size}
  Barcode (if any): {barcode}

CANDIDATE MASTER PRODUCTS:
{numbered_candidates}

Decide which candidate (if any) is the same real-world product.

Rules:
- Same product means: same brand, same variant, same pack size.
- "Aashirvaad Atta 5kg" and "Aashirvaad Multigrain Atta 5kg" are DIFFERENT.
- Pack size mismatch = no match (e.g., 1kg vs 5kg).
- Brand spelling variations ("Ashirvaad" / "Aashirvaad") = same brand.
- If unsure, output "none" rather than guess.

Output a JSON object only, no other text:
{{
  "match": "A" | "B" | ... | "none",
  "confidence": <number between 0 and 1>,
  "reason": "<one sentence>"
}}
"""
```

Use **Gemini Flash** (fast, cheap) for this. Estimated cost: <$0.0001 per item. A 10,000-item store imports for ~$1.

#### Output

For each store item, the pipeline produces a `StoreListing` row. Linked items get a `master_product_id`; unlinked items become `LocalItem` rows.

A summary report is shown to the store owner during onboarding:

> Imported 8,247 items. Matched 6,891 to our catalog (84%). 1,243 are local-specialty items (visible only at your store). 113 need a quick review — we'll show them to you next.

### 8.8 Loose, fresh, and produce items

Branded packaged goods cover ~70% of supermarket revenue. The other 30% is loose: vegetables, fruits, weighed grains, spices, deli items.

Strategy: **generic master products** for common produce, with no GTIN, used cross-store.

Examples (always present in the master catalog):
- "Tomato (Local) — 1 kg" — generic, image is stock photography
- "Onion (Red) — 1 kg"
- "Banana (Robusta) — 1 dozen"
- "Loose Basmati Rice — 1 kg"
- "Loose Toor Dal — 1 kg"
- "Cumin Seeds — 100g"

Each store maps their loose items to these generics. Price varies daily. Picker weighs and adjusts qty/price at fulfillment time using the price-embedded barcode pattern (or just direct entry in the picker app).

For cut-to-order items (deli chicken, cut paneer), specific masters are added if multiple stores offer them. Otherwise they remain `LocalItem`.

### 8.9 Variants and product families

`MasterProduct.family_id` softly groups variants of the same product. Each variant is its own master.

Example family "Aashirvaad Atta":
- MasterProduct: Aashirvaad Atta — Whole Wheat — 1kg
- MasterProduct: Aashirvaad Atta — Whole Wheat — 5kg
- MasterProduct: Aashirvaad Atta — Whole Wheat — 10kg
- MasterProduct: Aashirvaad Multigrain Atta — 5kg

UI shows a single "Aashirvaad Atta" card; tapping reveals the variants. Each variant has its own price and stock at the chosen store.

`family_id` is auto-assigned by a clustering job that runs nightly:
1. Group masters by `(brand_id, normalized_base_name, category_id)`.
2. If a group has >1 member, assign all members the same `family_id`.

`normalized_base_name` strips pack size and variant tokens: `"Aashirvaad Atta — Whole Wheat — 5kg"` → `"aashirvaad atta whole wheat"`.

### 8.10 Deduplication and merging

Despite all efforts, duplicate masters will occur. Mitigation:

A nightly **dedup job** runs:
```sql
SELECT a.id, b.id, similarity(a.canonical_name, b.canonical_name) AS sim
FROM master_product a
JOIN master_product b ON a.id < b.id
  AND a.brand_id = b.brand_id
  AND a.pack_size_value = b.pack_size_value
  AND a.pack_size_unit = b.pack_size_unit
WHERE similarity(a.canonical_name, b.canonical_name) > 0.85
  AND a.status = 'active' AND b.status = 'active'
LIMIT 100;
```

The candidate pairs go to the moderation queue. A reviewer chooses to merge or keep separate.

When merged:
- Keeper retains its data.
- Loser's `status = 'merged'` and `merged_into = keeper.id`.
- All `store_listing` rows pointing to loser are updated to point to keeper.
- The loser's GTIN is added to keeper's `barcode_alts`.

### 8.11 Versioning

When a master is edited (image change, name correction), the previous version is preserved:

```sql
CREATE TABLE master_product_version (
  master_product_id UUID NOT NULL,
  version INTEGER NOT NULL,
  data JSONB NOT NULL,                        -- full snapshot
  changed_by UUID REFERENCES "user"(id),
  change_reason TEXT,
  changed_at TIMESTAMP NOT NULL DEFAULT NOW(),
  PRIMARY KEY (master_product_id, version)
);
```

Allows audit and rollback. Versioning is opt-in per field — high-churn fields like `confidence_score` are not versioned.

### 8.12 Search

Search is the primary catalog interface. Backend: **Meilisearch** (lightweight, India-locatable, no per-record fees) or **Elasticsearch** at scale.

Indexed fields per master product:
- `canonical_name` (heavily weighted)
- `brand.canonical_name`
- `brand.aliases`
- `category.path_names`
- `barcode_alts`

Search queries also filter by `status='active'` and the resolved tenant's `is_available=true` listings.

Synonyms loaded for common Indian retail vocabulary:
- "atta" ↔ "flour" ↔ "wheat flour"
- "soan papdi" ↔ "soan papri"
- "moong" ↔ "mung"
- Hindi/Malayalam/regional names mapping to English (handled progressively)

#### Postgres → Meilisearch sync via transactional outbox

v3.0 implied a sync mechanism but didn't specify it. Naive approaches (write to Postgres, then call Meilisearch) lose changes on Meilisearch outage. Polling the catalog table works but adds 30+ seconds of latency. v4.0 specifies a transactional outbox pattern with bounded staleness.

**Mechanism:**

1. Every UPDATE/INSERT/DELETE on `master_product`, `brand`, `category`, or `store_listing` writes a corresponding row to `master_product_outbox` in the same Postgres transaction.

   ```sql
   CREATE TABLE master_product_outbox (
     id BIGSERIAL PRIMARY KEY,
     event_id UUID NOT NULL UNIQUE,            -- UUIDv7
     entity_type TEXT NOT NULL,                -- master_product | brand | category | store_listing
     entity_id TEXT NOT NULL,
     operation TEXT NOT NULL,                  -- upsert | delete
     payload JSONB,                            -- full entity snapshot for upsert
     created_at TIMESTAMP NOT NULL DEFAULT NOW(),
     processed_at TIMESTAMP
   );

   CREATE INDEX idx_outbox_unprocessed ON master_product_outbox(id)
     WHERE processed_at IS NULL;
   ```

2. A worker (`catalog-search-sync`) polls `WHERE processed_at IS NULL ORDER BY id LIMIT 500` every 1 second. It batches changes into a single Meilisearch update call and marks the rows processed in a single Postgres transaction after Meilisearch confirms.

3. **Crash safety.** If the worker crashes between Meilisearch update and Postgres mark, the row replays — Meilisearch is idempotent on document upsert so this is safe. Worst case: the same change is applied twice; final state is correct.

4. **Bounded staleness target.** p50 ≤ 2 seconds; p99 ≤ 30 seconds. This is dashboard-monitored. If p99 exceeds 60 seconds for >5 minutes, P3 alert fires.

5. **Backpressure.** Outbox table is bounded — a `processed_at` index allows quick `DELETE` of rows older than 7 days. The worker's lag (count of unprocessed rows) is exported as a Prometheus metric.

6. **Schema evolution.** When a Meilisearch index schema changes (new searchable field, new synonym set), the worker can replay the entire outbox window after re-creating the index, providing a clean migration path. For full reindex from authoritative Postgres, a separate `reindex-from-postgres` job streams in batches of 1000.

**Why outbox over CDC (Debezium):** CDC adds Kafka and Debezium to the stack — significant operational weight for a problem the outbox solves with three table columns and a worker. Reopens at Stage 3 if the volume justifies it.

### 8.13 Catalog admin tooling (component I2)

Internal-only tool for the moderation team. Features:
- Review queue (filtering by source, confidence, age)
- Side-by-side merge view
- Bulk actions (approve N, reject N)
- Brand claim verification workflow
- Search and edit any master product
- Audit log of all changes

Built as part of the Platform Admin Dashboard (I1).

---

## Part 9 — The Routing Engine

### 9.1 What it does

The routing engine answers: **for this customer at this location with this cart, which store should fulfill the order?**

It runs at two distinct moments (see [Part 9.3](#93-two-moment-routing)) with two different fidelities.

### 9.2 The scoring function

For a candidate store `S` and cart `C` from customer location `L`:

```
score(S, C, L, t) = 
    α · fulfillment_completeness(S, C)
  + β · distance_factor(S, L)
  + γ · capacity_factor(S, t)
  + δ · affinity_factor(S, customer)
  + ε · fairness_factor(S, t)
  + ζ · quality_factor(S)
  - η · price_penalty(S, C)
  - θ · risk_factor(S, C, t)
```

Each component normalized to `[0, 1]`. Initial weights:

| Weight | Value (initial) | Rationale |
|---|---|---|
| α (fulfillment) | 0.35 | Most important — incomplete orders are worse than slower ones |
| β (distance) | 0.20 | ETA matters but is bounded |
| γ (capacity) | 0.10 | Avoid overwhelming busy stores |
| δ (affinity) | 0.15 | Repeat customers reward stores |
| ε (fairness) | 0.08 | Distribute among new and competing stores |
| ζ (quality) | 0.07 | Reward good service |
| η (price penalty) | 0.03 | Avoid surprises in pricing |
| θ (risk) | 0.02 | Avoid stale-data stores |

Weights tuned empirically once enough data exists (~1000 orders). Config-driven, not hardcoded.

### 9.3 Two-moment routing

#### Moment A — Browse-time anchor (soft, advisory)

When the customer enters the app (after location resolution), the system picks an **anchored store** to use for prices and availability during browsing.

- Inputs: location, customer history (prior orders), time of day, store hours/load.
- Cart: empty or hypothetical (use customer's typical basket if available).
- Output: a single anchored tenant_id, attached to the session.
- Cost: cheap. Just a quick scoring call.

The anchor is reused across the session unless invalidated (customer changes address).

#### Moment B — Checkout-time decision (hard, binding)

When the customer hits "Place Order," the routing engine runs with the actual cart and decides which store gets the order.

- Inputs: location, full cart, current store states.
- Filters: only stores whose service polygon contains the customer; only stores with `fulfillment_completeness >= 0.7`.
- Output: chosen tenant_id, ETA estimate, expected substitutions.
- Cost: more expensive (requires fresh stock data, capacity check).

If the chosen store at checkout differs from the browse anchor, the system silently re-routes. If the new store has higher prices for some items, the platform absorbs the difference (or rejects re-routing if too expensive — see Part 9.7).

### 9.4 Component formulas

#### Fulfillment completeness (revised in v3.0 to handle phantom inventory)

The original formula assumed `stock_qty` was reliable. R-13 admits it isn't — phantom inventory is "Very High" likelihood. The fix is to weight each item's contribution by the listing's `stock_confidence` (Part 3.10), so the routing engine doesn't bet heavily on data it has reason to distrust.

```
expected_fulfillment(S, C) =
    Σ (item.qty * item.unit_value * confidence_weight(S, item) * in_stock(S, item))
  / Σ (item.qty * item.unit_value)

where:
  confidence_weight(S, item) = clamp(store_listing[S, item].stock_confidence, 0.3, 1.0)
  in_stock(S, item) = 1 if stock_qty >= cart_qty AND is_available else 0
```

The clamp at 0.3 prevents very-low-confidence items from being treated as definitely unavailable; even an unreliable record contains some signal. The clamp at 1.0 is the original behaviour for trusted records.

A **fallback** applies when median `stock_confidence` across the cart at store S is below 0.7: the routing engine treats S as a "partial-fulfillment candidate" rather than a "full-fulfillment candidate," and the order automatically goes through the substitution flow (Part 9.6) rather than promising the customer the full cart. This is surfaced in the customer UI as "we may need to substitute 1–2 items at this store" rather than a hard "in stock" promise.

Weighted by item value, not item count. Missing a ₹500 atta is worse than missing a ₹20 packet of biscuits.

For routing scoring, `fulfillment_completeness` in the score formula is replaced by `expected_fulfillment`. This resolves the contradiction in v2.0 where the highest-weighted scoring dimension depended on the most-known-bad data.

#### Distance factor

ETA-based, not haversine:

```
eta_seconds = osm_or_mapbox_eta(store.location, customer.location)
distance_factor(S, L) = 1 - min(eta_seconds / max_eta_seconds, 1)
```

`max_eta_seconds` = 30 minutes (1800). Stores beyond that get factor 0.

#### Capacity factor

```
load = current_active_orders_at(S) / max_concurrent_orders(S)
capacity_factor(S, t) = max(1 - load, 0)
```

`max_concurrent_orders` is a per-store config (default: 4). When a store is at 90% load, it scores 0.1 on this dimension.

#### Affinity factor

```
prior_orders = count of customer's past completed orders at S
affinity_factor(S, customer) =
    if prior_orders == 0:           0.5  (neutral)
    elif prior_orders == 1:         0.6
    elif prior_orders < 5:          0.75
    else:                           0.9
```

Boost saturates — even a "regular" customer gets only +0.4 over a stranger. Doesn't lock customers out of trying other stores.

#### Fairness factor

For two stores equivalent on other dimensions, prefer the one that has received fewer recent orders.

```
window = past 24 hours
total_orders_in_area = sum of orders to all candidate stores in window
S_share = orders_to_S_in_window / total_orders_in_area
expected_share = 1 / count_of_candidates
fairness_factor(S, t) =
    if S_share <= expected_share:
        1.0
    else:
        max(1 - (S_share - expected_share) * 2, 0)
```

A store getting more than its fair share gets a penalty proportional to how much it's overloading.

#### Quality factor

```
recent_window = past 30 days
completion_rate = orders_completed / orders_received
substitution_rate = orders_with_substitution / orders_completed
avg_rating = average customer rating (1..5)

q_completion = completion_rate
q_substitution = max(1 - substitution_rate, 0)
q_rating = (avg_rating - 1) / 4

quality_factor(S) = 0.4 * q_completion + 0.3 * q_substitution + 0.3 * q_rating
```

New stores get 0.5 (neutral) for their first 30 orders.

#### Price penalty

```
displayed_total = total shown to customer at browse time
actual_total_at_S = sum of (item.qty * S.price[item])
price_diff = max(actual_total_at_S - displayed_total, 0)
price_penalty(S, C) = min(price_diff / displayed_total, 1)
```

Routes that would charge the customer more get a penalty. With η=0.03, a 10% price diff costs 0.003 in score — small but real.

#### Risk factor

Composite of:
- Stock data staleness: `min(seconds_since_last_sync / 600, 1)`
- Recent cancellation rate: `cancellations_last_24h / orders_last_24h`
- Near-closing-time penalty: `1 if within 30 min of closing else 0`

### 9.5 The decision algorithm

```python
def route_order(cart, customer_location, customer_id, mode='checkout'):
    # 1. Find candidates: stores serving this location, currently open
    candidates = find_serving_stores(customer_location)
    candidates = [s for s in candidates if s.is_open_now()]
    
    if not candidates:
        return RoutingResult(status='no_serving_stores')
    
    # 2. Score each
    scored = []
    for store in candidates:
        completeness = compute_fulfillment(store, cart)
        if completeness < 0.5:
            continue  # too few items
        score = compute_total_score(store, cart, customer_location, customer_id, mode)
        scored.append((store, score, completeness))
    
    if not scored:
        return RoutingResult(status='no_fulfillable_stores')
    
    # 3. Pick best
    scored.sort(key=lambda x: x[1], reverse=True)
    best_store, best_score, best_completeness = scored[0]
    
    # 4. If best is below 1.0 completeness, identify gaps
    missing_items = [
        item for item in cart.items
        if not in_stock(best_store, item)
    ]
    
    return RoutingResult(
        status='success',
        store_id=best_store.id,
        score=best_score,
        completeness=best_completeness,
        missing_items=missing_items,
        all_candidates=scored,  # for logging/transparency
    )
```

### 9.6 Multi-store cart handling

If no single store can fulfill ≥70% of the cart:

**Phase 1 (preferred):** prompt the customer to substitute missing items with available alternatives.
- For each missing item, find similar items at the candidate store using master product family + category.
- Show substitutions in checkout: "Aashirvaad atta 5kg unavailable. Pillsbury atta 5kg available for ₹15 more — accept?"

**Phase 2 (fallback):** offer partial fulfillment.
- "We can deliver 9 of 12 items. Continue?"
- Customer accepts → order placed for available items only.

**Phase 3 (do not implement in v1):** split fulfillment across two stores.
- Operationally complex, two delivery riders, two payments. Not worth the engineering for v1.

### 9.7 Re-routing during checkout

If the browse-anchored store has issues at checkout time (capacity full, stock changed, etc.), the engine may re-route to a different candidate.

Constraints:
- New store's total cart price must not exceed displayed price by more than 5%.
- If exceeds 5%: surface to customer ("Price changed — confirm?").
- Customer-facing prices remain whatever was displayed; if the new store's price is lower, the customer gets the lower price (don't pocket the difference).

#### 9.7a What happens when no candidate passes the cap

v2.0 left this case undefined. The case is: the browse-anchor store has gone unfulfillable between browse and checkout, AND no other candidate store can fulfill the cart within the 5% price cap AND completeness ≥ 0.7. The customer is sitting on a checkout button that is about to fail.

The platform surfaces this as a **soft failure with options**, not a hard error:

```
"Quick update — the items in your cart are limited right now.

[A] Continue with substitutions     →  the substitution flow (9.6 Phase 1) runs
[B] Continue with partial cart      →  partial fulfillment (9.6 Phase 2) — the
                                       missing items drop, total adjusts, customer
                                       confirms the new total
[C] Save cart for later             →  cart is preserved; customer is notified
                                       when fulfillment becomes possible again
                                       (typically within 30–60 minutes as stock
                                       refreshes or capacity opens)
```

The platform never silently fails. The cart is preserved across all three options. Choice [C] uses the existing notifications system (Part 18) and is queued in a `cart_pending_fulfillment` table with a 24-hour TTL.

This case is also tracked as a metric (`checkout_unfulfillable_count`) and alerts on a sustained spike — it usually indicates that a high-traffic store has gone offline, in which case operations needs to know.

### 9.8 Routing transparency for stores

Every store gets a routing log dashboard:

```
Today (so far):
  Orders shown to you:        47
  Orders won:                 31  (66%)
  Orders lost:                16
    - Lost due to stock-outs:    9   [view items]
    - Lost due to capacity:      3
    - Lost due to distance:      2
    - Lost due to other:         2

This week trend: ↑ 12% won vs last week
```

Each lost order can be expanded to show:
- Why this store wasn't picked (which other store won, on which dimension)
- How to improve (e.g., "stock these items more reliably")

This builds trust. Stores that understand the algorithm don't fight it.

### 9.9 Online learning (v2+)

Initial weights are hand-tuned. Once enough data accumulates (~1000 orders per geography), the platform should:

1. Log every routing decision + outcome (success, time-to-deliver, customer rating).
2. Train a simple model (logistic regression or gradient boosting) to predict customer satisfaction from routing decisions.
3. A/B test new weight configurations against baseline.
4. Promote winning configurations.

This is a v2 feature. For v1, hand-tuning is sufficient.

### 9.10 Edge cases

- **All candidate stores closed:** show "we don't deliver to your area right now" with operating hours of nearest store.
- **Single candidate, low completeness:** offer with substitutions or partial.
- **Customer location ambiguous (just received GPS, no address):** anchor to whichever store's polygon contains the GPS point. If multiple, use distance.
- **Customer is a delivery rider testing the app:** detect by user role; do not apply normal routing (rider apps shouldn't be customer-routing-relevant).

---

## Part 10 — Address Resolution

### 10.1 What "address" means

In Indian context, an address is *not* a clean structured object. It's typically:
- A loose collection of landmarks
- A neighborhood name + city
- An apartment name + tower + flat number
- "Behind X, near Y, opposite Z"

The platform must accept this messiness while still producing a precise lat/lng for routing and delivery.

### 10.2 The address data model

```sql
CREATE TABLE address (
  id UUID PRIMARY KEY,
  user_id UUID NOT NULL REFERENCES "user"(id),
  label TEXT,                          -- "Home", "Office", custom
  
  -- Free-form components
  full_text TEXT NOT NULL,             -- as typed by user
  building TEXT,
  street TEXT,
  landmark TEXT,
  area TEXT,
  city TEXT NOT NULL,
  state TEXT NOT NULL,
  pincode TEXT NOT NULL,
  country TEXT NOT NULL DEFAULT 'IN',

  -- Authoritative location (source of truth)
  latitude NUMERIC(10, 7) NOT NULL,
  longitude NUMERIC(10, 7) NOT NULL,
  location GEOGRAPHY(POINT, 4326) NOT NULL,    -- PostGIS, indexed

  -- Metadata
  delivery_instructions TEXT,
  contact_phone TEXT,
  contact_name TEXT,
  is_default BOOLEAN DEFAULT false,

  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMP NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_address_user ON address(user_id);
CREATE INDEX idx_address_location ON address USING GIST (location);
```

The platform uses **PostGIS** (Postgres extension) for spatial queries. All location-aware queries use `GEOGRAPHY` (sphere math, accurate for distances) not `GEOMETRY` (planar, distorts at scale).

### 10.3 Address entry flow

```
Step 1: User taps "Add address"
Step 2: Two paths:
  Path A: Auto-detect via GPS
    - Request location permission
    - Reverse-geocode lat/lng → text address (MapmyIndia or Google)
    - Pre-fill text fields
    - Show map with editable pin
  Path B: Manual entry
    - User types address freely
    - Forward-geocode → suggest pin location
    - Show map with editable pin

Step 3: User confirms map pin (the source of truth)
Step 4: Optional structured fields (building name, flat number)
Step 5: Optional delivery instructions
Step 6: Save → address persisted with lat/lng
```

The map pin is **always** the authoritative location, regardless of what the text says. The text is for the rider to read when finding the customer; the pin is for routing math.

### 10.4 Service polygons (per-tenant)

Each store defines a **service polygon** — the geographic area it delivers to. This is more flexible than a radius because:
- Some directions are reachable, others aren't (rivers, highways, gated areas).
- Service area shape depends on rider availability and street network.

```sql
ALTER TABLE tenant ADD COLUMN service_polygon GEOGRAPHY(POLYGON, 4326);

CREATE INDEX idx_tenant_polygon ON tenant USING GIST (service_polygon);
```

Default polygon at provisioning: a 3 km circular polygon (24 vertices) around the store's location. The owner can edit this in the operator dashboard via a map UI.

### 10.5 The resolution query

Given a customer location, find candidate stores:

```sql
SELECT t.id, t.name, t.location,
       ST_DistanceSphere(t.location::geometry, ST_SetSRID(ST_MakePoint(:lng, :lat), 4326)) AS distance_m
FROM tenant t
WHERE t.status = 'active'
  AND t.is_open_now = true
  AND ST_Covers(t.service_polygon, ST_SetSRID(ST_MakePoint(:lng, :lat), 4326)::geography)
ORDER BY distance_m
LIMIT 10;
```

This is the candidate set that feeds into the routing engine.

### 10.6 ETA computation

ETA is needed for routing scoring and customer-visible "delivery in X min."

Components:
1. **Order prep time** — time from order acceptance to ready-for-pickup. Per-store, computed as moving average of recent orders. Default: 12 min.
2. **Travel time** — time from store to customer. Computed via:
   - **MapmyIndia Routes API** (preferred for India)
   - **OSRM** self-hosted (free, less accurate on traffic)
   - **Google Directions API** (fallback for hard cases)

```
total_eta = prep_time + travel_time + buffer (3 min)
```

ETAs are bucketed for display: 25 min, 30 min, 35 min, etc. Don't show "23.4 min" — that's false precision.

### 10.7 Edge cases

| Case | Resolution |
|---|---|
| GPS off, address typed only | Forward-geocode; force map pin confirmation |
| GPS imprecise (>100m radius) | Treat as suggestion only; require pin confirmation |
| Address text matches multiple places | Show top 3 candidates on a map; user picks |
| Customer outside all polygons | "We don't deliver to your area yet" + email signup |
| Customer at the boundary (in polygon A but 100m from polygon B) | Both A and B are candidates; routing engine decides |
| Apartment complex (geo-fenced) | Honor the gate location as pin; rely on `delivery_instructions` for tower/flat |
| Address valid but pin is on a roof / water | Visual sanity check at app level; warn user |

### 10.8 Geocoding provider choice

| Provider | Use for | Notes |
|---|---|---|
| **MapmyIndia (Mappls)** | Forward + reverse geocoding | Best India coverage, including landmarks |
| **OSRM** (self-hosted) | Distance/ETA computation | Free, scalable |
| **Mapbox** | Distance/ETA computation (alternative) | Cheaper than Google, decent India coverage |
| **Google Maps** | Fallback for hard addresses; rider navigation | Use sparingly due to cost; in-app navigation links use `geo:` URI (free) |

API keys per provider stored in secrets management. Rate-limited per second/minute with Redis-backed token buckets.

### 10.9 Caching

Reverse-geocoding the same lat/lng repeatedly is wasteful. Cache strategy:

- **Pin → text:** cache for 7 days (text rarely changes for a given pin).
- **Address text → candidates:** don't cache (user input is unique).
- **(store, customer_lat_lng) → ETA:** cache for 5 min (traffic changes).

Cache via Redis with appropriate TTLs.

---

## Part 11 — The Storefront API

### 11.1 Overview

The Storefront API is the primary backend for all client apps (Customer App, Operator Dashboard, Picker App, Rider App, Onboarding Wizard, Owner Portal, Admin Dashboard). All client interactions go through it. It then talks to the Bridge for ERPNext-related operations.

**v4.0 deployment shape: modular monolith.** v3.0 specified five backend services (Storefront API, Bridge, Notification Service, Tenant Provisioning Service, AI Gateway). The senior-engineer-review pass concluded this is too many services for a 4-engineer team and produces synthetic operational complexity. v4.0 collapses Notification Service, Tenant Provisioning Service, and AI Gateway into modules within the Storefront API monolith. Bridge remains a separate service because its concerns (per-tenant ERPNext connection state, sync workers, Frappe-shaped data) are genuinely different. See ADR-040 for the boundaries and the graduation rules for splitting modules out as scale demands.

The internal modules within the Storefront API monolith:

| Module | Domain | Splits out at |
|---|---|---|
| `auth` | Phone OTP, JWT issuance, session management | — (stays in core) |
| `catalog` | Catalog reads (master, listings, search) | — |
| `cart` | Cart state in Redis | — |
| `checkout` | Order placement orchestration | — |
| `orders` | Order lifecycle, history | — |
| `notifications` | Templates, channel routing, delivery | When notification volume exceeds 50K/day |
| `provisioning` | Tenant onboarding, ERPNext site creation | When provisioning latency >5 min p95 OR provisioning volume >5/day |
| `ai-gateway` | Gemini calls, prompt versioning, PII scrubbing | When AI cost exceeds $1000/month OR latency budget contention shows up |
| `webhooks` | Razorpay/Borzo/etc. inbound | — |

Each module has its own directory, its own tests, its own internal API. Cross-module calls go through TypeScript module boundaries, not HTTP — this is the speed-of-development win. Splitting a module out into its own service later is a half-day of work because the module API is already explicit.

**Tech stack:**
- Node.js 20+ with NestJS framework
- TypeScript strict mode
- Postgres 15+ (primary DB, with PostGIS)
- Redis 7+ (cache, sessions, rate limits, BullMQ queues)
- Meilisearch (catalog search)
- WebSockets via Socket.io (real-time updates)
- Zod for runtime schema validation

**Why TypeScript everywhere (single backend language).** v3.0's split between Node.js (Storefront API) and Python (Bridge) doubled the operational surface for marginal benefit — see ADR-030. v4.0 standardizes on TypeScript for both Storefront and Bridge. `connector_app` remains Python because Frappe requires it; that's the only Python in the platform.

### 11.2 API design principles

1. **REST over JSON** for stateless requests; **WebSockets** for real-time updates.
2. **Versioned URLs** (`/v1/...`). New versions only when breaking changes are unavoidable.
3. **Cursor-based pagination** for lists (`?cursor=abc&limit=20`).
4. **Standard error envelope:**
   ```json
   {
     "error": {
       "code": "OUT_OF_STOCK",
       "message": "Item is out of stock",
       "details": { "item_id": "MP-...", "qty_available": 0 },
       "request_id": "abc-123"
     }
   }
   ```
5. **Idempotency keys** for any state-changing operation (`Idempotency-Key` header).
6. **Auth headers:**
   - `Authorization: Bearer <jwt>` for user-authenticated calls
   - `X-API-Key: <key>` for service-to-service
7. **OpenAPI spec is the contract.** Generated TypeScript types for clients. CI fails if spec drifts from implementation.

### 11.3 Endpoint surface (full)

Grouped by domain. All require authentication unless marked `[public]`.

#### 11.3.1 Auth and user

```
POST   /v1/auth/otp/request          [public]   Request OTP for phone
POST   /v1/auth/otp/verify           [public]   Verify OTP, get tokens
POST   /v1/auth/refresh              [public]   Refresh access token
POST   /v1/auth/logout
GET    /v1/users/me
PATCH  /v1/users/me
DELETE /v1/users/me                              GDPR/DPDP delete
GET    /v1/users/me/addresses
POST   /v1/users/me/addresses
PATCH  /v1/users/me/addresses/:id
DELETE /v1/users/me/addresses/:id
```

#### 11.3.2 Location and discovery

```
POST   /v1/location/resolve          [public]   Resolve lat/lng → serviceability
GET    /v1/discovery/home                       Personalized home feed (categories, featured, banners)
GET    /v1/discovery/categories                 Category tree
GET    /v1/discovery/banners                    Promotional banners
```

#### 11.3.3 Catalog

```
GET    /v1/catalog/category/:slug              Items in category at anchored store
GET    /v1/catalog/search?q=...                Search across catalog
GET    /v1/catalog/products/:master_id         Product detail with store data
GET    /v1/catalog/products/:master_id/related Related/family products
```

#### 11.3.4 Cart

```
GET    /v1/cart                                Current cart
POST   /v1/cart/items                          Add item
PATCH  /v1/cart/items/:line_id                 Update qty
DELETE /v1/cart/items/:line_id
DELETE /v1/cart                                Clear cart
POST   /v1/cart/from-order/:order_id           Reorder (clone past order)
```

#### 11.3.5 Checkout

```
POST   /v1/checkout/preview                    Validate cart, show final breakdown
POST   /v1/checkout/create-payment             Create Razorpay order
POST   /v1/checkout/confirm                    Finalize after payment success
POST   /v1/checkout/cancel                     Cancel before placement
```

#### 11.3.6 Orders

```
GET    /v1/orders                              List user's orders
GET    /v1/orders/:order_id                    Order details
POST   /v1/orders/:order_id/cancel             Cancel (only in eligible states)
POST   /v1/orders/:order_id/rate               Rate the order
POST   /v1/orders/:order_id/issues             Report issue
POST   /v1/orders/:order_id/substitutions/:line_id   Customer's substitution decision
WS     /ws/orders/:order_id                    Live status updates
```

#### 11.3.7 Operator (supermarket dashboard)

```
GET    /v1/op/orders                           Active orders queue
GET    /v1/op/orders/:order_id
POST   /v1/op/orders/:order_id/accept
POST   /v1/op/orders/:order_id/reject
POST   /v1/op/orders/:order_id/assign-picker
POST   /v1/op/orders/:order_id/assign-rider
GET    /v1/op/items                            Catalog as seen by store
PATCH  /v1/op/items/:item_id                   Toggle visibility, override
GET    /v1/op/store                            Store config
PATCH  /v1/op/store                            Update hours, capacity, etc.
PATCH  /v1/op/store/polygon                    Edit service area
GET    /v1/op/analytics/today
GET    /v1/op/analytics/range?from=&to=
GET    /v1/op/routing-log                      Why orders went here / elsewhere
GET    /v1/op/staff                            List members
POST   /v1/op/staff                            Add picker/rider
DELETE /v1/op/staff/:user_id
GET    /v1/op/billing                          Subscription status, usage
POST   /v1/op/billing/upgrade                  Upgrade to paid tier
```

#### 11.3.8 Picker

```
GET    /v1/picker/orders                       Assigned orders
GET    /v1/picker/orders/:order_id             Item list with locations
POST   /v1/picker/orders/:order_id/lines/:line_id/found
POST   /v1/picker/orders/:order_id/lines/:line_id/not-found
POST   /v1/picker/orders/:order_id/lines/:line_id/substitute
POST   /v1/picker/orders/:order_id/ready
WS     /ws/picker                              Live order assignments
```

#### 11.3.9 Rider

```
GET    /v1/rider/availability
PATCH  /v1/rider/availability                  Set online/offline
GET    /v1/rider/assignments                   Current and queued
POST   /v1/rider/assignments/:id/pickup        Picked up from store
POST   /v1/rider/assignments/:id/arrived       At customer
POST   /v1/rider/assignments/:id/deliver       Delivery + OTP confirmation
POST   /v1/rider/assignments/:id/reject        Can't fulfill (returns to store)
POST   /v1/rider/assignments/:id/issue         Report problem
POST   /v1/rider/location                      Periodic GPS ping (background)
WS     /ws/rider                               Live assignments
```

#### 11.3.10 Onboarding (supermarket signup)

```
POST   /v1/onboarding/signup                   Initial signup
POST   /v1/onboarding/upload-gst               Upload GST certificate
POST   /v1/onboarding/extract-gst              AI extract from doc
POST   /v1/onboarding/complete-step            Progress through wizard
POST   /v1/onboarding/upload-items             Upload item list (CSV/Excel)
GET    /v1/onboarding/match-status             Catalog matching progress
POST   /v1/onboarding/finalize                 Provision tenant
```

#### 11.3.11 Admin (platform staff only)

```
GET    /v1/admin/tenants                       All tenants
POST   /v1/admin/tenants/:id/suspend
POST   /v1/admin/tenants/:id/reinstate
GET    /v1/admin/orders                        Cross-tenant orders
GET    /v1/admin/catalog/queue                 Moderation queue
POST   /v1/admin/catalog/master/:id/approve
POST   /v1/admin/catalog/master/:id/reject
POST   /v1/admin/catalog/master/:id/merge
GET    /v1/admin/users
POST   /v1/admin/users/:id/disable
GET    /v1/admin/health                        System health
```

#### 11.3.12 Webhooks (inbound)

```
POST   /webhooks/razorpay                      Payment events
POST   /webhooks/bridge/order-status           Bridge → Storefront updates
POST   /webhooks/bridge/stock-update
```

### 11.4 Caching strategy

| Data | Cache layer | TTL | Invalidation |
|---|---|---|---|
| Catalog (master) | Postgres + in-memory LRU | 5 min | On master update |
| Catalog (store listing) | Redis | 30 sec (hot), 5 min (cold) | On stock event from Bridge |
| Search results | Meilisearch native | — | On master/listing update |
| User profile | Redis | 1 hour | On profile update |
| Auth token validation | Redis | matches token TTL | On logout |
| Cart | Redis | session-bound | Explicit |
| Anchored store for session | Redis | session-bound | Explicit |
| Service polygons | In-memory (with watch) | 1 hour | On polygon update |

### 11.5 Rate limits

Per-user (authenticated):

| Endpoint group | Limit |
|---|---|
| Auth (OTP request) | 5 / hour / phone |
| Search | 60 / min |
| Read catalog | 300 / min |
| Cart writes | 60 / min |
| Checkout confirm | 5 / min |
| Orders/list | 30 / min |
| Other writes | 30 / min |

Per-IP (for unauthenticated):
- 100 requests / min total

Implemented via Redis token bucket. 429 response on exceed with `Retry-After` header.

### 11.6 WebSocket channels and auth lifecycle

Authenticated WS connections subscribe to channels:

- `order:<order_id>` — status updates for that order (subscriber must be the customer who placed it)
- `tenant:<tenant_id>:orders` — operator dashboard subscribes for live order arrival
- `picker:<user_id>` — assignments for that picker
- `rider:<user_id>` — assignments for that rider
- `user:<user_id>:auth` — receives `force_logout` and other auth-state messages (every authenticated client subscribes here automatically)

Auth on WS connect via JWT in query string or `Authorization` header during upgrade.

**Token refresh during open WebSocket connection.** The access token JWT expires every 15 minutes (Part 12.9). For long-lived connections (operator dashboard open all day, customer order tracking open while shopping), an expired access token must not silently invalidate the connection. The refresh-over-WS protocol:

```
Client opens WS with current access token in query string.
Server validates, accepts.

After ~14 minutes (1 minute before expiry), client sends:
  { "type": "auth.refresh", "refresh_token": "<refresh_jwt>" }

Server validates refresh token; if valid:
  - Issues new access token (15 min TTL)
  - Returns: { "type": "auth.refreshed", "access_token": "<new>", "expires_at": "..." }
  - Client updates its in-memory token; HTTP requests on the same client use the new token

If refresh fails (revoked, expired, etc.):
  - Returns: { "type": "auth.failed", "code": "REFRESH_REJECTED" }
  - Client must reconnect via full auth flow

Connection-level refresh enforcement:
  - Server tracks the access token's expires_at when accepting the connection
  - If 15 minutes pass without an auth.refresh frame, server sends 'auth.expired'
    and closes the connection (the client can immediately reconnect with a fresh token)
  - This prevents indefinite connections on stale credentials
```

**Force-logout propagation.** When a user is force-logged-out (Part 12.9), a message `{ "type": "force_logout" }` is published to `user:<user_id>:auth`. Every WS connection for that user receives it, drops the connection, and clears local credentials. See ADR-037.

### 11.7 Background jobs

Scheduled jobs run via BullMQ (Redis-backed):

| Job | Frequency | What it does |
|---|---|---|
| `cart-expire` | Every 5 min | Drops carts inactive for >2 hours |
| `payment-reconcile` | Every 15 min | Reconciles Razorpay vs platform records |
| `order-stale-check` | Every 5 min | Auto-cancels orders stuck in payment_pending >10 min |
| `daily-settlement` | 02:00 IST | End-of-day settlement per tenant |
| `subscription-billing` | 01:00 IST | Charge monthly fees to Razorpay subscriptions |
| `notification-retry` | Every 1 min | Retries failed notifications |
| `dedup-catalog` | 03:00 IST | Catalog dedup candidate generation |
| `velocity-class-recompute` | 04:00 IST | Recompute hot/warm/cold per item per tenant |
| `polygon-validate` | Daily | Sanity check service polygons |

### 11.8 Idempotency framework — unified specification

v3.0 had two parallel idempotency mechanisms (HTTP `Idempotency-Key` header for client requests; `event_id` keying for inbound `connector_app` events) without shared semantics. v4.0 unifies them.

**Single table:**

```sql
CREATE TABLE idempotency_record (
  scope TEXT NOT NULL,                  -- 'http_request' | 'inbound_event' | 'saga_start'
  key TEXT NOT NULL,                    -- the idempotency key
  tenant_id UUID,                       -- NULL for cross-tenant requests
  request_fingerprint TEXT,             -- SHA-256 of method+path+body for HTTP; event payload hash for events
  response_status INT,                  -- HTTP status of stored response
  response_body JSONB,                  -- replayed verbatim on duplicate
  state TEXT NOT NULL,                  -- in_progress | completed | failed
  expires_at TIMESTAMP NOT NULL,        -- record purged after this
  created_at TIMESTAMP NOT NULL DEFAULT NOW(),
  PRIMARY KEY (scope, key)
);

CREATE INDEX idx_idempotency_expires ON idempotency_record(expires_at);
```

**HTTP `Idempotency-Key` header rules:**

1. Required on: `POST /v1/checkout/confirm`, `POST /v1/checkout/cancel`, `POST /v1/orders/:id/cancel`, all rider-action endpoints (`/pickup`, `/arrived`, `/deliver`), all picker-action endpoints (`/found`, `/not-found`, `/substitute`, `/ready`).
2. Optional on: any other state-changing endpoint.
3. Format: opaque string ≤ 128 characters. Clients should generate UUIDv7.
4. **Replay semantics:** if a client retries with the same key:
   - If `state=in_progress`: return 409 with `Retry-After: 5` header.
   - If `state=completed` AND `request_fingerprint` matches: replay stored response verbatim (same status code, same body).
   - If `state=completed` AND `request_fingerprint` differs: return 422 with code `IDEMPOTENCY_KEY_REUSE`.
   - If `state=failed`: re-execute (failed responses are not replayed; the client may have learned something between attempts).
5. **TTL:** 24 hours for HTTP scope (long enough to cover device-offline retries; short enough to bound table growth).

**Inbound event `event_id` rules** (from `connector_app` to Bridge): unchanged from Part 7.1b, but now backed by the same table with `scope='inbound_event'` and TTL = 7 days.

**Saga start `idempotency_key` rules:** the saga runner uses `scope='saga_start'` to prevent duplicate saga starts when a client retries `POST /v1/checkout/confirm`. The HTTP idempotency record and the saga record share the same key when the HTTP handler initiates the saga; this avoids two parallel records for the same conceptual operation.

**Implementation note:** the framework is a single NestJS interceptor (`IdempotencyInterceptor`) and a single Postgres table. All scopes share one mechanism, one TTL policy module, one operations runbook. There is no per-feature reinvention.

### 11.9 Image and file uploads — unified service

v3.0 implied per-feature upload flows but never specified a unified API. v4.0 fixes this.

**Endpoint surface:**

```
POST   /v1/uploads/request      Get a pre-signed S3 PUT URL
POST   /v1/uploads/finalize     Confirm upload, kick off processing
GET    /v1/uploads/:id          Read upload metadata
DELETE /v1/uploads/:id          Soft-delete (creator-only)
```

**Flow:**

```
Client → POST /v1/uploads/request
        Body: { kind: 'product_image' | 'gst_cert' | 'magic_list' | ...
                content_type: 'image/jpeg',
                size_bytes: 1234567 }
Server validates kind (allow-list), size (per-kind limit), content_type (per-kind allow-list).
Server creates `upload` row (state='pending'), generates pre-signed S3 PUT URL (10 min TTL).
Returns: { upload_id, put_url, headers, expires_at }

Client → PUT to put_url with the file bytes
S3 stores at quickmart-uploads/<env>/<kind>/<upload_id>

Client → POST /v1/uploads/finalize { upload_id }
Server verifies object exists in S3, runs:
  - EXIF stripping (images): re-encode without metadata using sharp
  - Virus scan: ClamAV daemon running in cluster
  - Content-type sniff: actual bytes match claimed content_type
On success: state='ready'. On any failure: state='rejected' with reason; S3 object purged.
For 'product_image' and 'magic_list': also kicks off async derivative generation (thumbnails, OCR).

Client → GET /v1/uploads/:id
Returns: { id, kind, state, public_url, derivatives: [...] }
```

**Per-kind constraints:**

| Kind | Max size | Allowed content-types | Derivatives | Retention |
|---|---|---|---|---|
| `product_image` | 10 MB | image/jpeg, image/png, image/webp | 256w, 512w, 1024w | 7 years (catalog audit) |
| `custom_item_image` | 5 MB | image/jpeg, image/png, image/webp | 256w, 512w | Tenant lifetime |
| `gst_cert` | 20 MB | image/jpeg, application/pdf | None (raw stored, OCR text extracted) | 7 years (compliance) |
| `magic_list` | 15 MB | image/jpeg, image/png | None (OCR text extracted) | 30 days (then purged; results retained) |
| `delivery_proof` | 5 MB | image/jpeg | 256w | 90 days |
| `worksheet_filled` | 20 MB | image/jpeg, application/pdf | None (OCR + parse) | 7 years (compliance) |

**Storage:** S3 with object-level encryption (SSE-S3). Public URL is via CloudFront with signed URLs that expire in 24 hours; clients re-fetch when expired. Sensitive kinds (`gst_cert`, `worksheet_filled`) use signed URLs only — no public-CDN access.

**See ADR-039.**

### 11.10 Health checks and readiness

```
GET  /health                                   Liveness (always 200 if process is up)
GET  /readiness                                Readiness (200 only if DB, Redis, Bridge reachable)
GET  /metrics                                  Prometheus metrics (internal)
```

Kubernetes uses `/readiness` to gate traffic. Load balancers use `/health`.

---

## Part 12 — Authentication and Authorization

### 12.1 The four identity domains

The platform has four identity domains, each with distinct auth mechanisms:

#### Domain 1 — Customers

- **Identifier:** phone number (Indian mobile, 10 digits, +91 prefix).
- **Auth method:** OTP via SMS (MSG91) or WhatsApp (Twilio WhatsApp).
- **Token:** JWT, 15-minute access + 90-day refresh.
- **MFA:** none required for v1; optional fingerprint/biometric on device for app re-open.

#### Domain 2 — Supermarket staff (owner, manager, picker)

- **Identifier:** phone number for picker (frictionless on shared tablets); email/password for owner (web access).
- **Auth method:** OTP for phone-based; email/password + 2FA for owner.
- **Token:** JWT with `tenant_id` and `role` claims.
- **MFA:** TOTP required for owner role on first login from new device.

#### Domain 3 — Riders

- **Identifier:** phone number.
- **Auth method:** OTP. Plus a physical onboarding step (in-person verification at the supermarket).
- **Token:** JWT with `rider_id` and assigned `tenant_id` claims.

#### Domain 4 — Platform service auth (Bridge ↔ ERPNext)

- **Mechanism:** Frappe API Key + Secret per tenant.
- **Storage:** Encrypted in `tenant_config` table.
- **Rotation:** every 90 days (automated).

### 12.2 JWT structure

#### Access token (short-lived, 15 min)

```json
{
  "sub": "user-uuid",
  "iat": 1714400000,
  "exp": 1714400900,
  "jti": "token-uuid",
  "type": "access",
  "v": 1,
  "ctx": {
    "phone": "+919876543210",
    "memberships": [
      { "tenant_id": "QM-T-0042", "role": "customer", "active": true },
      { "tenant_id": "QM-T-0042", "role": "owner", "active": true }
    ]
  }
}
```

Memberships embedded for performance; refreshed when refresh token is exchanged.

#### Refresh token (long-lived, 90 days)

```json
{
  "sub": "user-uuid",
  "iat": 1714400000,
  "exp": 1722176000,
  "jti": "refresh-token-uuid",
  "type": "refresh",
  "device_id": "device-fingerprint"
}
```

Refresh tokens are stored server-side (Redis) keyed by `jti`. Logout revokes by deleting the entry.

### 12.3 OTP flow

```
1. POST /v1/auth/otp/request { phone: "+919876543210" }
2. Server: rate limit check (max 5/hour/phone)
3. Server: generate 6-digit OTP, hash, store in Redis with 5-min TTL
4. Server: send via MSG91 (SMS) or fallback to WhatsApp
5. Response: { request_id, expires_at }

6. POST /v1/auth/otp/verify { request_id, otp, device_id }
7. Server: fetch hash from Redis, verify
8. Server: find or create user record by phone
9. Server: issue access + refresh tokens
10. Response: { access_token, refresh_token, user }
```

OTP delivery fallback: if SMS fails 3 times in 1 hour for a phone, try WhatsApp. If both fail, suggest the customer support flow.

### 12.4 RBAC matrix

Role-based access control. The matrix is enforced at the API layer (NestJS guards).

| Role | Can do | Cannot do |
|---|---|---|
| `customer` | Browse, cart, place orders, view own orders, rate, manage own profile | Anything tenant-related, anything admin |
| `picker` | View assigned orders for their tenant, mark items found/substitute, complete orders | Cannot accept/reject orders, cannot edit catalog |
| `manager` | All picker actions + accept/reject orders + assign pickers/riders + view today's analytics | Cannot edit billing, cannot edit catalog masters |
| `owner` | All manager actions + edit store config + edit catalog visibility + manage staff + view full analytics + manage billing | Cannot access admin endpoints |
| `rider` | View own assignments, update status, deliver | Cannot see other riders, cannot edit anything |
| `platform_staff` | Read all tenant data + catalog moderation + tenant management | Cannot act on behalf of users |
| `platform_admin` | Everything platform_staff + tenant suspend/reinstate + billing overrides | — |

### 12.5 Authorization implementation

Each endpoint declares required permissions:

```typescript
@Controller('op/orders')
@UseGuards(JwtAuthGuard, TenantContextGuard, RbacGuard)
export class OperatorOrdersController {
  
  @Get()
  @RequirePermission('orders.read', { tenant_scoped: true })
  async listOrders(@CurrentTenant() tenantId: string) {
    return this.orders.listForTenant(tenantId);
  }
  
  @Post(':id/accept')
  @RequirePermission('orders.accept', { tenant_scoped: true })
  async acceptOrder(@Param('id') orderId: string, @CurrentTenant() tenantId: string) {
    return this.orders.accept(orderId, tenantId);
  }
}
```

`TenantContextGuard` extracts `tenant_id` from a header (`X-Tenant-ID`) or from the JWT membership. Validates the user has an active membership in that tenant.

`RbacGuard` checks the user's role within that tenant against the required permission.

### 12.6 Tenant context resolution

A user with multiple memberships (e.g., owner of two stores) selects the active tenant in the UI. The selected tenant is sent in `X-Tenant-ID` header on every request.

Server-side validation:
1. JWT contains list of memberships.
2. Header `X-Tenant-ID` must match one of the active memberships.
3. The matched membership's role determines permissions.

If header is missing or invalid → 403.

### 12.7 Service-to-service auth

#### Storefront ↔ Bridge

- Mutual TLS in production (cert-pinned).
- API key fallback for development.
- Internal-only network (private VPC, no public access).

#### Bridge ↔ ERPNext

- Frappe's API Key + Secret per tenant (`Authorization: token <key>:<secret>`).
- HTTP only between Bridge and ERPNext (private network).

#### `connector_app` ↔ Bridge (events)

- HMAC signature: ERPNext signs payload with shared secret; Bridge verifies.
- Bearer token in `Authorization: Bearer <token>` header.
- Replay protection: `X-Timestamp` header, reject if >5 min skew.

### 12.8 Password requirements (for owner email/password login)

- Minimum 12 characters
- At least 1 uppercase, 1 lowercase, 1 digit, 1 special
- Not in common-password blocklist (HIBP top 10000)
- Bcrypt hashed (cost 12)

Reset via email link with 30-min expiry.

### 12.9 Session management

| Type | Storage | Expiry |
|---|---|---|
| Access JWT | Client only (signed, contains `jti`) | 15 min |
| Refresh JWT | Client + Redis (jti) | 90 days |
| Web session (owner portal) | HttpOnly secure cookie + Redis | 8 hours |

**Force-logout-all-devices** (per ADR-037) requires server-side enforcement, since stateless JWT alone cannot be revoked. The mechanism:

1. **Refresh-token revocation by user.** Every refresh token's `jti` is stored in Redis at `refresh:active:<user_id>` (a Redis set). Force-logout clears this set; subsequent refresh attempts return 401 because the `jti` is no longer in the active set.
2. **Access-token blocklist.** Force-logout writes `{user_id, revoked_at}` to `auth:revoked:<user_id>` in Redis with TTL = 15 minutes (the access token TTL). Every authenticated request checks this key — if present and the token's `iat < revoked_at`, the request is rejected with 401. This adds one Redis GET per request, which is acceptable (sub-millisecond at scale).
3. **WebSocket connection drop.** A `force_logout` message is published on `user:<user_id>:auth`; every active WS connection for that user receives it, closes, and the client clears credentials (Part 11.6).

After 15 minutes, the access-token blocklist key expires automatically — by then any token issued before the revocation has expired anyway, so the blocklist serves only as a TTL bridge.

**Logout flow** (single device): revoke this device's refresh token's `jti` (remove from `refresh:active:<user_id>`); push `force_logout` to that connection's WS only (not the user-wide channel).

**Logout-all-devices flow** (admin / suspected compromise): clear all entries in `refresh:active:<user_id>`; write `auth:revoked:<user_id>` with TTL=15min; broadcast `force_logout` to `user:<user_id>:auth`.

**Cost analysis.** At 100 RPS authenticated traffic, the per-request Redis GET adds ~50K ops/sec to Redis. A modest Redis instance handles 10× that. The latency impact (sub-ms) is invisible to users. The cost is justified by the security guarantee.

### 12.10 Account deletion (DPDP compliance)

`DELETE /v1/users/me` triggers:
1. User confirms via OTP.
2. User's PII is anonymized (name, phone, email replaced with hashed placeholders).
3. Order history retained (anonymized) for accounting/audit (legally required).
4. User cannot log in again with the same phone for 30 days (cooling period).
5. Audit log entry created.

ERPNext-side: `Customer` records are anonymized via Bridge call.

---

## Part 13 — The Customer App

### 13.1 Tech and platform

- **Mobile:** Flutter, single codebase iOS + Android.
- **Web:** Next.js PWA (mobile-first, responsive). Shares no code with Flutter; uses same backend.
- **State management (Flutter):** Riverpod (decided per ADR-032). The "Riverpod or BLoC" hedge in v3.0 is closed. All three Flutter apps (Customer, Picker, Rider) use Riverpod. Switching mid-build is a refactor; the decision is made now.
- **Local storage:** Drift (SQLite wrapper) for offline cache, `flutter_secure_storage` for tokens.
- **Image caching:** `cached_network_image` package.
- **Push notifications:** Firebase Cloud Messaging plus polling fallback for OEM-battery-managed devices (Part 18.8).
- **Maps:** `flutter_map` with MapmyIndia tile server.
- **Networking:** `dio` with interceptors for auth, retry, idempotency-key generation.
- **Analytics:** PostHog Flutter SDK (matches platform analytics choice).

### 13.2 Screens (full inventory)

Each screen lists its purpose and primary backend calls. Detailed UX design lives in Figma.

| ID | Screen | Purpose | Backend |
|---|---|---|---|
| C-01 | Splash | App load, auth check | — |
| C-02 | Onboarding (first-run) | Brief intro, location request | — |
| C-03 | Phone entry | Login start | `POST /auth/otp/request` |
| C-04 | OTP entry | Verify | `POST /auth/otp/verify` |
| C-05 | Location resolve | Detect/enter address | `POST /location/resolve` |
| C-06 | Home | Categories, banners, "order again" | `GET /discovery/home` |
| C-07 | Category list | All categories tree | `GET /discovery/categories` |
| C-08 | Category browse | Items in category | `GET /catalog/category/:slug` |
| C-09 | Search | Type + autocomplete + results | `GET /catalog/search` |
| C-10 | Product detail | Full info, qty stepper | `GET /catalog/products/:id` |
| C-11 | Cart | Items, totals, edit | `GET /cart` |
| C-12 | Address picker | Choose delivery address | `GET /users/me/addresses` |
| C-13 | Address add/edit | Map + form | — |
| C-14 | Checkout | Summary, payment method | `POST /checkout/preview` |
| C-15 | Payment (Razorpay) | Embedded Razorpay flow | `POST /checkout/create-payment` |
| C-16 | Order confirmed | Success animation, ETA | `POST /checkout/confirm` |
| C-17 | Order tracking | Status timeline, rider info | `GET /orders/:id` + `WS /ws/orders/:id` |
| C-18 | Substitution decision | Modal during picking | `POST /orders/:id/substitutions/:line_id` |
| C-19 | Order detail | Past order details | `GET /orders/:id` |
| C-20 | Order list | History | `GET /orders` |
| C-21 | Reorder confirmation | Confirm cart from past order | `POST /cart/from-order/:id` |
| C-22 | Rate order | Stars + comments | `POST /orders/:id/rate` |
| C-23 | Profile | Name, phone, addresses, settings | `GET /users/me` |
| C-24 | Help / FAQ | Static content + chat | — |
| C-25 | Order issue | Report problem | `POST /orders/:id/issues` |
| C-26 | About / Legal | T&C, privacy | — |
| C-27 | Out-of-area | "We don't deliver here yet" + email signup | — |

### 13.3 Navigation structure

```
Bottom tabs:
  ├── Home (C-06)
  ├── Categories (C-07)
  ├── Search (C-09)
  ├── Cart (C-11)  [shows badge with item count]
  └── Profile (C-23)

From Home:
  → Category browse (C-08)
  → Product detail (C-10)
  → Search (C-09)
  → Order again (C-21)
  → Active order banner (C-17)

From Profile:
  → Orders (C-20)
  → Addresses
  → Help (C-24)
  → Logout
```

Active order tracker is a persistent banner at the top of any screen if an order is in progress.

### 13.4 State and data flow

```
UI Layer (Widgets)
    ↓ reads
State (Riverpod providers)
    ↓ uses
Repositories (Cart, Catalog, Orders, etc.)
    ↓ calls
API Client (HTTP/WS)
    ↓ talks to
Backend (Storefront API)
```

Each repository:
- Has its own cache (Drift / in-memory).
- Handles offline gracefully (returns last-known data with `staleness` flag).
- Manages retries.

### 13.5 Offline behavior

The customer app must remain functional when network is poor:

- **Catalog browsing:** previously-loaded categories/products viewable offline.
- **Cart:** maintained in local storage even offline; syncs to server on reconnect.
- **Search:** works only online (requires backend).
- **Order placement:** requires network.
- **Order tracking:** last known status shown; "checking for updates..." banner.

Network state is monitored continuously. Auth tokens are refreshed eagerly on reconnect.

### 13.6 Performance targets

| Metric | Target |
|---|---|
| App cold start to home screen | <2 sec on mid-tier Android |
| Home feed time-to-first-render | <500 ms (cached) |
| Search response | <300 ms (server-side) |
| Add to cart action | <200 ms perceived (optimistic UI) |
| Image load (cached) | <50 ms |
| Order placement (post-payment) | <2 sec |

### 13.7 Push notifications

| Trigger | Title | Body | Action |
|---|---|---|---|
| Order confirmed | "Order placed" | "Your order is being prepared. ETA 35 min." | Open order tracking |
| Picker started | "Your order is being packed" | — | Open order tracking |
| Substitution proposed | "Quick decision needed" | "We're out of X. Substitute with Y?" | Open substitution screen |
| Out for delivery | "Out for delivery" | "Arriving in 12 min." | Open order tracking |
| Delivered | "Delivered!" | "Enjoy your order. Tap to rate." | Open rating |
| Order cancelled | "Order cancelled" | "Refund initiated." | Open order detail |

### 13.8 Localization

- v1: English only.
- v1.5 (3 months post-launch): Malayalam.
- v2: Hindi, Tamil.

i18n setup from day 1 using Flutter's `intl` package + ARB files. Hardcoded strings forbidden; lint rule enforces.

### 13.9 Accessibility

- All interactive elements have semantic labels.
- Color contrast ≥ 4.5:1 (WCAG AA).
- Tap targets ≥ 44×44 px.
- Screen reader tested (VoiceOver, TalkBack).
- Font scaling honored (no fixed font sizes).

### 13.10 Analytics events

Tracked via PostHog or Mixpanel:

| Event | Properties |
|---|---|
| `app_opened` | source (cold/warm), version |
| `auth_started` | — |
| `auth_completed` | duration_ms |
| `home_viewed` | anchor_tenant_id |
| `category_viewed` | category_id, position |
| `product_viewed` | master_id, source (search/browse/related) |
| `cart_item_added` | master_id, qty, cart_total |
| `cart_item_removed` | master_id |
| `checkout_started` | cart_total, item_count |
| `payment_started` | amount, method |
| `payment_completed` | amount, method, duration_ms |
| `order_placed` | order_id, total |
| `order_delivered` | order_id, time_to_deliver |
| `order_cancelled` | order_id, reason, stage |
| `order_rated` | order_id, rating |
| `app_backgrounded` | screen, session_duration |

PII (phone, name, address) never sent to analytics.

---

## Part 14 — Supermarket-Side Apps

The supermarket-facing surface has four distinct applications. They share auth and the Storefront API but serve different roles.

### 14.1 Overview

| App | Audience | Form factor | Tech |
|---|---|---|---|
| Onboarding Wizard (S1) | New supermarket owner | Web (mobile-first) | Next.js |
| Operator Dashboard (S2) | Manager / Owner during operations | Web/PWA, tablet-friendly | Next.js |
| Picker App (S3) | Picker staff | Mobile (Android) | Flutter |
| Owner Portal (S4) | Owner for analytics, billing | Web | Next.js |

S1 is one-time. S2 and S3 are daily-use. S4 is occasional.

### 14.2 The Onboarding Wizard

#### 14.2.1 Purpose

Migrates a non-technical supermarket owner from their existing legacy software (InfoSHOPPE / Marg / Tally) to a fully-configured ERPNext instance. AI-assisted throughout. The migration is run as a Fowler-style displacement (Part 4.9), not a cutover: parallel run, reconciliation gate, Legacy Mimic, and a 30-day rollback window.

#### 14.2.1a An honest timing budget

v2.0 of this document promised "15–25 minutes." That number was the *wizard interaction time* and excluded the work that actually takes time. v3.0 separates the two:

| Component | Realistic time | Who does it |
|---|---|---|
| Pre-flight (Act 0) — hardware checks | 5–10 min | Owner + onboarding specialist |
| Wizard interaction time (Acts 1–5) | 20–30 min | Owner |
| Async catalog matching (Act 3 background) | 2–48 hours | Pipeline (owner waits) |
| Owner-side data preparation for Act 4 (collecting bank statements, supplier ledgers, stock value) | 1–4 hours | Owner, possibly with their accountant |
| Parallel run period (Acts 5b → Act 6) | 7 days minimum | Owner (5 min/day dual entry) |
| Reconciliation gate (Act 6) | 30 min if clean, 1–2 hours if remediation | Owner + onboarding specialist |
| **Calendar time, signup → live storefront** | **8–14 days typical** | |

This is the honest number. R-01 (4-hour onboarding for messy data) is preserved in the Risk Register as a real risk for stores with poor legacy data. The wizard advertises "20 minutes of your time today, then about a week of light parallel running" — which is true and survives contact with reality.

#### 14.2.2 Flow (the seven acts)

**Act 0 — Pre-flight (5–10 min, before any data is touched)**

This act is new in v3.0. Per Part 4.9.6, hardware compatibility is verified BEFORE the wizard starts. The full hardware pre-flight (printer, scanner, scale, cash drawer, network) must pass before Act 1 unlocks. If any check fails, the wizard refuses to proceed and connects the owner to an onboarding specialist who handles driver/firmware remediation. The result is persisted as `tenant.hardware_profile`.

End: hardware is verified to work end-to-end. Onboarding can proceed without the failure mode of "we did 25 minutes of data entry and then the printer didn't work."

**Act 1 — Tell me about your shop (2–3 min)**

Single screen, conversational. Inputs:
- Shop name
- City/area (auto-detected from IP, confirmed)
- GST certificate upload (optional but strongly recommended)
- Owner phone (for OTP)

AI (Gemini) does:
- OCR + extraction of GSTIN, PAN, legal name, address from the certificate.
- Detects state code, defaults country=India, currency=INR, fiscal year=April–March.

End: tenant provisioned with status=trial, `parallel_run_mode=true`. Owner can log into operator dashboard.

**Act 2 — How big is your shop (3–4 min)**

Conversational with illustrations:
- Number of stock locations (warehouses)
- Number of billing counters (POS profiles)
- Separate damaged-goods area? (default: yes, hidden warehouse)
- Helper staff at counter? (defer if "just me")
- Operating hours (per day-of-week, per Part 3.9 model)

End: warehouses, POS profiles, and `tenant_hours` rows created.

**Act 3 — Bring in your products (mostly async)**

Owner uploads item list (Excel / CSV / photo of register). Three branches:
- **Clean file:** preview → AI category + HSN inference → owner confirms in batches → import.
- **Messy file:** AI cleanup pass (dedup, missing fields, suggest HSN) → review queue → import with flags for later cleanup.
- **No file:** offer 100-item starter pack of common Indian groceries; let owner add items at counter as they sell.

This step is interruptible. Processing happens in background (catalog matching pipeline from [Part 8.7](#87-store-onboarding-catalog-matching-pipeline)). Owner gets notified when review queue is ready. **The wizard can advance to Act 4 while Act 3 is still running** — they are decoupled. Test sales (Act 5) require Act 3 to be at least partially populated; the wizard tracks this dependency.

End: items imported, store_listings created, master matches done. (Async; may complete hours after the owner moves on.)

**Act 4 — Opening balances, properly (30–60 min, with prep)**

This act is rewritten in v3.0. v2.0's framing ("Cash in till? Anyone owe you money?") was reductive and produced wrong opening books for any GST-registered store, which surfaced as compliance failures on the next return cycle.

Opening balances for a real GST-registered Indian retail business require:

| Bucket | What goes in | Why |
|---|---|---|
| **Cash and bank** | Cash in till, petty cash float, each bank account separately | Distinct ledgers; bank reconciliation depends on accuracy |
| **Stock with HSN breakdown** | Stock value grouped by HSN code | Required for Input Tax Credit eligibility on opening stock |
| **Accounts receivable** | List of customers who owe money, with GSTIN if B2B | Needed for AR aging; B2B AR requires GSTIN for ITC reconciliation |
| **Accounts payable** | List of suppliers owed money, with GSTIN | Same — supplier GSTINs required for GSTR-2B reconciliation |
| **Capital and loans** | Owner's capital, partner capital, secured loans, unsecured loans | These are equity / liability sides of the balance sheet — wrong here means trial balance won't tie |
| **Fixed assets** | Equipment, vehicles, leasehold improvements with cost and accumulated depreciation | Required for accurate P&L and asset register |
| **Provisions** | Outstanding tax liabilities (GST, TDS), salary payable, electricity etc. | Common at financial year boundaries |

The wizard does NOT try to collect all of this in 5 minutes. It proceeds in three sub-phases:

1. **Pre-Act 4 worksheet (5 min in wizard, 1–4 hours offline).** The wizard generates a printable worksheet customized to the store's setup (e.g., "list each bank account and its current balance"). The owner takes this away — possibly to their accountant — and fills it. The wizard can be paused here for days; this is expected.
2. **Worksheet upload and AI parse (10 min wizard time).** The owner uploads filled worksheet (photo of paper, scanned PDF, or filled Excel). Gemini extracts each line with a confidence score. Low-confidence lines surface for owner confirmation.
3. **Translation to ERPNext entries (15 min wizard time, mostly automatic).** The platform translates the parsed worksheet into:
   - Journal Entry for opening balances (capital + cash + bank + provisions)
   - Stock Reconciliation entries grouped by HSN
   - Customer master entries with opening AR balances
   - Supplier master entries with opening AP balances
   - Fixed Asset records with opening WDV
  
   Each generated entry is shown to the owner with a plain-language summary ("This says: ₹2.5 lakh of stock at GST 18%, ₹1.8 lakh at GST 5%"). Owner confirms in batches.

If the owner cannot or will not engage with this level of detail, the wizard offers a "rough start" mode that uses simplified opening balances with explicit warnings: "These books are incomplete. Your accountant should add the missing detail within 30 days, or your first GST return will need manual correction." This is an opt-in degraded mode, not the default.

End: store has opening books that, when reconciled in Act 6, will tie to the legacy system's trial balance.

**Act 5 — Test sale (2 min, the celebration)**

Walk through one complete fake transaction at the POS. Confirms accounting is wired up end-to-end. Hardware was already verified in Act 0; this is the integration check across POS → ERPNext → ledger.

End: owner has done a real-feeling transaction. The store enters parallel-run mode (Part 4.9.2) — both InfoSHOPPE and the platform are running. Wizard pauses for 7 days minimum.

**Act 6 — Reconciliation gate (30 min, non-skippable)**

This act is new in v3.0. Per Part 4.9.3, the wizard does not declare onboarding complete until the platform's books match the legacy system's books to within tolerance. The gate runs three checks:

1. Trial balance match (≤0.5% variance from legacy TB).
2. Stock count match (top 30 SKUs by value, ≥95% match).
3. GST output match (10 sample invoices, 100% match on HSN/rate/amount).

If the gate passes, the store exits `parallel_run_mode` (the dual-entry burden ends), the rollback window begins counting down (30 days remaining), and the storefront activation prompt becomes available. If the gate fails, a remediation sub-flow runs with the onboarding specialist; the gate retries until it passes.

End: onboarding genuinely complete. Books are demonstrably correct. The platform has earned the right to be the system of record.

#### 14.2.3 UX principles (binding)

1. One question per screen on mobile, max three on desktop.
2. Conversational language, never jargon. "Stock locations" not "warehouses." "Counter" not "POS terminal." "Bill" not "invoice."
3. Defaults invisible but viewable on demand ("Why these settings?" link).
4. Auto-save every step. Resumable from exact point.
5. Progress shown as story (✓ Setting up your shop → Mapping space → ...), never percentage.
6. AI assistance proactive: when AI infers something, show it confirmed not requested. ("I see your shop is in Perumbavoor — switch to a different location?")
7. Errors are coaching, not judgment. "That GST number doesn't look right — should be 15 characters. Want to upload the certificate instead?" not "Invalid GSTIN format."
8. **The reconciliation gate is celebrated, not feared.** When Act 6 passes, the platform says "Your books match. You're free of InfoSHOPPE." That is the actual milestone.

#### 14.2.4 Backend interactions and form state machine

**Form state machine (XState).** The onboarding wizard is a long, branchy, interruptible flow. v3.0 left the form state implicit; v4.0 specifies it as an XState machine because the wizard is a textbook fit for that abstraction.

```
Top-level machine (per onboarding session):
  states:
    pre_flight       (Act 0)
    company_setup    (Act 1)
    catalog_load     (Act 2)
    pricing_review   (Act 3)
    opening_balance  (Act 4)
    storefront_setup (Act 5)
    reconciliation   (Act 6)
    completed
    abandoned

Each Act has its own substate machine with idle/in_progress/saving/error/done states.
```

Why XState matters here: Act 4 (opening balances) has a 1–4 hour gap between "wizard generates worksheet" and "owner returns with filled worksheet" — possibly across days. The state machine persists across that gap; a magic-link resume puts the owner back exactly where they left off, with all entered data intact.

**Persistence and autosave:**

- Every state transition is persisted to `onboarding_session` table within 5 seconds via debounced autosave. The autosave is silent (no toast) and indicated by a small "Saved 3 sec ago" badge in the wizard header.
- Form field changes within a state autosave on blur and on every 5-second tick while the field has uncommitted changes.
- All Act 4 worksheet uploads, AI parse results, and intermediate "I'll come back to this" states persist server-side keyed by `onboarding_session_id`.

**Magic-link resume:**

- When the owner clicks "I'll finish later" or simply closes the browser, the wizard sends them an email/SMS with a one-time link valid for 7 days.
- Clicking the link drops them at the exact state they left, with all entered data present. No re-login needed (the link is the login).
- After 7 days unused, the link expires; the owner can request a new one via the dashboard or the wizard's "Resume my onboarding" landing page.

**Endpoint surface:**

| Step | Endpoint |
|---|---|
| Pre-flight start | `POST /v1/onboarding/preflight` |
| Pre-flight check result | `POST /v1/onboarding/preflight/result` |
| Initial signup | `POST /v1/onboarding/signup` |
| Upload GST cert | `POST /v1/onboarding/upload-gst` (uses unified upload service, Part 11.9) |
| Trigger AI extract | `POST /v1/onboarding/extract-gst` |
| Save step data | `POST /v1/onboarding/complete-step` |
| Get session state | `GET /v1/onboarding/session` |
| Update transient form state (autosave) | `PATCH /v1/onboarding/session/draft` |
| Upload items | `POST /v1/onboarding/upload-items` |
| Poll match status | `GET /v1/onboarding/match-status` |
| Generate opening-balance worksheet | `POST /v1/onboarding/worksheet/generate` |
| Upload filled worksheet | `POST /v1/onboarding/worksheet/upload` |
| Parse worksheet (Gemini) | `POST /v1/onboarding/worksheet/parse` |
| Confirm opening balances | `POST /v1/onboarding/balances/confirm` |
| Finalize Acts 1–5 | `POST /v1/onboarding/finalize-initial` |
| Run reconciliation gate | `POST /v1/onboarding/reconcile/run` |
| Mark gate passed | `POST /v1/onboarding/reconcile/pass` |
| Initiate rollback | `POST /v1/onboarding/rollback` |
| Request resume link | `POST /v1/onboarding/resume-link` |

The Tenant Provisioning Service (running as the Provisioning Module per Part 21.9) is invoked by `finalize-initial` and does heavy work asynchronously. The Reconciliation service (Part 4.9.7) handles the gate.

**Form library inside each Act:** React Hook Form + Zod for validation. Zod schemas double as TypeScript types and runtime validators. Server endpoints share the same Zod schemas via the `api-types` package — one definition, validated client and server.

#### 14.2.5 Post-onboarding "first week" companion

While the store is in parallel-run mode, the operator dashboard shows a daily reconciliation surface:

- Day 1: "How was your first day? Did totals match?" — daily reconciliation report (Part 4.9.2) is the headline.
- Day 3: "Most stores see ~99% match by Day 3. Want help with the differences?"
- Day 7: "Ready for the reconciliation gate? Let's run it." (Triggers Act 6.)
- After Act 6 passes: "Onboarding done. Want to enable app delivery?" (Triggers storefront activation, 14.2.6.)
- End of month 1: AI summary — "You billed ₹X this month. Top item: ___. Your GST return is ready to file."

The first week is no longer a passive nudge sequence — it is the parallel-run discipline in friendly clothing.

#### 14.2.6 Activating the storefront layer

The migrator and the customer-facing storefront are decoupled. After Act 6 (reconciliation gate) passes:

- Owner has a fully working ERPNext + POS for in-person billing.
- Storefront activation is a separate opt-in step ("Enable app delivery").
- Activation prerequisites — explicitly defined, not aspirational:
  - Reconciliation gate (Act 6) passed.
  - Stock confidence (Part 3.10) ≥ 0.7 across at least 80% of active SKUs (i.e., the store knows its stock).
  - Operating hours (Part 3.9) configured, including delivery hours.
  - Service polygon drawn and confirmed (Part 10.4).
  - At least one picker user enrolled.
  - At least one rider user enrolled OR third-party fleet integration configured.
- A test order flow runs (the platform places a synthetic order, watches it travel through pick → pack → deliver) before going live.
- "Clean" was undefined in v2.0. v3.0 defines it as the explicit checklist above. The storefront cannot be activated until each item is true; the dashboard shows progress as a checklist rather than a date.

### 14.3 The Operator Dashboard

#### 14.3.1 Purpose

The day-to-day interface for the manager and owner during shop hours. Built for tablet first (most stores have a tablet at the front desk), works on desktop.

> **This part describes the Phase 1 minimum viable subset.** The full target — covering ~50 reports, the complete entry-workflow surface, the smart search bar, and interactive tutorials — is described in Part 15 (Extended Operator Dashboard). Read Part 14.3 to understand what ships first; read Part 15 to understand what the dashboard becomes by Phase 4.

#### 14.3.2 Screens

| ID | Screen | Purpose |
|---|---|---|
| O-01 | Today's overview | KPIs: orders today, revenue, pending |
| O-02 | Orders queue | Live list of incoming orders |
| O-03 | Order detail | View, accept/reject, assign |
| O-04 | Items / catalog | Toggle visibility, override |
| O-05 | Item detail | Edit per-store overrides |
| O-06 | Store settings | Hours, capacity, polygon |
| O-07 | Service polygon editor | Map UI for delivery area |
| O-08 | Staff management | Add/remove pickers, riders |
| O-09 | Routing log | Why orders went here / elsewhere |
| O-10 | Daily settlement | Today's payout, breakdown |
| O-11 | Subscription / billing | Tier, quota, upgrade |
| O-12 | Help / Support | Tickets, FAQ |

#### 14.3.3 Real-time order arrival

The Orders Queue (O-02) uses WebSockets:

- New order → animated row appears, audible chime + visual flash.
- Acceptance window: 60 seconds (configurable). After timeout, order is auto-rejected and re-routed.
- Manager can accept, reject (with reason), or pause new orders for 30 min.

#### 14.3.4 Pause/resume

A prominent button: "Pause new orders." Reasons:
- Lunch break
- Power cut
- Out of riders
- Just busy

Customer app shows the store as temporarily unavailable. Routing engine excludes paused stores. Resume is one tap.

#### 14.3.5 Item visibility controls

Owner can:
- Toggle individual items off (out of stock by hand)
- Toggle category off
- Set per-item delivery instructions
- Override master image (for items where their pack differs)

Changes propagate to customer app within 5 minutes via Bridge sync.

### 14.4 The Picker App

#### 14.4.1 Purpose

Mobile app used by store staff to physically pick items off shelves and pack orders.

#### 14.4.2 Form factor

- Android-first (cheap tablets).
- Designed for one-handed use (picker holds basket).
- Big buttons, large text.
- Minimal navigation depth (≤2 levels).

#### 14.4.3 Screens

| ID | Screen | Purpose |
|---|---|---|
| P-01 | Login | Phone OTP |
| P-02 | Order list | Assigned orders, sorted by ETA |
| P-03 | Order pick screen | Item list with checkboxes |
| P-04 | Item detail | Photo, location, qty needed |
| P-05 | Substitution screen | Choose alternative |
| P-06 | Not found confirmation | Confirm before notifying customer |
| P-07 | Pack/seal screen | Final confirmation |
| P-08 | Hand to rider | Confirm rider pickup |

#### 14.4.4 Picking flow

```
1. Picker opens P-02. Sees "Order #12 — 8 items — ETA 18 min."
2. Tap → P-03. Items grouped by aisle/category for efficient walking.
3. Each item shows: photo, name, qty, shelf hint (if known).
4. Picker scans barcode → auto-marks "found."
   OR
   Picker taps "found" if no scan.
5. If item not on shelf: tap "not on shelf" → P-05 (substitution).
6. P-05: shows top 3 substitution candidates (same category, same family).
   Picker selects → customer is asked via push.
7. After all items handled → P-07. Confirms total. Marks ready.
8. P-08: rider arrives → picker confirms handoff.
```

#### 14.4.5 Substitution candidates

Computed by the Storefront API:
1. Same `family_id` (different size, different variant).
2. Same `category_id` + same brand.
3. Same `category_id`, different brand (last resort).

Filtered by current stock at the store. Top 3 shown to picker.

#### 14.4.6 Weighing-station integration (via `store-edge-service`)

For stores with fresh produce / loose items, hardware integration is consumed via `store-edge-service` (Part 5.6 / ADR-034) — the picker app does NOT have its own scale drivers.

- Picker app supports **price-embedded barcode parsing** (EAN-13 with prefix 20–29). Parsing logic is in a shared TypeScript package (`packages/barcode-parsing`) used by both the picker app and `store-edge-service`. The parser is one source of truth.
- When the picker scans a price-embedded barcode (the scanner is HID, so the app receives keystrokes directly), it parses PLU + weight + price and auto-fills the line.
- For weight entries that need a live scale reading, the picker app calls `store-edge-service` over the LAN: `GET http://store-edge.local/scales/<scale_id>/current` returns the current per-kg rate and any pending tare/weight reading. WebSocket subscription is also available for live updating.
- For stores without networked scales, the picker manually enters weight; price computed from the item's per-kg rate from the local catalog cache.
- LAN unavailability falls back to manual entry; a banner indicates the store's edge service is unreachable.

#### 14.4.7 Offline support

Picker app must work in poor network:
- Order list cached locally on assignment.
- Pick actions queued locally; synced when network returns.
- Visual indicator when offline.
- Substitution proposals queue but don't fire to customer until online.

#### 14.4.8 Performance metrics tracked per picker

- Items per hour
- Substitution rate
- Time per order
- Errors (post-delivery customer complaints linked to mis-picks)

These feed back into staff performance views in O-08 (manager only, not used punitively in v1).

### 14.5 The Owner Portal

#### 14.5.1 Purpose

A web app for the owner to view financials, manage subscription, see analytics. Used weekly/monthly, not daily.

#### 14.5.2 Screens

| ID | Screen | Purpose |
|---|---|---|
| W-01 | Dashboard | Revenue, orders, top items, top customers (this month) |
| W-02 | Sales analytics | Charts, time-series, comparisons |
| W-03 | Inventory analytics | Stock-outs, slow movers, reorder suggestions |
| W-04 | Customer list | Repeat customers (anonymized for privacy in v1) |
| W-05 | Settlements | Daily payouts, per-order breakdown |
| W-06 | Subscription | Tier, billing history, quota |
| W-07 | Staff performance | Picker/rider metrics |
| W-08 | Marketing (v2) | Send offers to repeat customers |
| W-09 | Reports / exports | Download CSV/PDF reports |
| W-10 | Settings | Branding, business info |
| W-11 | Support | Tickets |

#### 14.5.3 Read patterns

Owner Portal is **read-heavy**. Queries hit pre-computed materialized views (refreshed nightly) for analytics. Real-time data (today's revenue) hits live tables.

Standard reports (P&L, GST summary, stock valuation) link to ERPNext's native reports, opened in iframe within the portal so the owner doesn't leave the platform UI.

#### 14.5.4 Direct ERPNext access (advanced)

For accountants and CAs who need it, the owner can grant a third-party user direct ERPNext access via a separate URL (`erp-direct.qm.example/krishna`). Access is read-mostly, restricted by ERPNext role permissions. Audited.

This is not advertised; only available on request.

---

---

## Part 15 — The Extended Operator Dashboard

### 15.1 Why this exists as a separate part

Part 14 (Supermarket-Side Apps) describes the Operator Dashboard at a thin level — a dozen or so screens covering app-order operations, store settings, and basic analytics. That description is appropriate for the storefront-and-delivery side of the business, but it does not capture what an operator dashboard for an Indian supermarket actually has to be.

A real Kerala supermarket runs on roughly forty distinct daily-and-weekly reports plus a dozen operational entry workflows, all of which the legacy software the platform is replacing (InfoSHOPPE 8i, Marg, Tally retail) provides as a coherent menu. Owners and managers spend hours a week in these reports.

If the platform's operator dashboard does not cover a useful subset of this surface, owners will keep their old software open in another window and use the platform only for app deliveries. That breaks the migration thesis.

#### 15.1a How v3.0 frames this — earn retirement, don't chase parity

v2.0 framed Part 15's goal as covering all ~50 legacy reports — which is the Feature Parity anti-pattern Fowler/Cartwright/Horn/Lewis explicitly warn against (https://martinfowler.com/articles/patterns-legacy-displacement/feature-parity.html). The trap: agreeing the "as-is" feature list is itself a huge effort, the list grows in scope, and the eventual cutover is forever-delayed because some niche report isn't matched yet.

v3.0 reframes the goal as **earned retirement, per report**:

1. **Phase 1 ships the top-10 reports and entry workflows** — chosen by usage telemetry from the first 3 pilot stores' legacy software. These are the reports owners actually open daily. The list is empirical, not aspirational.
2. **Each remaining report gets a status flag**: `unsupported` (legacy stays the source), `mimic` (Legacy Mimic produces it from platform data per Part 4.9.4), or `native` (re-implemented in the dashboard with a richer UI).
3. **A report graduates from `unsupported` → `mimic` → `native` only when usage data shows it's worth the work.** A report that nobody opens in 60 days of pilot stays `unsupported` and the platform doesn't build it.
4. **The retirement criterion is per consumer, not per report.** When the last accountant who depends on InfoSHOPPE's day-end Z report opts out (because the platform's version is good enough), that mimic can be deprecated. Until then, it stays.

This means Part 15 does not commit to all 50 reports as a build target. It commits to a measurement infrastructure that makes the right ten obvious, plus a Legacy Mimic for everything else, plus a deliberate prioritization process for promoting reports from mimic to native. The build plan (Part 23) is updated accordingly.

This is recorded as **ADR-020 (revised)** in Appendix B.

### 15.2 What the dashboard is, conceptually

The Extended Operator Dashboard is the daily home base for an owner or manager who is not at the billing counter. From this dashboard they reach every operational report, every entry workflow, every analytic, every setting. The POS (Part 5) is for cashiers; the operator dashboard is for everyone else.

The dashboard is a web application (Next.js PWA, tablet-friendly per Part 14.3.1) that authenticates via the standard owner-or-manager role, identifies the current tenant, and exposes the report-and-action catalog scoped to that tenant. It reads from the same ERPNext instance that the POS writes to, through the Bridge. It does not write directly to ERPNext for entry workflows — those go through the Bridge for the same reasons articulated in Part 7.

The dashboard absorbs and replaces the twelve-screen description in Part 14.3. Part 14.3 should be treated as the Phase 1 minimum viable subset; this part describes the trajectory.

### 15.3 The report taxonomy

The dashboard exposes reports in seven groups, mirroring the structure that legacy Indian retail software has converged on over decades. The groupings are deliberate — they match the muscle memory of the people who'll use the dashboard. **Per 15.1a, only a subset of these are built natively in v1; the rest are served as Legacy Mimic exports.**

**Sales reports (current day and historical).** Daily Sales is the landing report — total revenue today, count of bills, average bill value, top items. It expands into views by counter, by salesman, by item group, by category, by individual item, by time-of-day. A Cash Denomination report shows the breakdown of cash collected (notes and coins) for end-of-day reconciliation. A Cash Denomination Currencywise report breaks this down further when foreign currency or non-cash modes are involved. A Sales Performance report compares today/this-week/this-month against the same period last year. A Sales/Profit Ratio shows margin per group and per item. Previous Sales gives historical access to all of the above for any past date or date range.

**Repack and transfer reports.** Transfer In Summary, Transfer In Detailed, and Transfer In Billwise show stock movements into a warehouse, at three levels of granularity. Transfer Out Billwise and Transfer Out Itemwise are the outgoing equivalents. Repack Itemwise shows items that have been repackaged (e.g., bulk dal split into 1kg packs) with the original-vs-new linkage maintained for inventory accuracy.

**Sales return reports.** Billwise Sales Return shows returns by original bill. Groupwise, Categorywise, and Itemwise variants show returns aggregated for trend analysis.

**Purchase reports.** Invoice Wise Report shows purchases by supplier invoice. Itemwise Report Detailed shows purchases by item. Damaged Items Report tracks goods received damaged. Cheque Due tracks supplier payments coming up. Purchase Summary and Purchase Register are the summary and detail views of the purchase ledger. Average Purchase Report — Itemwise and Average Purchase Report — Groupwise show moving averages useful for reorder decisions. Incomplete Purchase Entries flags purchases that don't reconcile against an invoice. Average Sales Report — Group and Average Sales Report — Single Item give the demand-side equivalent. Suppliers Reporting List is the supplier ledger. Invoice Wise Report — Split is for invoices that span multiple receipts. Purchase Discount tracks discounts received from suppliers. Input Tax Details shows GST input credit by purchase. Transfer In Reports cross-references purchase to warehouse transfers. Doubtful Purchase Entries flags entries the system thinks may be erroneous (duplicates, suspicious values, mismatched HSN); this is a meaningful workflow item, not just a report.

**Purchase return reports.** Invoice Wise Report and Purchase Return Register cover the return-ledger views. Itemwise Report and Purchase Return Report show returns by item and a summary. Untallied Purchase Returns flags returns that don't reconcile against an original purchase — a workflow that owners actively use to chase suppliers.

**Purchase order reports.** Invoicewise and Itemwise — straightforward.

**GST and tax reports.** This is the largest group and the one with the highest stakes for compliance. Purchase and P/Returns shows GST on purchases and purchase returns. Input GST Details breaks input credit by HSN and tax rate. Tax % wise Purchase Details groups purchases by tax rate. Date wise Purchase Summary groups by date. Form 52 (Purchase) is a Kerala-specific historical compliance form that some accountants still want; it should be available, even if rarely used. Tax % wise Purchase Returns and Purchase Return I/P Tax Report cover returns. Output GST Details is the sales-side equivalent. Tax Groupwise Sales Details, Form 52 (Sales), Tax % wise Sales Return, and Sales Return O/P Report continue the sales side. Billwise Sales with HSN Code is the line-item-with-HSN view useful for GST filings. HSN Code Wise Transactions aggregates by HSN. Supplier/Tax wise Purchase Summary cross-references supplier and tax rate.

#### 15.3a Build prioritization (replaces v2.0's "build them all" approach)

The starter native-build set for Phase 1 — chosen as the irreducible minimum based on what owners cannot work without:

- Daily Sales (landing report)
- Cash Denomination
- Day-End Process (workflow, not strictly a report)
- Billwise Sales with HSN Code
- Output GST Details
- Input GST Details
- Purchase Register
- Stock summary (current state)
- Doubtful Purchase Entries (because it's a workflow with cash-flow consequences)
- Sales Return Itemwise

Everything else starts as Legacy Mimic. The dashboard surfaces a "Reports we don't have natively yet" list with a one-click "ask us to add it" button; the click is logged. Reports with >5 clicks across pilot stores in 30 days move into the native build queue.

### 15.4 Entry workflows

The dashboard also hosts the entry workflows that legacy software exposes through its Entries menu:

Purchase entry, modification, cancellation, and bill printing. Purchase return entry, modification, cancellation, and printing. Transfer In entry, modification, and cancellation. Damages entry, modification, and cancellation.

These are existing ERPNext capabilities (Purchase Receipt, Purchase Invoice, Stock Entry doctypes). The dashboard wraps them in an interface that matches the muscle memory of the legacy software — for instance, "Damages Entry" maps to a Stock Entry of type "Material Issue" against a damages-write-off warehouse, but the operator sees it as "Damages Entry" with the input fields in the order they expect. The Bridge translates between the dashboard's UI model and ERPNext's underlying doctype model.

Day-End Process is a critical workflow that legacy software handles as a single button. The dashboard provides this: a day-end-close action that reconciles cash counted vs cash expected, posts the day's POS Closing Voucher, runs end-of-day reports, optionally emails them to the owner, and locks the day's transactions against further modification. This is one button. It calls a saga that runs the underlying steps atomically.

### 15.5 The smart search bar

A dashboard with fifty-plus reports plus dozens of entry workflows plus ten settings screens is unsearchable by menu navigation alone. The smart search bar is the primary navigation tool, not a fallback.

The user types things like "yesterday's sales by Ramesh," "GST return form 52," "atta sales last month," "incomplete purchases," "doubtful entries this week," or "എങ്ങനെ damage entry ചേർക്കാം" (Malayalam-English mix: how to add a damage entry). The search bar returns ranked options: matching reports, matching action screens, matching tutorial steps, and matching specific records (a specific bill, a specific item, a specific customer).

This is **not** primarily an LLM call. It is structured retrieval over a curated index of every feature, report, action, and entity in the dashboard, with synonyms, phrasings, and Malayalam/Hindi translations baked in.

The index is built from a feature catalog maintained as part of the dashboard's source code. Every report has metadata: canonical name, aliases (English, Malayalam, Hindi), common phrasings ("today's revenue" → Daily Sales), parent group, deep-link URL. Every entry workflow has the same. Every setting has the same. The catalog is the single source of truth for what the dashboard exposes; the search index is rebuilt from it on every deployment.

**Synonym ownership and review.** Synonyms are content artifacts, not code. They live in `packages/search-synonyms/` versioned with the dashboard. Each synonym entry has a canonical English term, Malayalam translation, Hindi translation, common phrasings, and a `last_reviewed_at` field. The onboarding team owns this package — they are closest to the language pilot stores actually use. Engineering owns the schema, the build pipeline that compiles the synonyms into the Meilisearch synonyms config, and the measurement loop.

**Measurement loop (closes the v3.0 gap).** Every search query is logged with `{query, top_result_score, clicked_result_position, gemini_fallback_invoked}`. A weekly report shows: queries that fall through to Gemini fallback (these are missing synonyms), queries where the user clicks position 3+ (these are mis-ranked), queries with no click (these are unsatisfied). The onboarding team reviews this report and proposes synonym/ranking adjustments. Without this loop, the synonym set rots; with it, it improves.

Search uses **Meilisearch** with typo tolerance, synonym expansion, and weighted ranking that prefers actions over reports when the query is verb-led ("add damages") and prefers reports when the query is noun-led ("damages report").

For queries the index doesn't match well (low ranking confidence on the top result, or no result at all), the dashboard falls back to a Gemini Flash call. Gemini receives the user's query plus the full feature catalog and is asked to map the query to the closest matching feature. The 90%+ synonym hit rate quoted in v3.0 was aspirational; the actual rate is a measured KPI tracked in the weekly report. Until the rate is validated by pilot data, the cost projection for Gemini fallback is `(daily_query_count × 0.5) × $0.0001` — a generous overestimate for budgeting.

Result entries are clickable. A search for "atta sales last month" returns the Itemwise Sales report with a deep link that pre-applies the filter: item-name contains "atta", date range = last 30 days. The user clicks once and sees the report.

The search bar is keyboard-accessible (Ctrl+K opens it from any screen) and is the dashboard's most-used interaction after the home screen.

### 15.6 Interactive tutorials

Non-technical owners learn the dashboard not by reading documentation but by being shown how. The tutorial system delivers this.

Each feature in the dashboard has an associated tour — a sequence of steps where the dashboard highlights specific UI elements, displays explanatory text, and optionally waits for the user to perform an action before advancing. Tours are triggered three ways: by the user clicking a "Show me how" button on any feature; by the search bar when the user's query matches a tutorial topic ("how do I add a damage entry"); or proactively by the dashboard when it detects the user is exploring a feature for the first time.

The tutorial library is built on **Shepherd.js** (the standard open-source library for product tours; alternatives are Driver.js or Intro.js — Shepherd.js is recommended for its mature handling of scroll, focus, and modal interactions). Tours are stored as data, not code: each tour is a JSON document listing steps, each step has a CSS or aria selector for the target element, the explanatory text in English/Malayalam/Hindi, the advancement rule (auto-advance after delay, advance on user click, advance after user performs the expected action), and any preconditions (e.g., "skip this step if the user has already added a customer this session").

The tour authoring workflow is a build-time concern. A new feature ships with its tour. The tour file is part of the feature's PRD/FEATURE.md per the Documentation Protocol (Part 29). An internal admin UI allows non-engineering staff (the onboarding team) to edit tour text and translations without code changes; structural changes (new step, new selector) go through a normal PR.

Tours are versioned per feature, so a UI change that breaks a tour selector triggers a tour update in the same PR. CI checks include a "every feature has a tour" lint rule and a periodic synthetic monitor that walks each tour to verify selectors still match.

The first tour every new owner sees is the **post-onboarding companion tour** — a five-minute walk through the dashboard's main areas that runs automatically on first dashboard visit after onboarding completes. It's the bridge from the wizard (Part 14.2) to the dashboard, ensuring the owner doesn't land on the home screen and feel lost.

### 15.7 Layout and navigation

The dashboard's home screen has four zones.

**The KPI zone at the top** shows today's revenue, today's bill count, today's app-order count, today's average margin, and any urgent alerts (low stock items, suppliers with payments due, unfiled GST returns). KPIs are tappable and link to the detailed report.

**The action zone in the upper-middle** has the half-dozen most-frequent operations as large tappable cards: New Purchase Entry, Day-End Process, Damages Entry, Stock Reconciliation, View Pending Orders, Print Today's Reports.

**The smart search bar** anchored at the top center, always accessible from any screen via Ctrl+K.

**The full menu in the side panel**, organized by the seven report groups plus Entries, Settings, and Help. Always visible on tablet and desktop; collapsed on mobile.

The seven report groups in the side panel exactly match the structure described in Part 15.3, in that order. Owners coming from legacy software can navigate by muscle memory if they prefer the menu over search.

### 15.8 Personalization

Each user's most-frequent actions and reports are tracked locally and surface as "recently used" and "frequently used" sections on the home screen. After a few weeks of use, the home screen reflects what that specific owner actually does, rather than the generic top-level structure.

Pinned reports — a user can pin any report to the home screen for one-click access. Common pins: Daily Sales, Damages Entry, GST Sales report.

Multi-tenant context — owners with multiple stores see a tenant switcher prominently at the top, and the entire dashboard scope (KPIs, search results, tutorials) follows the active tenant.

### 15.9 Performance targets

The dashboard's performance targets are tighter than the customer app's because operators use it dozens of times a day:

The home screen renders in under one second on a mid-tier tablet over 4G. The KPI zone shows last-known cached values immediately and refreshes asynchronously.

The smart search bar returns results in under 200ms for the indexed cases. The Gemini Flash fallback completes in under 1.5 seconds.

Any individual report renders its first batch of rows in under 1.5 seconds. Report queries that exceed this go through pagination automatically, with subsequent pages loading on demand.

Tour activation is instant — no perceptible delay between clicking "Show me how" and the first highlight appearing.

### 15.10 Build phasing

The Extended Operator Dashboard does not ship in one piece. It builds incrementally across phases.

**Phase 1** ships the basic dashboard from Part 14.3 — orders queue, accept/reject, basic store settings, the home screen shell. This is enough for the first 3-7 pilot stores who are mostly testing the migrator and POS.

**Phase 2** adds the most-used reports and entry workflows: Daily Sales, Previous Sales, Sales Return, basic Purchase, basic GST. The smart search bar ships in Phase 2 in basic form (Meilisearch only, no Gemini fallback) covering the reports that exist by then.

**Phase 3** adds the rest of the report taxonomy — the deeper Purchase reports including Doubtful Entries and Untallied Purchase Returns, the full GST surface including Form 52, Repack/Transfer reports, Sales Performance, advanced analytics. The Gemini Flash fallback in the search bar ships here once there's enough surface to need it.

**Phase 4** adds the tutorial system (Shepherd.js integration, the tour-authoring workflow, the first 30 tours covering the most-used features), the personalization layer (recently-used, pinned reports), and multi-tenant context for chain owners.

**Phase 5+** is polish and depth — adding tours for remaining features, refining search synonyms based on actual queries, adding tenant-specific personalization (machine-learning-driven home screen ordering, for instance — though this is v2 territory).

### 15.11 Build-vs-buy considerations

The dashboard is custom-built, not bought. Several reasons.

Off-the-shelf admin dashboards (Retool, Appsmith) work for generic CRUD but cannot handle the specific InfoSHOPPE-style report taxonomy without massive customization that defeats the purpose. The cost of fitting Retool to this is greater than building purpose-built screens.

ERPNext's native UI is the wrong fit at the other extreme — generic, framework-driven, feels like enterprise software, which is exactly what the target users are running away from.

The smart search bar approach (Meilisearch + curated index + Gemini fallback) is custom because no off-the-shelf product covers this combination, but each piece is mature open-source.

The tutorial system uses Shepherd.js because no off-the-shelf product tour SaaS (Userpilot, Pendo, Appcues) handles multi-language tours with the cost-and-control profile a small team needs. Shepherd.js is open-source, well-maintained, and covers 95% of what the paid alternatives offer.

### 15.12 Relationship to other parts

The dashboard reads from ERPNext through the Bridge (Part 7). It does not call ERPNext directly; the Bridge mediates per the architectural invariant in Part 2.4.

The dashboard's entry workflows (Purchase Entry, Damages Entry, etc.) write to ERPNext through the Bridge. The Bridge's existing per-tenant rate limiting and retry semantics apply unchanged.

The dashboard's smart search reads from Meilisearch (Part 22), which is part of the standard platform stack.

The dashboard's tutorials are defined in the Documentation Protocol's FEATURE.md template (Part 29), which has a section for "interactive tour definition." Authoring a feature includes authoring its tour.

The POS (Part 5) and the dashboard share authentication, tenant context, and a common visual language but are separate codebases with separate deployment cadences. A POS update does not require a dashboard update and vice versa.

### 15.13 Tech specification

The dashboard is the most important UI on the platform — operators use it dozens of times a day, every day. Tech choices are explicit, not deferred:

- **Framework:** Next.js 14+ with the App Router. Server Components for the report-rendering surfaces (heavy data, low interactivity); Client Components for the search bar, polygon editor, real-time order arrival, and form-heavy entry workflows.
- **Server state:** TanStack Query (React Query). All Bridge-mediated reads go through TanStack Query with explicit staleness budgets per resource. WebSocket pushes invalidate the relevant query keys.
- **Client state:** Zustand for cross-component UI state (open modals, sidebar collapsed, tenant switcher). Avoid Redux — the operator dashboard's state isn't large enough to justify the boilerplate.
- **Forms:** React Hook Form with Zod resolvers. Every form (purchase entry, opening balance, damages entry, polygon editor metadata) uses the same validation pipeline. No ad-hoc useState forms.
- **Tables:** TanStack Table with virtualization (`@tanstack/react-virtual`). Reports with 100K+ rows render the visible window only; pagination is server-side via cursor (Bridge accepts `?cursor=...&limit=...` on every report endpoint).
- **Charts:** Recharts for standard charts; Tremor blocks for KPI cards. Both are OSS and lightweight.
- **Maps (polygon editor):** Mapbox GL JS via `react-map-gl`. Polygon drawing via `mapbox-gl-draw`. See §15.15 for the editor design.
- **Date/time:** `date-fns` (smaller than Moment, tree-shakeable, IST-aware via `formatInTimeZone`).
- **Styling:** Tailwind CSS with the platform design tokens (Part 22.7). The `@theme` extension imports tokens generated by Style Dictionary, ensuring the dashboard stays visually consistent with the customer app.
- **i18n:** `next-intl`, with translation files under `apps/operator-dashboard/messages/{en,ml,hi}/*.json`. Translation keys hierarchical by feature; CI enforces every key has all three languages before merge.
- **Real-time:** Socket.io client connected to the Storefront API's `tenant:<tenant_id>:orders` channel (Part 11.6).

### 15.14 Accessibility

The dashboard meets WCAG 2.2 AA. Operators include older owners, staff with imperfect vision, and users in noisy/distracting store environments — accessibility is not optional.

**Concrete commitments:**

- **Color contrast ≥ 4.5:1** for all text; ≥ 3:1 for large text and meaningful UI elements. Validated by automated axe-core scan in CI.
- **Keyboard navigation** for every action. The smart search bar, the side menu, the order accept/reject buttons, the form inputs, the polygon editor — every interaction completes without a mouse. Focus order is logical (top to bottom, left to right). Focus indicators are visible (custom Tailwind ring, not the default outline).
- **Screen reader support.** Tested with NVDA (Windows) and TalkBack (Android tablet) on every screen. ARIA labels for icon-only buttons, ARIA live regions for real-time order arrival ("New order: ₹450, customer Krishna at 10 Main Street"), proper landmark roles.
- **Reduced motion.** `prefers-reduced-motion` is honored — animation on order arrival becomes a static badge; toasts replace slide-ins.
- **Font scaling.** All text uses `rem` units; the dashboard layout reflows up to 200% browser zoom without horizontal scroll on the home screen and core report screens.
- **High-contrast mode.** Optional toggle in user preferences; uses a separate Tailwind theme variant tested against the same WCAG targets but with starker contrast (8:1+).
- **Touch targets** ≥ 44×44 px for tablet; the dashboard is tablet-first and many actions are tapped, not clicked.

CI gates: axe-core run on every changed page, with zero violations required for merge.

### 15.15 Service polygon editor (O-07)

The polygon editor is a non-trivial UI deserving explicit specification, not "Map UI for delivery area" as a one-line summary.

**Capabilities:**

- Render the current polygon on a Mapbox GL JS map centered on the store location.
- Allow draw mode: click-click-click-double-click to create a polygon; drag to move vertices; click on an edge to insert a new vertex; click on a vertex to delete (with confirmation if it would create a degenerate polygon).
- Allow "draw a circle" shortcut: pick a center, drag a radius, the editor produces a 24-vertex circular polygon as the starting point. The default polygon at provisioning is a 3 km circle.
- Preview the area in km², the estimated road-network reachability via OSRM, and the count of pincodes the polygon covers (informational — for the owner to sanity-check coverage).
- Snap-to-road option: the editor calls Mapbox Map Matching to align polygon edges to the road network (avoids polygons crossing through buildings or rivers).
- Validation: polygons must be non-self-intersecting (Turf.js `booleanValid`), simply-connected (no holes), within 50 km maximum span (sanity check against absurd polygons), and at least 0.5 km² in area.
- Save: the polygon is sent to the Bridge (`PATCH /v1/op/store/polygon`) which updates `tenant.service_polygon` (PostGIS GEOGRAPHY POLYGON). Saves are version-stamped; the previous polygon is retained in `tenant_polygon_history` for one rollback.

**Interaction model:**

- The editor opens in "view" mode showing the current polygon. Clicking "Edit" enables draw/move/delete handlers.
- Edits are local until Save; the user can discard changes via "Cancel."
- Visual feedback while editing: vertices show as draggable circles; the polygon fill changes opacity to indicate "unsaved." Validation errors display inline with the offending vertex highlighted.
- Mobile / small-tablet UX: the editor still works, but the validation panel collapses to a bottom sheet to preserve screen real estate.

**Edge cases handled:**

- Overlapping with another tenant's polygon: not blocked (multiple stores can serve the same area), but a non-blocking informational note appears: "This area is also served by Krishna and Devi stores."
- Polygon entirely outside the city's pincode set: warning, not error — some stores serve cross-city customers intentionally.
- Polygon enclosing zero pincodes: hard error.

**Performance:** the editor must render and remain interactive on a Lenovo Tab M9 (Android tablet, mid-tier) with a polygon up to 200 vertices. Large polygons get a "simplify" suggestion (Turf.js `simplify` with tolerance proportional to area).

## Part 16 — The Delivery Layer

### 16.1 Model

The platform does **not** operate its own delivery fleet. Delivery is the supermarket's responsibility, with two operational modes:

**Mode A: Owned riders.** The supermarket has 1–N delivery staff (employees or contractors). They use the Rider App (D1).

**Mode B: On-demand third-party.** The supermarket integrates with Borzo, Porter, Dunzo for Business, etc. The Rider App is not used; the platform calls the third-party API to summon a rider.

A store can use both modes — own riders by default, third-party for overflow.

### 16.2 The Rider App (D1)

#### 16.2.1 Tech

- Flutter (Android-first; iOS deferred per ADR — see §16.7).
- Riverpod for state management (consistent with all Flutter apps per ADR-032).
- **Foreground service for location** (Android 12+ requires this; see §16.2.4). Notification channel `delivery_active` is persistent during an active assignment.
- Optimized for low-spec phones: target Android 9+, 2 GB RAM. APK split per ABI (`arm64-v8a`, `armeabi-v7a`) to stay under 30 MB per device.
- Crash reporting: Sentry Flutter SDK.
- Build channels: internal (debug + symbol upload), beta (staged-rollout 10%), production.

#### 16.2.2 Screens

| ID | Screen | Purpose |
|---|---|---|
| R-00 | Permission onboarding | OEM-specific permission walkthrough (see §16.2.4) |
| R-01 | Login | Phone OTP |
| R-02 | Status toggle | Online / Offline switch |
| R-03 | Assignment list | Current + queued |
| R-04 | Assignment detail | Pickup + drop info |
| R-05 | Navigation | Map with route (deeplinks Google Maps) |
| R-06 | At store | Confirm pickup with photo |
| R-07 | At customer | OTP entry for delivery |
| R-08 | Delivered | Success, next assignment |
| R-09 | Issue | Customer not reachable, address wrong, etc. |
| R-10 | Earnings | Today's earnings (informational; settled by store) |
| R-11 | Profile | Documents, contact |

#### 16.2.3 Assignment lifecycle

```
assigned → accepted → picked_up → en_route → arrived → delivered
                                                       OR
                              → returned (customer not found, etc.)
```

Each transition emits an event consumed by Storefront and Bridge. Each transition is an idempotent endpoint (Part 11.8); the rider's tap that fires the transition includes a client-generated `Idempotency-Key` so a tap-tap-tap-while-offline doesn't double-emit.

#### 16.2.4 Location tracking — architecture corrected for Android reality

v3.0 said "GPS pinged every 30 sec while assignment is active. Background mode: continues even with app closed." On modern Android (12+), this requires:

1. **A foreground service of type `location`** declared in the manifest with `FOREGROUND_SERVICE_TYPE_LOCATION`. Android 14 narrowed this further; the manifest declaration is required and Play Store policy demands a documented reason.
2. **`ACCESS_FINE_LOCATION` runtime permission** plus **`ACCESS_BACKGROUND_LOCATION`** (which on Android 11+ requires a separate permission flow that lands on Settings, not an in-app dialog).
3. **OEM-specific battery-management exemption**, because Xiaomi/MIUI, OPPO/ColorOS, Vivo/FuntouchOS, Realme/RealmeUI, OnePlus/OxygenOS, and Samsung's "Sleeping Apps" all aggressively kill background services regardless of foreground-service classification. These phones dominate tier-2/3 India where the target rider lives.

**Implementation:**

- `flutter_background_service` runs a foreground service with a persistent low-priority notification ("Quickmart Rider — On Assignment"). The notification is required by Android; the app cannot hide it.
- The service polls `Geolocator.getCurrentPosition` with `accuracy: best` every 30 seconds during active assignment; pings every 2 minutes when stationary (vector magnitude < 5m delta over last 3 samples).
- Location pings are buffered locally (SQLite) and POSTed to `POST /v1/rider/location` in batches of up to 10. Network failure: keep buffering; replay on reconnect with timestamps preserved.
- The service stops when the rider toggles offline or the assignment completes. It does not run when there's no active assignment — battery cost matters.
- Location data is deleted from server 24 hours after delivery (Part 16.2.5).

**OEM permission onboarding flow (R-00).** The first time the rider toggles online, the app detects the device manufacturer (`DeviceInfoPlugin`) and shows a manufacturer-specific guide:

- **Xiaomi/Redmi (MIUI):** "Battery saver → Quickmart Rider → No restrictions. AutoStart → Allow."
- **OPPO/Realme:** "Battery → App battery management → Quickmart Rider → Allow background activity."
- **Vivo:** "Battery → Background power consumption management → Allow Quickmart Rider."
- **OnePlus:** "Battery → Background app management → Quickmart Rider → Don't optimize."
- **Samsung:** "Device care → Battery → Background usage limits → Sleeping apps → remove Quickmart."

Each step is a screenshot-illustrated walkthrough. The app cannot programmatically grant these permissions; it must teach the rider to grant them. After the walkthrough, the app verifies battery-restriction state via `Settings.Global.getInt('app_standby_enabled')` and similar best-effort checks; if it can confirm the exemption, the rider proceeds to R-01. If not (most cases — the system APIs to verify this are partial), the app shows a "We'll watch your background performance and remind you if assignments aren't being received."

**Server-side liveness check.** A scheduled job (`rider-liveness-check`, every 2 minutes) checks each online rider's last location ping. If a rider is supposed to be on an active assignment but hasn't pinged in 5+ minutes, the operator dashboard (Part 14.3 / Part 15) flashes a yellow indicator on that rider; if 10+ minutes, the assignment is automatically returned to the dispatch pool (so a different rider can be assigned). The rider is also pushed an FCM message ("We've lost track of you — please reopen the app").

#### 16.2.5 Proof of delivery — HOTP-based OTP (per ADR-036)

A 4-digit OTP is generated and verified using HOTP (RFC 4226) with per-order seeds.

**Setup at order placement:**

1. Server generates a 32-byte random seed `S` per order.
2. Server stores `(order_id, hotp_seed=S, hotp_counter=0)` in the orders table.
3. Server pushes the seed to the customer app over the authenticated `order:<order_id>` WebSocket channel (TLS-protected) and to the rider app (via assignment payload, also TLS).
4. Both clients store the seed in their local SQLite, encrypted with the platform's secure-storage key.

**OTP display:**

- Customer app displays `HOTP(S, 0)` on R-07 (the customer's "your OTP for delivery" screen).
- Rider app, on tapping "I'm at the customer," prompts for OTP entry and validates against `HOTP(S, 0)` locally — no network needed.
- After successful validation, rider app POSTs `/v1/rider/assignments/:id/deliver` with the HOTP value; server validates against its own `HOTP(S, hotp_counter)`, then increments `hotp_counter` to 1. Re-deliveries (rare; usually rider taps "delivered" and then the customer disputes) require a fresh OTP at counter 1, which the customer app derives on demand.

**Order edit handling.** If the order is edited between assignment and delivery (substitution accepted, item removed), the saga increments `hotp_counter` and pushes the updated counter to both client apps. The OTP both apps display is `HOTP(S, current_counter)` — they both move in lockstep. If a client is offline during the increment, on reconnect they sync their counter from the server before showing OTP.

**Fallback if customer can't share OTP** (offline, lost phone): photo of bag at door + GPS proof. Rider app captures both, uploads to `delivery_proof` upload kind (Part 11.9), marks delivery as "proof_alternate." Operator approves on the dashboard.

**Why HOTP and not TOTP:** TOTP requires synchronized clocks. Rider phones in tier-2/3 India often have clock drift of minutes. HOTP uses an integer counter, removing the clock dependency.

### 16.3 Third-party fleet integration

For Borzo (canonical example), the integration:

1. Store enables third-party fallback in O-06.
2. When an order is ready and no own rider is available within X minutes, Storefront calls Borzo's API:
   ```
   POST https://api.borzo.com/v2/order
   {
     pickup: { address, lat, lng, contact },
     dropoff: { address, lat, lng, contact, otp },
     ...
   }
   ```
3. Borzo assigns a driver, returns tracking URL.
4. Tracking URL is shown to customer in their order tracking screen.
5. On Borzo webhook (delivered), order is finalized.

Each provider is a pluggable module (`DeliveryProvider` interface).

```typescript
interface DeliveryProvider {
  readonly name: string;
  createAssignment(params: AssignmentParams): Promise<AssignmentRef>;
  cancelAssignment(ref: AssignmentRef): Promise<void>;
  getAssignmentStatus(ref: AssignmentRef): Promise<AssignmentStatus>;
  handleWebhook(payload: unknown): Promise<DomainEvent[]>;
}
```

Implementations: `OwnRiderProvider`, `BorzoProvider`, `PorterProvider`, etc.

### 16.4 Rider auth and onboarding

Riders are added by the store owner via O-08:
1. Owner inputs rider's phone, name, vehicle type.
2. Optional: upload license, ID, photo (for owner's records, not platform's).
3. Rider receives SMS with login link.
4. Rider downloads Rider App, OTPs in.
5. Rider's TenantMembership is created with `role=rider`.

Riders have memberships scoped to specific tenants. A rider can be associated with multiple stores (uncommon but supported).

### 16.5 Earnings and payouts

The platform does **not** handle rider payments. Store and rider have their own arrangement. The Rider App's "earnings" screen is informational (count of deliveries × per-delivery rate the store sets), but settlement is between the store and rider directly.

This is an explicit choice: handling rider payroll would require labor compliance (PF, ESI) the platform is not equipped for in v1.

### 16.6 Multi-rider dispatch (per-store)

When a store has multiple riders, the operator dashboard shows:
- All available riders with current status (idle/on-delivery)
- Each rider's current location
- Manual assignment (default) or auto-assignment (round-robin)

For v1, default to manual. Auto-dispatch is v2 with simple algorithms (nearest-idle-rider).

### 16.7 iOS Rider app — deferral logic

iOS Rider app is deferred to v2. The deferral is principled, not an oversight:

- **Target rider phone:** in tier-2/3 India, riders almost universally use Android — Redmi, Realme, Vivo, Samsung, mostly under ₹15,000. iPhone usage among delivery riders is below 1% in Kerala pilot data.
- **iOS background location story:** stricter than Android in some ways (`UIBackgroundModes location`, "Always" permission, system-imposed throttling) and looser in others (no OEM battery management theatre). Neither story is the engineering blocker — the user base is.
- **Re-evaluation criterion:** when iOS rider phone share exceeds 10% in any pilot city, prioritize iOS rider app for the next quarter. Until then, riders with iPhones use the SMS+WhatsApp assignment notification flow and a web-based assignment view (a stripped-down PWA) as the iOS-friendly stopgap. This stopgap is part of v1 so iOS riders aren't locked out, but it's clearly the lower-fidelity experience.

The Customer App and Picker App ship for both iOS and Android from v1 — those user populations include iPhone users (urban customers, store owners' kids who run pickers, etc.). Only the Rider App is Android-first.

### 16.8 Hardware integration: the store-edge-service

The Rider App does NOT directly integrate with in-store hardware (scales, scanners, printers). All in-store hardware lives behind the `store-edge-service` (see Part 5.6 in the POS section and ADR-034) which the POS, the Picker App, and any future in-store apps consume via a stable HTTP/WS contract. This eliminates the v3.0 duplication where both POS and Picker App had separate scale-driver code paths.

---

## Part 17 — Payments and Settlement

### 17.1 Payment flow overview

```
Customer pays → Razorpay → Razorpay Route splits → 
   ├── Supermarket's bank account (most of the amount)
   └── Quickmart's bank account (platform fee, if any)
```

For free tier (100 orders limit), no platform fee on individual orders. Supermarkets pay subscription fee separately.

For paid tier, no platform fee on orders either — just the flat monthly subscription.

### 17.2 Razorpay setup

Each supermarket onboards as a **Linked Account** under Quickmart's Razorpay account using **Razorpay Route**. Onboarding fields:

- Business name, GSTIN, PAN
- Bank account (account number, IFSC, holder name)
- Verification documents (handled by Razorpay)

Once verified (1–3 business days), the supermarket can accept payments.

### 17.3 Payment modes accepted

| Mode | Notes |
|---|---|
| UPI | Default; cheapest fees |
| Card (Credit/Debit) | Higher fees |
| Net banking | Available |
| Wallet (Paytm, etc.) | Available |
| COD (Cash on Delivery) | Handled outside Razorpay; collected by rider |

Razorpay fees (illustrative; verify current rates):
- UPI: 0% under ₹2,000; 0.4% above
- Card: 2%+
- Net banking: 1.95%
- Wallet: 2%

The supermarket bears these fees (deducted at settlement). Communicate this in onboarding.

### 17.4 The order payment flow

```
1. Customer at checkout (C-14) → POST /v1/checkout/preview
   Server: validates cart, runs routing, returns final breakdown:
     { subtotal, gst, delivery_fee, total, anchored_store_id }

2. Customer hits Pay → POST /v1/checkout/create-payment
   Server: creates Razorpay Order via API:
     POST https://api.razorpay.com/v1/orders
     {
       amount: total_in_paise,
       currency: "INR",
       receipt: platform_order_id,
       notes: { ... },
       transfers: [
         {
           account: linked_account_id_of_store,
           amount: store_amount_in_paise,
           currency: "INR",
           on_hold: 0,
         }
       ]
     }
   Server: returns { razorpay_order_id, key_id }

3. Customer App: invokes Razorpay SDK with razorpay_order_id.
   Razorpay shows UPI/card UI. Customer pays.
   On success: Razorpay returns { payment_id, signature }

4. POST /v1/checkout/confirm { razorpay_order_id, payment_id, signature }
   Server: verifies signature with Razorpay API.
   Server: enqueues order creation saga (see Part 7.7).
   Server: returns order_id, status=confirmed

5. Razorpay webhook → POST /webhooks/razorpay
   Server: updates payment status, handles failures async.
```

### 17.5 COD flow

```
1. Customer selects COD at checkout.
2. Server: skips Razorpay; creates order with status=cod_pending.
3. Order proceeds normally (picking, dispatch).
4. Rider collects cash at delivery.
5. Rider App confirms cash receipt.
6. Order: status=cod_collected.
7. End-of-day: store reconciles cash against COD orders.
```

COD orders are NOT routed to stores with a poor cash-handling track record (configurable).

### 17.6 Refund flow

Triggered by:
- Order cancelled before pickup
- Items missing and customer rejects substitution
- Customer support resolution
- Failed delivery

```
1. Refund authorized (admin or automatic per policy).
2. POST https://api.razorpay.com/v1/payments/:id/refund
   { amount: refund_amount_in_paise }
3. Razorpay processes refund (1–7 business days to customer).
4. Bridge updates ERPNext: Sales Return doc + Payment Entry reversal.
5. Customer notified.
```

For partial refunds (e.g., one item missing), recompute the refund amount based on the missing item's price.

### 17.7 Subscription billing

Supermarket subscriptions billed monthly. Razorpay Subscriptions used.

```
1. Owner upgrades to Starter tier (₹5,000/mo).
2. Server: creates Razorpay Subscription:
     plan_id: starter_monthly,
     customer_id: store's_razorpay_customer,
     start_at: next month start,
3. Razorpay charges automatically each month.
4. Webhook: subscription_charged or subscription_failed.
5. On failure: notify owner, retry per Razorpay dunning rules.
6. After 3 failures: downgrade to free tier (with 7-day grace).
```

### 17.8 Settlement reports

Daily settlement report per tenant (auto-generated at 02:00 IST):

```
Settlement Date: 2026-04-29
Tenant: Krishna Supermarket (QM-T-0042)

Orders fulfilled:                        47
Order revenue (gross):              ₹38,400.00
Razorpay fees:                       ₹      230.40 (-)
Platform fee:                        ₹        0.00 (free tier)
Refunds processed:                   ₹      450.00 (-)
Net settlement to your bank:        ₹37,719.60

Expected payout date: 2026-04-30 (T+1)
```

PDF report attached to email + viewable in Owner Portal (W-05).

### 17.9 Reconciliation

Daily reconciliation job:
1. Fetch all Razorpay payments for the day.
2. Match against platform orders.
3. Match against ERPNext Payment Entries.
4. Flag any 3-way mismatch.

Mismatches go to a queue for support team review. Common causes:
- Webhook missed → retroactive processing
- Refund initiated but not posted in ERPNext
- COD recorded incorrectly

### 17.10 Tax handling

GST is calculated at the line level by ERPNext using HSN code + tax templates. The platform passes the GST-inclusive total to Razorpay; settlement reports break it down.

For the platform's subscription fees, the platform issues a tax invoice to the supermarket monthly with GST, claimable as input credit if the supermarket is GST-registered.

---

## Part 18 — Notifications

### 18.1 Channels

| Channel | Provider | Use cases |
|---|---|---|
| Push (mobile) | Firebase Cloud Messaging (FCM) | All real-time customer/staff alerts |
| SMS | MSG91 | OTP, order confirmations, fallback |
| WhatsApp | Twilio WhatsApp API | Order confirmations, delivery, marketing |
| Email | Mailgun or AWS SES | Receipts, settlements, reports |
| In-app banner | Storefront API + WS | Soft notifications shown in app |

### 18.2 Notification service architecture

```
┌──────────────────────┐
│ Storefront / Bridge  │ ──┐
└──────────────────────┘   │
                            ▼
                   ┌────────────────────┐
                   │ Notification       │
                   │ Service (B7)       │
                   │  • Templates       │
                   │  • Routing rules   │
                   │  • Throttling      │
                   │  • Retry queue     │
                   └────────┬───────────┘
                            │
        ┌──────────┬────────┼────────┬──────────┐
        ▼          ▼        ▼        ▼          ▼
       FCM       MSG91   Twilio   Mailgun     WS
```

### 18.3 Templates

Each notification has a template with placeholders. Templates are stored as code (versioned in repo) for now; admin UI to edit them is v2.

```typescript
const templates = {
  ORDER_PLACED: {
    push: {
      title: "Order placed",
      body: "Your order is being prepared. ETA {{eta_min}} min.",
      action: "open_order_tracking",
    },
    sms: "Your Quickmart order #{{order_id}} is confirmed. ETA {{eta_min}} min. Track: {{tracking_url}}",
    whatsapp_template: "qm_order_placed_v1",  // pre-approved by Meta
  },
  // ...
};
```

WhatsApp templates **must** be pre-approved by Meta (24+ hour approval) and registered in Twilio console. Free-form WhatsApp messages are forbidden outside the 24-hour customer service window.

### 18.4 Routing rules

For each event, multiple channels may fire:

```
ORDER_PLACED:
  if customer.has_app_install:
    push + in_app_banner
  else:
    sms + (whatsapp if opted in)
  email always (transactional receipt)
```

Routing logic codified in Notification Service.

### 18.5 Throttling and quiet hours

- Max 5 push notifications per user per hour (excluding "your order is here" type).
- Quiet hours: no non-critical notifications between 22:00 and 07:00 IST.
- Customer can set notification preferences in profile.

### 18.6 Delivery tracking

Each notification gets:
- Sent timestamp
- Delivered timestamp (provider callback)
- Opened/clicked timestamp (when available)

Logged for analysis. Failed deliveries retry with exponential backoff.

### 18.7 Notification types catalog

| Event | Channels | Trigger |
|---|---|---|
| OTP | SMS (primary), WhatsApp (fallback) | OTP request |
| Order placed | Push, SMS, Email | Order confirmed |
| Order accepted by store | Push | Store accepts |
| Picking started | Push (low priority) | Picker starts |
| Substitution proposed | Push (high priority) + SMS | Substitution flow |
| Out for delivery | Push | Rider picks up |
| Approaching | Push | Rider within 1 km |
| Delivered | Push, SMS | Delivery confirmed |
| Cancelled | Push, SMS | Cancellation |
| Refund initiated | Push, Email | Refund |
| Subscription renewal | Email | 7 days before charge |
| Subscription failed | Email + push (owner) | Charge failure |
| Daily settlement (owner) | Email | Daily 02:00 |
| Order marketing (v2) | WhatsApp (opt-in only) | Per campaign |

### 18.8 FCM polling fallback for unreliable OEMs

Per the Risk Register R-30: FCM messages are routinely delayed or dropped by OEM battery management on Xiaomi/MIUI, OPPO/ColorOS, Vivo/FuntouchOS, Realme/RealmeUI — exactly the phones tier-2/3 Indian users predominantly own. Critical events (substitution decisions, "rider arriving in 2 min," delivery confirmations) cannot rely on FCM alone.

**The mitigation is a dual-channel pattern:** every critical notification fires on FCM AND on a polling endpoint the app checks every 60 seconds when foregrounded.

```
GET /v1/notifications/pending?since=<last_seen_id>
Response: { notifications: [...], cursor: <id> }
```

The app maintains a `last_seen_id` in local storage. On launch, on resume, and every 60 seconds while foregrounded, it polls `/v1/notifications/pending` and surfaces any notifications it hasn't yet seen — even if FCM successfully delivered them, the deduplication on `notification_id` (every notification has a UUID) prevents duplicate UI.

**What polls vs what relies on FCM only:**

| Notification class | FCM | Polling fallback | Reasoning |
|---|---|---|---|
| Substitution decision | ✓ | ✓ | Time-critical, customer needs it |
| Order delivered | ✓ | ✓ | Triggers rating prompt |
| Out for delivery / approaching | ✓ | ✓ | Customer expects to see this |
| Picking started | ✓ | (no) | Informational, no action required |
| Marketing | ✓ | (no) | Non-critical |
| Subscription renewal (owner) | ✓ Email | (no) | Email is the canonical channel |
| Force-logout (auth) | WS | ✓ | Already covered by Part 12.9 mechanism |

**Cost.** A user with the app foregrounded for 30 minutes generates 30 polls. At 50K MAU with average 5 minutes/day foregrounded, that's ~250K polls/day. The endpoint hits Redis (no DB read normally) and returns 304 Not Modified when there's nothing new. Total infrastructure cost: roughly $0/month at this scale.

**Background polling:** explicitly avoided. Background polling drains battery worse than the lost-FCM-message problem and Android/iOS rate-limit it heavily anyway. The app polls only when foregrounded; when backgrounded, FCM is the only channel and dropped messages are accepted as a known limitation. The Rider App's location service is a separate concern (Part 16.2.4) and has its own foreground-service architecture.

---

## Part 19 — AI Integration (Gemini)

### 19.1 Why Gemini

Gemini is the chosen LLM. The platform uses Gemini for several distinct AI workloads:

1. **Catalog matching** — fuzzy matching store items to master products.
2. **HSN/GST suggestion** — inferring HSN codes from item names.
3. **Onboarding conversation** — driving the wizard's natural-language flow.
4. **Document extraction** — OCR + structured extraction from GST certificates, item lists, invoices.
5. **Customer support** — first-line chatbot for FAQs (v2).
6. **Catalog enrichment** — improving descriptions, generating variants.

### 19.2 Model selection

| Workload | Model | Reason |
|---|---|---|
| Catalog matching (high volume) | Gemini Flash | Cost-sensitive, latency-sensitive |
| HSN suggestion | Gemini Flash | Same |
| Onboarding chat | Gemini Pro | Quality matters; volume is low (one session per onboard) |
| Document extraction (GST cert, etc.) | Gemini Pro Vision | Vision capability needed |
| Catalog enrichment | Gemini Flash | Volume high |
| Customer support chat (v2) | Gemini Flash | Volume + cost |

Pricing varies; check current rates. Budget assumption: ~$50/month AI cost per 1,000 store onboards plus ~$0.0001 per catalog match.

### 19.3 Integration architecture

```
Backend Service (Node.js or Python)
    ↓
AI Gateway Service (Node.js)
    │  • Rate limiting
    │  • Caching (deterministic prompts)
    │  • Retry with model fallback
    │  • Cost tracking
    │  • PII scrubbing
    ↓
Gemini API
```

Never call Gemini directly from a service. Always go through the AI Gateway. This:
- Centralizes prompt versioning.
- Enables cost monitoring.
- Allows model swap without changing callers.
- Enforces PII rules (no phone numbers, addresses, GSTINs in prompts unless explicitly allowed).

### 19.4 Prompt management

Prompts are code (versioned in repo), not config. Each prompt has:
- A name (`catalog.match.v3`)
- Inputs schema (Zod or Pydantic)
- Output schema
- Test fixtures
- Cost estimate per call

Example structure:

```typescript
// prompts/catalog/match.v3.ts
export const catalogMatchPromptV3: AIPrompt<MatchInput, MatchOutput> = {
  name: "catalog.match.v3",
  model: "gemini-flash-latest",
  systemPrompt: `You are matching a supermarket inventory item...`,
  buildUserPrompt: (input: MatchInput) => `STORE ITEM:...`,
  outputParser: (raw: string) => {
    // Parse JSON, validate against schema
  },
  outputSchema: MatchOutputSchema,
  estimatedCostUsd: 0.0001,
  maxTokens: 200,
  temperature: 0.0,
};
```

Versioning: when a prompt is changed, bump the version. Old version retained for rollback. A/B testing of prompts is possible by routing % of traffic to v4 while keeping v3 as control.

### 19.5 Caching

Many AI calls are deterministic (temperature 0). Cache aggressively.

Cache key: SHA-256 of `(prompt_name, prompt_version, input_hash)`.

| Workload | TTL |
|---|---|
| Catalog match | 30 days (master changes invalidate) |
| HSN suggestion | 90 days |
| Document extraction | Permanent (per upload) |
| Onboarding chat | None (each conversation unique) |

Cache stores in Redis. Hit rate target >40% for matching workload.

### 19.6 Failure modes

- **Gemini rate limit:** retry with backoff. Fallback to a queue for non-urgent calls.
- **Gemini outage:** fall back to deterministic rules (e.g., catalog match falls back to fuzzy string matching).
- **Bad output (invalid JSON, off-schema):** retry once with stricter instructions. If still bad, log and use fallback.
- **Hallucination (confidently wrong):** confidence thresholds prevent auto-action; reviewer always involved for low-confidence.

### 19.7 Cost monitoring

Per-call cost logged. Daily budget alerts:
- >120% of expected daily spend → P3 alert
- >200% → P2 alert
- Monthly budget projected to overshoot → P2 alert

Per-tenant cost attributed for analysis (some tenants generate more onboarding load than others).

### 19.8 PII scrubbing

Before sending to Gemini, the AI Gateway scrubs:
- Phone numbers (regex match)
- Email addresses
- GSTINs
- Bank account numbers
- Aadhaar numbers (if accidentally present)

Scrub policy depends on use case:
- Catalog match: full scrub (PII never relevant)
- Onboarding chat: keep names/business info; scrub financial PII
- Document extraction: scrubbing disabled (the document IS PII, but is needed)

PII-handling prompts go through a stricter review process and are flagged in code.

### 19.9 Onboarding chat specifics

The wizard's conversational flow uses Gemini Pro with:

- A system prompt encoding the platform's tone and constraints.
- Few-shot examples of "owner says X → AI extracts Y."
- Strict output schema for each step (so the wizard can advance state machine).

```
System prompt:
  You are Quickmart's onboarding assistant for supermarket owners in India.
  Your job is to help them set up their shop on our platform.
  Be warm, conversational, never use technical jargon.
  When asked about technical terms (warehouse, ledger, HSN), explain in plain Indian-English shopkeeper language.
  When the owner gives ambiguous information, ask one clarifying question.
  Always extract structured data per the current step's schema.

Per-step prompt for Act 1 (after GST upload):
  The owner just uploaded their GST certificate. We extracted:
    Legal name: {extracted_legal_name}
    GSTIN: {extracted_gstin}
    Address: {extracted_address}
  
  Now ask them in friendly language:
  1. "Is this how you want your shop name shown to customers?" (suggest a shorter version if legal name is long)
  2. Confirm the address is the one they sell from.
  
  Output JSON: { question_to_user, suggestions: { display_name, ... }, ready_for_next_step: bool }
```

### 19.10 Future AI capabilities (v2+)

- **Demand forecasting** per store per item (which items to restock when).
- **Customer support chatbot** — handle "where is my order" / "I need a refund" / "the apple was bad" without human intervention for 60%+ of cases.
- **Catalog photo enhancement** — automatically improve uploaded item photos.
- **Voice-driven onboarding** — owner talks to the wizard in Malayalam/English.
- **Anomaly detection** — flag unusual order patterns suggesting fraud.

These are explicitly v2+ and should not be built in v1.

---

## Part 20 — Observability

### 20.1 The three pillars

#### Logs

- All services emit structured JSON logs.
- Mandatory fields: `timestamp`, `service`, `level`, `request_id`, `tenant_id` (where applicable), `user_id` (where applicable), `message`.
- Levels: DEBUG, INFO, WARN, ERROR, FATAL.
- Production default level: INFO. DEBUG enabled per-service via runtime config.
- Sensitive fields (passwords, tokens) automatically redacted by logger middleware.

Aggregation: **Loki** (Grafana stack) or **CloudWatch** depending on hosting.

#### Metrics

- Prometheus + Grafana.
- Each service exposes `/metrics` endpoint.
- Standard metrics every service emits:
  - `http_requests_total{method, path, status}`
  - `http_request_duration_seconds_bucket{method, path}`
  - `db_query_duration_seconds_bucket{op, table}`
  - `cache_hit_total{cache_name}`
  - `external_api_call_duration_seconds{provider, op}`
  - `business_metric_*` (custom per service)

Domain-specific metrics:
- `orders_placed_total{tenant, source}`
- `orders_completed_total{tenant}`
- `routing_decisions_total{tenant_chosen, candidates_count, top_factor}`
- `catalog_match_total{result, confidence_bucket}`
- `bridge_tenant_status{tenant_id, status}` (gauge: 0 down, 1 degraded, 2 up)

#### Traces

- OpenTelemetry across all services.
- Trace exported to **Tempo** or **Jaeger**.
- Sampling: 100% for errors, 10% for normal traffic.
- Critical path traces (order placement, ERPNext write) always sampled.

### 20.2 Dashboards (Grafana)

Required dashboards:

1. **Platform overview** — orders/min, error rate, p95 latency by service.
2. **Per-tenant operations** — selectable tenant; orders, sync lag, error rate.
3. **Bridge ↔ ERPNext** — call success rates, circuit breaker states, tenant degradation.
4. **Customer experience** — checkout funnel, abandonment, app crash rate.
5. **Catalog quality** — moderation queue size, dedup candidates, AI confidence distribution.
6. **Routing engine** — decisions, fairness ratios, store win rates.
7. **AI / Gemini** — calls, cache hit rate, cost.
8. **Payments** — success rate by method, refund volume.
9. **Notifications** — sent, delivered, failed, by channel.
10. **Infrastructure** — CPU/memory/disk per service.

### 20.3 Alerts

Alert priority levels:
- **P1** — page on-call immediately, 24/7.
- **P2** — Slack alert, working hours response.
- **P3** — log to dashboard, weekly review.

P1 examples:
- Storefront API error rate > 5% for 5 min
- Bridge process restart loop (>3 restarts in 10 min)
- Razorpay webhook signature failures
- Database connection failures
- Critical security alerts (failed auth burst, etc.)

P2 examples:
- Tenant in `degraded` state for >15 min
- Sync lag >1 hour for any tenant
- AI cost projected to exceed monthly budget by 20%
- Notification delivery failure >10% for any channel

P3 examples:
- Slow query detected (>500 ms)
- Unusual catalog change pattern
- Picker error rate above threshold

### 20.4 Synthetic monitoring

End-to-end test runs every 5 minutes from external monitor:
1. Browse catalog
2. Add to cart
3. Place test order (against staging tenant)
4. Mark delivered (auto-test)

If fails twice consecutively → P1.

### 20.5 Error tracking

**Sentry** for client and server errors.
- Source maps uploaded for client (Flutter, Next.js).
- Errors grouped by stack trace.
- Release tagging for regression tracking.
- PII scrubbing at the SDK level.
- Issue ownership: each Sentry project has a primary on-call.

### 20.6 Audit logs

Separate from operational logs. Audit logs record every state-changing action that affects accounting, customer trust, or compliance:

| Action | Captured |
|---|---|
| Order placed | order_id, user_id, tenant_id, amount, items |
| Order cancelled | order_id, by_user_id, reason |
| Refund issued | refund_id, original_order, amount, by_user_id |
| Tenant suspended | tenant_id, by_user_id, reason |
| Catalog master edited | master_id, before, after, by_user_id |
| Master merged | merged_id, into_id, by_user_id |
| User account deleted | user_id (anonymized), at, reason |
| Permission grant/revoke | user_id, role, tenant_id, by |
| Settings change (billing, polygon) | tenant_id, before, after, by_user_id |

Stored in append-only table; never deleted. Retained for 7 years (GST audit requirement).

### 20.7 Per-tenant log access

Owners can view their own logs (limited):
- Order events for their tenant
- Sync events between Bridge and their ERPNext
- Settings changes by their staff

Implemented as a filtered view of audit logs in the Owner Portal (W-09).

### 20.8 Performance budgets

Every service has explicit performance budgets enforced in CI:

| Service | Endpoint type | p95 budget |
|---|---|---|
| Storefront API | Read | <100 ms |
| Storefront API | Write | <300 ms |
| Storefront API | Search | <300 ms |
| Bridge | ERPNext read (cached) | <50 ms |
| Bridge | ERPNext write | <2 s |
| Customer App | Time to interactive | <2.5 s on mid-tier Android |
| Operator Dashboard | Initial load | <2 s |

Budget violations don't fail the build but produce PR comments. Sustained budget violations escalate to engineering review.

### 20.9 On-call rotation

Roles:
- **Primary on-call** — first responder, P1/P2 alerts.
- **Secondary on-call** — backup, escalation.
- **Domain experts** — paged for specific subsystems (Bridge, payments, etc.).

Tooling: PagerDuty or Grafana OnCall.

Runbooks (see [Part 24](#part-24--operational-runbook)) for common incidents.

---

## Part 21 — Security and Compliance

### 21.1 Threat model

The platform faces three primary threat classes:

#### Class A — External attackers
- API abuse (credential stuffing, scraping, DDoS)
- Payment fraud (card testing, refund abuse)
- Account takeover (OTP interception, social engineering)
- Data theft via SQL injection / RCE / XSS

#### Class B — Insider threats
- Rogue employee at the platform
- Rogue employee at a tenant store (manipulating orders, prices)
- Compromised vendor (Razorpay, MSG91 account takeover)

#### Class C — Customer abuse
- Refund fraud
- Fake reviews
- Multiple accounts per phone (workaround attempts)
- Order theft (denying delivery)

### 21.2 Defenses

#### Network and transport

- TLS 1.2+ everywhere; HSTS preload.
- Internal services on private network; no public internet exposure for ERPNext, MariaDB, Redis.
- WAF in front of public APIs (Cloudflare or AWS WAF).
- DDoS protection at edge.
- Rate limiting per IP and per user.

#### Application

- Input validation everywhere via schema (Zod for Node, Pydantic for Python).
- SQL via parameterized queries / ORMs only — never string concatenation.
- Output encoding for any user-generated content.
- Content Security Policy headers on web apps.
- CORS strict — explicit origin allowlist.
- File upload validation (type, size, virus scan).

#### Authentication

- Bcrypt for passwords (cost ≥12).
- TOTP 2FA for owner role.
- Per-device JWT refresh tokens.
- Failed-login lockout with exponential backoff.
- OTP rate limiting per phone.
- Suspicious-login detection (new IP/device → email alert + step-up auth).

#### Data protection

- Encryption at rest: all databases.
- Encryption in transit: TLS for all hops.
- Field-level encryption for sensitive fields:
  - Bank account numbers (in `tenant_config`)
  - Razorpay API secrets
  - ERPNext API secrets
  - 2FA seeds
- Backups encrypted with separate keys.

#### Authorization

- RBAC enforced at API layer (not just UI).
- Tenant scope checks on every endpoint.
- Server-side validation that the caller has permission for the resource (no IDOR).

#### Logging and monitoring

- Auth events logged.
- Suspicious patterns trigger alerts.
- Audit logs immutable (append-only, separate DB).

### 21.3 Compliance requirements

#### India: Digital Personal Data Protection Act (DPDP Act 2023)

Applicable. Requirements:

| Requirement | Implementation |
|---|---|
| Consent for data collection | Onboarding screens with explicit consent toggles |
| Purpose limitation | Use data only for stated purposes |
| Data minimization | Don't collect what isn't needed |
| Right to access | Self-service data export endpoint |
| Right to correction | Profile edit |
| Right to erasure | Account deletion flow |
| Data Protection Officer | Designate one (founder for v1) |
| Breach notification | 72-hour notification process |

Privacy policy must explicitly cover all of the above.

#### India: GST regulations

| Requirement | Implementation |
|---|---|
| Tax invoices | ERPNext + India Compliance |
| GSTR-1 filing | Owner does via ERPNext or CA |
| HSN codes | Maintained in master catalog |
| E-invoicing (>₹5cr) | India Compliance app handles |
| E-way bill (>₹50k interstate) | India Compliance app |

#### India: FSSAI

The platform is a marketplace selling food. Likely needs central FSSAI license. Each supermarket needs its own state-level license (which they already have).

#### Payment regulations (RBI)

- Use only RBI-authorized payment gateways (Razorpay is).
- Tokenization compliance for stored cards (Razorpay handles).
- COD remittance compliance (cash collected by rider must reach store within reasonable time).

#### Information security

- ISO 27001 not required for v1 but consider Year 2.
- SOC 2 not required for India market but enterprise customers may ask Year 2.

### 21.4 Secrets and key management

- All secrets in **AWS Secrets Manager** or **HashiCorp Vault** (no env vars in production).
- Secrets rotated:
  - Razorpay API keys: every 180 days.
  - ERPNext API keys: every 90 days.
  - Internal service tokens: every 90 days.
  - JWT signing key: every 365 days (with overlap).
- Access to secrets logged.
- No secrets in code repos. Pre-commit hook + CI scan to enforce.

### 21.5 Vulnerability management

- Dependencies scanned daily via Snyk/Dependabot.
- Critical vulns patched within 7 days; high within 30.
- Quarterly penetration test (third party) starting Year 2.
- Bug bounty program in Year 2.

### 21.6 Incident response

Procedure for security incidents (separate from operational):

1. **Detect** — alert from WAF, anomaly detection, or report.
2. **Contain** — block malicious IPs, revoke compromised tokens, suspend accounts.
3. **Assess** — what data was accessed? How many users affected?
4. **Notify** — within 72 hours per DPDP if PII breach.
5. **Remediate** — patch root cause.
6. **Post-mortem** — blameless writeup; share lessons.

Incident commander rotates among senior engineers.

### 21.7 Compliance for tenants

Each tenant has obligations the platform helps with:

- **GST registration check** — verified at onboarding via India Compliance lookup.
- **FSSAI license capture** — store the supermarket's license number; printed on invoices.
- **Bank verification** — Razorpay's KYC.
- **Data Processing Agreement** — signed at onboarding (digital signature).

### 21.8 Customer data ownership

| Data | Owner | Visible to |
|---|---|---|
| Customer profile (name, phone, email) | Customer | Customer + (tenant only after order) |
| Customer addresses | Customer | Customer + (tenant only for active orders) |
| Customer order history (across all tenants) | Customer | Customer only |
| Customer order with a specific tenant | Customer + tenant | Customer + that tenant |
| Customer ratings/reviews | Customer | Customer + tenant + platform |
| Cart state | Customer | Customer only (transient) |

The store sees their own customers, but not customers who only ordered from other stores. The platform sees everything for support and analytics, with strict access controls.

### 21.9 Tenant Provisioning Service — security surface

v3.0 Part 4.4 implied the Tenant Provisioning Service runs `bench new-site` from a service. `bench` is a CLI requiring filesystem and shell access to the bench host — naive implementation means the service has SSH-equivalent privilege on every tenant's database. v4.0 locks this down explicitly.

**The architecture:**

1. **Provisioning Agent** runs as a privileged user on each bench host (Stage 1) or in a sidecar pod (Stage 3). It is the ONLY process with shell access to `bench` commands. It has no public network exposure.
2. **Provisioning Module** in the Storefront API monolith (Part 11.1) handles incoming provisioning requests from the onboarding wizard. It does NOT have shell access. It communicates with the Provisioning Agent over an mTLS-pinned channel.
3. **Communication channel:** the Provisioning Agent listens on `localhost:9090` of the bench host with mTLS required. The Provisioning Module connects from inside the platform's private VPC; certificates are issued by the platform's internal CA, rotated every 30 days, and pinned in the module's config.
4. **RPC protocol:** a small, well-defined gRPC interface — `ProvisionSite`, `RunMigrate`, `RunBackup`, `RunRestore`, `GetSiteStatus`. Each call is logged, audited, and rate-limited. Free-form shell execution is NOT exposed.
5. **Audit log:** every Provisioning Agent action writes to an append-only audit table with `{operation, tenant_id, requested_by, succeeded, started_at, ended_at, output_hash}`. The audit table lives in a separate Postgres instance (the audit DB from Part 22.5) and is read-only to all roles except a designated audit-rotator service.
6. **Privilege isolation:** the Provisioning Agent runs as a Unix user with sudo permission only for the `bench` binary, restricted via `sudoers.d` to commands matching `/usr/bin/bench [a-z\-]+ --site \w+ ...`. Arbitrary shell commands are not callable.
7. **Compromise blast radius:** if the Provisioning Module is compromised, the attacker can request site provisioning, migrations, and backups — they cannot run arbitrary code on the bench host. If the Provisioning Agent is compromised (much harder, as it has no public surface), they have host-root on one bench. Stages 2/3 (multi-bench, K8s namespaces) further constrain blast radius.

**The mTLS rotation play.** Cert rotation every 30 days is automated. The Provisioning Module fetches new certs from AWS Secrets Manager on a 7-day cycle; if the new cert can't be loaded (rotation failed), an alert fires. This is the answer to R-31: mTLS in production is operationally heavy, but with automated rotation and observability, manageable. The team accepts the cost because the alternative — bare API keys on the host — is materially less secure.

---

## Part 22 — Tech Stack and Build/Buy Decisions

### 22.1 Summary

| Layer | Choice | Alternatives considered | Rationale |
|---|---|---|---|
| Customer mobile app | Flutter | React Native, native | Single codebase, strong performance, India developer pool |
| Customer web | Next.js 14+ App Router | Remix, SvelteKit | Ecosystem, SEO, team familiarity |
| Operator dashboard | Next.js 14+ App Router (PWA) | Remix | Same as customer web; tablet-friendly |
| Picker/Rider apps | Flutter | Native | Reuse Flutter expertise |
| Flutter state management | Riverpod (per ADR-032) | BLoC | Decided once; consistent across all 3 Flutter apps |
| Storefront API | Node.js 20 + NestJS | Go, Python | Single backend language; modular monolith (Part 11.1) |
| Bridge | Node.js 20 + Fastify (per ADR-030) | Python+FastAPI | Single backend language eliminates dual ecosystem cost |
| `connector_app` | Python (Frappe) | — | Required by Frappe |
| Workflow engine | Postgres state machine + transactional outbox (per ADR-031) | Temporal Cloud | Temporal deferred to v2; v1 saga surface doesn't justify complexity |
| Primary DB | Postgres 15 | MySQL, MongoDB | PostGIS support critical; same instance for v1, split per Part 22.5 |
| Cache / sessions / queues | Redis 7 | Memcached | Versatility |
| Search | Meilisearch (per ADR-025) | Elasticsearch, Algolia | Cheap, India-locatable, fast for our scale |
| Object storage | AWS S3 (or Cloudflare R2) | Self-hosted MinIO | Reliability, cost |
| Maps geocoding | MapmyIndia / Mappls | Google, Mapbox | India accuracy |
| Maps directions/ETA | OSRM (self-hosted) + Mapbox fallback | Google | Cost at scale |
| Map UI (operator polygon editor) | Mapbox GL JS via react-map-gl | Leaflet | Polygon-draw library quality |
| Payments | Razorpay (with Route) | Cashfree, Stripe | India market, split settlement |
| SMS | MSG91 | Textlocal, Twilio | India-focused, cheap |
| WhatsApp | Twilio WhatsApp API | Meta direct, Gupshup | Reliability, ease |
| Email | Mailgun (or AWS SES) | SendGrid | Cost, deliverability |
| Push notifications | FCM + polling fallback (per Part 18.8) | OneSignal | FCM alone is unreliable on Indian OEMs |
| LLM | Gemini (Pro + Flash) | OpenAI, Anthropic | User chose Gemini |
| Hosting (compute) | AWS (or DigitalOcean for cost) | GCP, Azure | India regions, ecosystem |
| ERPNext hosting | Self-hosted on AWS, Frappe Cloud later | Frappe Cloud only | Cost at scale |
| Container orchestration | Docker Compose → Kubernetes (later) | ECS, Nomad | Industry standard |
| CI/CD | GitHub Actions | GitLab, CircleCI | Team familiarity |
| Observability | Grafana stack (Prometheus, Loki, Tempo) + Sentry | Datadog | Cost, open-source |
| Secrets | AWS Secrets Manager | Vault | AWS integration |
| Auth (libraries) | Passport.js (Node) | Auth0, Firebase Auth | Cost, control |
| OTP delivery | MSG91 directly | Firebase Phone Auth | Cost, control over copy |
| OTP for delivery (rider→customer) | HOTP RFC 4226 (per ADR-036) | TOTP | Clock-drift tolerance on rider phones |
| Analytics | PostHog (self-hosted) or Mixpanel | Amplitude | PostHog open-source-friendly |
| Feature flags | PostHog or LaunchDarkly | Statsig | If PostHog already in stack |
| In-store hardware integration | `store-edge-service` (per ADR-034) | Per-app drivers | Single integration point eliminates duplication |
| Design tokens | Style Dictionary (per ADR-033) | Manual sync | Source of truth shared across Flutter and React |
| Form validation | React Hook Form + Zod (web) / Riverpod-style notifiers (Flutter) | Formik | Performance + small footprint |
| Tables (operator dashboard) | TanStack Table virtualized | AG Grid | OSS, lighter weight |

### 22.2 Build vs Buy decisions

#### Built in-house (must own)
- Storefront API (modular monolith — Part 11.1)
- Bridge layer
- `connector_app`
- Universal catalog and matching pipelines
- Routing engine
- `store-edge-service` (in-store hardware integration — Part 5.6)
- Customer/Operator/Picker/Rider apps
- Onboarding wizard
- Owner Portal, Admin Dashboard
- POSNext fork (Part 5)

#### Use third-party (don't reinvent)
- Payments (Razorpay)
- SMS/WhatsApp (MSG91, Twilio)
- Maps (MapmyIndia, Mapbox, OSRM)
- Email (Mailgun)
- LLM (Gemini)
- Push (FCM with polling fallback)
- Object storage (S3 / Cloudflare R2)

#### Considered SaaS vs build, chose build
- **Auth.** Could use Firebase Auth or Auth0; chose to build because OTP UX needs tight integration with our SMS provider and we have multi-tenant role complexity SaaS auth handles awkwardly.
- **Search.** Meilisearch self-hosted, not Algolia. Cost reasons; our scale doesn't justify Algolia's per-record fees.
- **Analytics.** PostHog self-hosted; can scale to Mixpanel later if needed.
- **Workflow engine (v1).** Postgres state machine + transactional outbox, not Temporal. Per ADR-031: v1 saga catalog is small, ops cost of Temporal Cloud Mumbai is uncertain, learning curve doesn't pay back at this scale. Reopens for v2 when saga complexity grows.

#### Considered build vs SaaS, chose SaaS
- **Error tracking.** Sentry SaaS, not self-hosted. Self-hosted Sentry is painful.
- **Email deliverability monitoring.** Mailgun's analytics are sufficient for v1.

### 22.3 Versions (pinned for v1)

| Tool | Version |
|---|---|
| Node.js | 20 LTS |
| TypeScript | 5.4+ |
| NestJS (Storefront API) | 10+ |
| Fastify (Bridge) | 4.27+ |
| Zod | 3.23+ |
| BullMQ | 5+ |
| Postgres | 15 |
| Redis | 7 |
| Flutter | 3.22+ |
| Dart | 3.4+ |
| Riverpod (Flutter) | 2.5+ |
| ERPNext | v15 |
| Frappe | v15 |
| Python (connector_app only) | 3.11+ |
| Next.js | 14+ |
| TanStack Query | 5+ |
| TanStack Table | 8+ |
| Meilisearch | 1.7+ |
| Mapbox GL JS | 3+ |
| Style Dictionary | 4+ |
| XState (onboarding wizard) | 5+ |

Upgrade policy: stay within one minor version of latest stable. Major version bumps require a dedicated upgrade ticket with regression testing.

### 22.4 Repository structure (monorepo)

```
/quickmart                    (top-level)
├── apps/
│   ├── customer-app/         (Flutter + Riverpod)
│   ├── customer-web/         (Next.js)
│   ├── operator-dashboard/   (Next.js, App Router)
│   ├── picker-app/           (Flutter + Riverpod)
│   ├── rider-app/            (Flutter + Riverpod)
│   ├── owner-portal/         (Next.js)
│   ├── admin-dashboard/      (Next.js)
│   └── onboarding-wizard/    (Next.js + XState)
├── services/
│   ├── storefront-api/       (Node.js + NestJS — modular monolith,
│   │   ├── src/auth/                     internal modules per Part 11.1)
│   │   ├── src/catalog/
│   │   ├── src/cart/
│   │   ├── src/checkout/
│   │   ├── src/orders/
│   │   ├── src/notifications/
│   │   ├── src/provisioning/
│   │   ├── src/ai-gateway/
│   │   └── src/webhooks/
│   ├── bridge/               (Node.js + Fastify)
│   └── store-edge-service/   (Node.js, deployed on-prem at each store)
├── frappe-apps/
│   └── connector_app/        (Python + Frappe — only Python in stack)
├── packages/
│   ├── api-types/            (TypeScript types from OpenAPI)
│   ├── design-tokens/        (Style Dictionary source — Part 22.7)
│   ├── design-system-web/    (React component library, consumes tokens)
│   ├── design-system-flutter/(Flutter widget library, consumes tokens)
│   ├── search-synonyms/      (Operator dashboard search synonyms — Part 15.5)
│   ├── barcode-parsing/      (TypeScript shared by POS, Picker app, edge service)
│   ├── prompts/              (Versioned LLM prompts)
│   └── shared-utils/
├── infra/
│   ├── terraform/
│   ├── kubernetes/
│   └── docker-compose/
├── docs/
│   ├── architecture.md       (this document)
│   ├── runbooks/
│   ├── adr/                  (Architecture Decision Records 001–040)
│   └── api/                  (OpenAPI specs)
├── scripts/
└── .github/
    └── workflows/
```

Tooling: **pnpm workspaces** for JS/TS, **melos** for Flutter packages, **uv** for `connector_app` Python deps. All services use `package.json` (no `pyproject.toml` in the platform code; `connector_app` is a Frappe app and follows Frappe conventions).

CI splits by changed paths — only affected apps/services run their pipelines on each PR.

### 22.5 Database choices

| Schema / instance | Tables | Stage 1 placement | Stage 2+ placement |
|---|---|---|---|
| Storefront DB | customer, address, order, cart_event, payment, delivery, idempotency_record, upload, notification | Single Postgres, schema `storefront` | Dedicated instance |
| Catalog DB | master_product, brand, category, store_listing, master_product_outbox | Single Postgres, schema `catalog` | Dedicated instance with read replica |
| Saga / orchestration DB | saga_run, saga_step_log, outbox_event | Single Postgres, schema `saga` | Same instance as Storefront (saga is workload of Storefront/Bridge) |
| Tenant Config DB | tenant, tenant_config, tenant_provisioning_log, encrypted credentials, tenant_polygon_history | Single Postgres, schema `tenant_config` | Dedicated instance for blast-radius isolation |
| Audit DB | audit_log, provisioning_audit | Separate Postgres instance even at Stage 1 | Same — append-only, isolated |
| Each ERPNext site | (Frappe-managed) | Per-site MariaDB | Same |

**Why audit DB is isolated from day 1:** the audit log is the primary forensic record for security incidents; it must be unmodifiable by application credentials. Separate instance with separate credentials enforces this even at Stage 1.

**The saga and outbox tables are critical infrastructure** — they are the durable record of in-flight orders. Backups for these include WAL archiving with PITR (Point-In-Time Recovery) granularity to 5 minutes; the platform can recover any saga state within the last 7 days if a corruption event occurs.

### 22.6 Local development

A `docker-compose.yml` that brings up:
- Postgres 15 (with PostGIS)
- Redis 7
- Meilisearch 1.7
- ClamAV (for upload virus scan in §11.9)
- MailHog (fake email)
- A single-tenant ERPNext instance for testing
- Storefront API
- Bridge
- `store-edge-service` (mock hardware mode)

`make dev` brings everything up. Seed data (test tenants, master catalog samples) loaded automatically.

Dev environment must work on Mac (M1/M2/M3 included) and Linux. Windows via WSL2. Tooling targets the same commands across platforms (pnpm, melos, uv all cross-platform).

### 22.7 Design tokens — single source of truth

The platform has eight UI surfaces across two ecosystems (Flutter, React). Without explicit token sync, they will drift visually and the brand will look inconsistent. v3.0 mentioned "shared UI tokens" but didn't specify a mechanism; v4.0 specifies Style Dictionary per ADR-033.

**Source:** `packages/design-tokens/tokens/` — JSON files for color, typography, spacing, radius, motion, elevation. Authored once.

```
packages/design-tokens/
├── tokens/
│   ├── color/
│   │   ├── core.json          # primitive palette (qm-red-50 through qm-red-900, etc.)
│   │   ├── semantic.json      # role-based (text-primary, bg-surface, border-default)
│   │   └── mode.json          # light/dark/high-contrast variants
│   ├── typography/
│   │   ├── families.json      # font stacks
│   │   ├── scale.json         # type scale (display, h1-h6, body, caption)
│   │   └── weights.json
│   ├── spacing.json           # 4-base scale (4, 8, 12, 16, 24, 32, 48, 64)
│   ├── radius.json
│   ├── motion.json            # durations and easings
│   └── elevation.json         # shadow tokens
├── build.js                    # Style Dictionary build entrypoint
└── package.json
```

**Build outputs:**

- `packages/design-system-web/dist/tokens.css` — CSS custom properties consumed by Tailwind via `@theme`.
- `packages/design-system-web/dist/tokens.ts` — TypeScript constants for one-off JS use.
- `packages/design-system-flutter/lib/tokens.dart` — Dart constants for Flutter widgets.
- `packages/design-system-flutter/lib/themes.dart` — pre-built `ThemeData` for light/dark.

**Build pipeline:** `pnpm --filter design-tokens build` regenerates all outputs. CI fails if any consumer package's lockfile points to a token version that no longer matches the generated output (forces sync).

**Versioning:** the package follows semantic versioning. Breaking changes (renaming a token, changing a semantic role) bump major; additions bump minor; pure-value tweaks bump patch. App teams pin to a major and pull updates voluntarily.

**What this prevents:**

1. The customer app and operator dashboard drifting on primary brand red.
2. The POS bill print template using a font scale different from the dashboard's report fonts.
3. Three different definitions of "danger red" living in three places, none of which is canonical.

**See ADR-033.**

---

## Part 23 — Build Plan and Sequencing

### 23.1 Principle

Build in **vertical slices** that ship to real users (or simulated real users). Each slice exercises every layer end-to-end. Avoid horizontal sprints (e.g., "the backend month").

### 23.2 Phase 0 — Design and decisions (Weeks 1–4)

**Goal:** Lock all major architectural and product decisions before significant code is written.

Deliverables:
- Customer app screens designed in Figma (full happy-path).
- Operator dashboard screens designed.
- Picker and rider apps designed.
- OpenAPI spec drafted (~80% complete; v1 lock acceptable).
- Database schemas written (the ones in this document).
- Multi-tenant ERPNext deployment topology decided (Stage 1).
- Secrets management chosen and provisioned.
- AI prompts drafted for catalog matching, HSN suggestion, document extraction.
- Universal catalog schema finalized.
- Test geography selected (Perumbavoor / Kochi / nearby).
- First 3 candidate stores identified and conversations started.
- Legal: privacy policy draft, T&C draft, DPA template drafted.
- Brand identity (logo, colors, voice) finalized.
- Domain and DNS set up.
- Cloud accounts (AWS, Cloudflare, GitHub) provisioned.

No customer-facing code written. The output is a 40+ page design dossier + this architecture document.

### 23.3 Phase 1 — Foundational slice (Weeks 5–14)

**Goal:** End-to-end order flow works. One internal test tenant. No polish.

Slice scope:
- Authentication (customer phone OTP) — basic, with the Part 12.9 server-side blocklist scaffolding present (needed early to avoid retrofit pain).
- Multi-tenant ERPNext deployment with one tenant. Stage 1 single-bench layout.
- `connector_app` v0.1: create-order RPC, sales-invoice event, stock-event. Includes the `Platform Outbound Event` DocType and the cron flush worker (Part 6.3) — event hooks are queue-only from day 1, never inline.
- **POSNext fork v0.1 (critical path, see Part 5):** keyboard-first action layer with F-key shortcuts, price-embedded barcode parsing, basic offline support with the Part 5.4 conflict resolution rules wired in, multilingual item search, Kerala bill print template, integration with `store-edge-service` for one validated weighing-scale model. The first store cannot be onboarded without a working POS faster than what they're replacing.
- **`store-edge-service` v0.1:** one scale brand (CAS CL-5000), one printer (generic ESC/POS thermal), HID scanner passthrough. Deployed via shell script on the store's Linux box. (This service is in Phase 1, not Phase 3, because both POSNext and the Picker App need it — see ADR-034.)
- Bridge v0.1 (TypeScript / Fastify per ADR-030): tenant resolver with L1+L2+pubsub cache (Part 7.4), ERPNext client, sync workers (basic), Postgres-backed saga state machine (Part 7.7), idempotency framework table (Part 11.8).
- Storefront API v0.1: 15 endpoints (location, catalog, cart, checkout, orders), with the `auth`, `catalog`, `cart`, `checkout`, `orders`, `notifications`, and `webhooks` modules from the modular monolith plan (Part 11.1). Notification volume in Phase 1 is small enough that the `notifications` module sends synchronously; it grows into a queue-backed module in Phase 3.
- Catalog: 100 hand-curated master products, hardcoded. Postgres → Meilisearch outbox sync (Part 8.12) is in place from day 1 — adding it later is more painful than adding it now.
- Customer app (Flutter + Riverpod per ADR-032): 8 screens (login, home, search, product, cart, checkout, payment, tracking).
- Operator dashboard (Next.js App Router + TanStack Query per Part 15.13): 3 screens (orders queue, accept/ready, basic settings) — the Phase 1 minimum viable subset of the Extended Operator Dashboard described in Part 15. Accessibility audit (axe-core in CI) is set up in Phase 1 even with three screens — adding it later means retrofit.
- Razorpay integration: basic order payment with the reservation-before-payment saga ordering (ADR-035) — never charge-before-reserve, even at v1.
- WebSockets: order tracking only, but with the auth.refresh frame protocol (Part 11.6) in place — long-running connections need this from day 1.
- Manual rider role (no rider app yet — operator marks delivered).
- **Design tokens (Part 22.7) bootstrapped:** primitive palette + type scale + spacing in Style Dictionary, consumed by both the customer app and the operator dashboard. Not strictly required for Phase 1 functionality but adding the discipline now prevents later sprawl.

End-of-phase validation:
- Place an order in customer app.
- Order appears in operator dashboard.
- Manager marks ready.
- Manager marks delivered.
- Customer sees status updates.
- Order appears in ERPNext as Sales Order → Sales Invoice.
- All accounting entries correct.
- Saga `saga_run` table shows the `order_creation` saga completing in <8 seconds p95.
- POSNext bills offline for 30 minutes during a deliberate Bridge outage; transactions replay successfully on reconnect.

Hosted on staging for internal demos.

### 23.4 Phase 2 — Migrator and connector (Weeks 9–18, overlaps Phase 1)

**Goal:** A real supermarket can be onboarded.

Slice scope:
- Onboarding wizard — Acts 1, 2, 3 (basic), 4, 5.
- Tenant provisioning service: programmatic ERPNext site creation.
- Catalog matching pipeline with Gemini.
- Document extraction (GST cert) with Gemini Pro Vision.
- `connector_app` v0.2: full event hooks, all RPC methods, custom DocTypes.
- Bridge v0.2: full sync layer (catalog mirror, stock sync), event consumer.
- Master catalog seeded with 5,000 items from Open Food Facts + manual top-1000.

End-of-phase validation:
- Onboard a friend's supermarket end-to-end in <30 minutes.
- The supermarket bills walk-in customers normally on ERPNext POS.
- The platform's catalog correctly mirrors their items.
- No app/customer side yet for that store — just ERPNext.

### 23.5 Phase 3 — Fulfillment loop (Weeks 19–26)

**Goal:** Real customer orders at real stores. Soft launch.

Slice scope:
- Picker app (full).
- Rider app (basic).
- Substitution flow across all three apps.
- Real-time WebSocket updates for all roles.
- Push notifications via FCM.
- Routing engine v1 (single-store, basic).
- Real Razorpay split settlements.
- Real address resolution with map pin.
- Service polygon editor in operator dashboard.
- Daily reconciliation job.
- Owner Portal v1 (read-only analytics).

End-of-phase validation:
- Real customer (founder's family, store owner's family) places real orders.
- Picker uses picker app.
- Rider uses rider app.
- Order completes end-to-end with money flowing correctly.
- Bug fix → 50 successful real orders before phase ends.

### 23.6 Phase 4 — Pilot launch (Weeks 27–34)

**Goal:** 5–7 stores live, 50–100 daily orders, no major fires.

Slice scope:
- Stores 4–7 onboarded with full delivery layer.
- Operator dashboard polish.
- Order history, reorder, ratings.
- Customer support flows (basic ticket creation).
- Refund/cancellation workflows.
- Subscription billing for stores (the SaaS layer).
- Routing engine v2 (with fairness, quality factors).
- Catalog moderation tooling (for the platform team).
- Marketing site (simple).
- Onboarding flow battle-tested.

End-of-phase validation:
- 50+ daily orders sustained for 1 week.
- <5% order failure rate.
- Owner satisfaction > "neutral" via survey.
- First subscription conversions (free → paid).

### 23.7 Phase 5 — Scale prep (Weeks 35–42)

**Goal:** Ready for 15–20 stores in 2 cities.

Slice scope:
- Tenant provisioning automation (<10 min new store setup).
- Multi-region ERPNext deployment.
- Platform admin dashboard.
- Multi-language support (Malayalam).
- WhatsApp notifications.
- Improved analytics for owners.
- Stronger observability (more dashboards, refined alerts).
- Backup/restore tested in production.
- First load tests (simulate 1000 concurrent users).

End-of-phase validation:
- 15 stores live across two cities.
- 200+ daily orders.
- <1% error rate.
- 95% on-time delivery.
- Hire engineer #2 if not already.

### 23.8 Phase 6 — Validation gate (Months 11–14)

This is a **decision point**, not a build phase. Evaluate:

- 10+ active supermarkets paying SaaS fee?
- Avg store doing 8+ orders/day?
- Order completion rate >90%?
- 30-day customer retention >40%?
- SaaS revenue per store > customer support cost per store?
- NPS from store owners >50?

If yes → proceed to Phase 7 (geographic expansion).
If no → pivot, fix, or shut down.

Do not skip this gate. Premature expansion before product-market fit destroys cash.

### 23.9 Phase 7+ — Expansion (Year 2)

Out of scope for this document. High-level:
- Hire team (5–10 engineers).
- Raise capital if needed.
- Expand to 5–10 cities.
- Add features (loyalty, B2B, advanced analytics).
- Target Year 2 metrics: 100+ stores, 5000+ daily orders, ₹X crore ARR.

### 23.10 Realistic timeline

Solo or near-solo founder: **18–24 months to Phase 6 validation gate.**

Small team (2 founders + 2–3 engineers): **10–14 months.**

Don't rush. The architecture supports being built carefully.

### 23.11 Hiring plan

| Phase | Hire | Profile |
|---|---|---|
| 0–1 | Co-founder (if not present) | Senior backend / infra; complementary to founder's skillset |
| 1–2 | Engineer #1 (full-stack TypeScript) | NestJS + Next.js; takes Storefront API + operator dashboard |
| 2–3 | **Engineer #2 (Frappe specialist)** | Strong Frappe/ERPNext background; owns `connector_app` and the POSNext fork. **This hire is non-negotiable** — without deep Frappe experience the POSNext fork (Part 5) ships late and buggy, and `connector_app` event-hook bugs cause incidents. Hire before Phase 1 completes, ideally before it starts. |
| 3–4 | Engineer #3 (mobile) | Flutter + Riverpod; iOS+Android. Takes customer/picker/rider apps. |
| 4–5 | Operations / Onboarding lead | Non-technical; manages store relationships, owns synonym package (Part 15.5) |
| 5+ | Engineer #4 (data/AI) | Catalog + routing + ML. Takes Magic List, catalog matching pipelines. |
| 6+ | Customer support (1–2) | India-based, Malayalam+English+Hindi |

The Frappe specialist deserves its own row because v3.0 reviewer feedback was unambiguous: **"the platform's success is tied to the connector_app and POSNext fork being solid. Without a Frappe specialist, you will spend half your engineering time fighting Frappe's quirks and the other half discovering you violated a Frappe convention you didn't know existed."** Engineer #1 having "Frappe experience a plus" is not enough.

### 23.12 Critical path

The single longest path through the build is:

```
Multi-tenant ERPNext deployment
   → connector_app
   → POSNext fork v0.1 (in-store billing must work before any store onboards)
   → Bridge layer
   → Storefront API basic
   → Customer app order flow
   → Operator dashboard (basic Phase 1 subset)
   → Picker app
   → Rider app
   → First real order
```

POSNext fork is on the critical path because the migrator wedge fails without a POS faster than what the store is replacing. A store will not switch from InfoSHOPPE if walk-in billing slows down, regardless of how good the rest of the platform is. See Part 5 for the fork's design and Part 5.9 for the minimum viable scope at Phase 1 boundary.

Anything else can be built in parallel. Don't let parallel work block the critical path.

---

## Part 24 — Operational Runbook

### 24.1 Glossary of operational terms

- **Incident** — an event affecting customers or stores requiring immediate action.
- **Severity** — P1 (critical), P2 (degraded), P3 (minor).
- **MTTR** — mean time to recovery.
- **Postmortem** — blameless writeup after a P1.
- **Maintenance window** — pre-announced downtime.

### 24.2 Deployment

#### Deployment pipeline

```
Developer pushes to main
   ↓
GitHub Actions runs:
   ├── Lint
   ├── Unit tests
   ├── Integration tests (against test ERPNext)
   ├── Build artifacts
   └── Deploy to staging
   ↓
Manual approval (production)
   ↓
Deploy to production:
   ├── Blue-green for stateless services
   ├── Rolling for stateful services
   └── ERPNext: per-tenant, batched (covered in 4.6)
```

#### Versioning

Each service has its own version. Mobile apps versioned independently with backward compatibility for older app versions (deprecate after 90 days unsupported).

#### Rollback

Every deployment retains the previous version's artifacts. Rollback is one-click in the CI/CD UI for stateless services. For ERPNext, rollback = restore from pre-upgrade backup.

### 24.3 Incident response procedures

#### General flow

1. Alert fires → primary on-call paged.
2. On-call acknowledges within 5 min (P1) / 15 min (P2).
3. Investigate using dashboards and logs.
4. Communicate to stakeholders (status page if customer-facing).
5. Mitigate (rollback, scale up, route around, etc.).
6. Resolve (root cause fix or temporary workaround).
7. Postmortem within 5 business days for P1.

#### Common incidents and runbooks

##### IR-001: Storefront API high error rate

**Symptoms:** Error rate alert on `http_requests_total{status=~"5.."}`.

**First steps:**
1. Check Storefront API logs for top error type.
2. Check downstream dependencies: DB, Redis, Bridge, payment gateway.
3. Check recent deploys (rollback if correlation).

**Common causes:**
- DB connection pool exhausted → scale, investigate slow queries.
- Bridge unreachable → check Bridge health.
- Bad deploy → rollback.
- Memory leak → restart pods.

##### IR-002: Tenant in degraded state

**Symptoms:** Bridge marks tenant degraded.

**First steps:**
1. Check tenant's ERPNext instance health.
2. Check network connectivity Bridge ↔ tenant.
3. Review recent changes to tenant config.

**Common causes:**
- ERPNext OOM → restart, investigate workload.
- DB lock → identify long-running query, kill.
- Disk full → expand, prune.
- `connector_app` version mismatch → upgrade.

##### IR-003: Razorpay webhooks failing

**Symptoms:** Sentry errors on webhook handler. Razorpay dashboard shows undelivered webhooks.

**First steps:**
1. Check webhook handler logs.
2. Verify signature verification working.
3. Check IP allowlist (if any).

**Recovery:**
- Manually replay missed webhooks via Razorpay dashboard.
- Reconcile via daily reconciliation job.

##### IR-004: ERPNext upgrade gone wrong

**Symptoms:** Tenant's ERPNext returns errors after upgrade.

**Procedure:**
1. Restore tenant from pre-upgrade backup.
2. Confirm operations restored.
3. Investigate upgrade issue in staging.
4. Reschedule upgrade after fix.

##### IR-005: Mass customer-facing outage

**Symptoms:** Synthetic monitor failing, error rate spike.

**Procedure:**
1. Engage incident commander.
2. Update status page.
3. Tweet/post about outage if >15 min.
4. Identify and mitigate.
5. Postmortem mandatory.

##### IR-006: Suspected security incident

**Procedure (do not deviate):**
1. Engage security incident commander (founder).
2. Preserve logs and forensic data (do not delete).
3. Contain (block IPs, revoke tokens).
4. Assess scope.
5. Notify legal counsel.
6. Notify regulators per DPDP if PII breach (within 72 hours).
7. Notify affected users.
8. Remediate.
9. Postmortem (private).

### 24.4 Routine operations

#### Daily

- Review error dashboards (10 min).
- Check overnight reconciliation report.
- Triage any new bugs.
- Spot-check 5 random orders end-to-end.

#### Weekly

- Review per-tenant metrics for anomalies.
- Catalog moderation queue review.
- Review customer support tickets for patterns.
- Backup restore test (one tenant).

#### Monthly

- Full backup restore drill.
- Security review (failed logins, suspicious patterns).
- Cost review (AWS, Razorpay, Gemini).
- Performance review (p95 trends).
- Sprint retrospective.

#### Quarterly

- Penetration test (Year 2+).
- Disaster recovery drill.
- Update dependencies (major versions).
- Refresh seed catalog data.
- Review and adjust routing weights.

### 24.5 Platform admin

The Platform Admin Dashboard (component I1) is the internal tool for platform operators. Capabilities:

- View all tenants, status, key metrics.
- Suspend/reinstate tenants.
- View any order across tenants.
- Catalog moderation queue.
- Manage brand claims.
- View AI cost usage.
- Manually trigger sync for any tenant.
- View audit log.
- Manage platform staff users.

Access restricted to `platform_staff` and `platform_admin` roles. All actions audited.

### 24.6 Tenant lifecycle management

#### Onboarding

Detailed in [Part 4.4](#44-tenant-provisioning).

#### Trial-to-paid conversion

- Owner sees usage approaching free-tier limit (e.g., 80 of 100 orders).
- Push notification: "You're 20 orders away from your free limit. Upgrade?"
- Operator dashboard shows persistent banner.
- At 100 orders, store is paused for new app orders (walk-in POS continues working).
- 7-day grace period to upgrade.
- After 7 days, app integration suspended (ERPNext continues working — they keep their data).

#### Suspension

Reasons: payment failure, terms violation, owner request, fraud detection.

Procedure:
1. Owner notified via email + push.
2. Status changed to `suspended`.
3. New app orders: not routed to this store.
4. Existing in-flight orders: completed.
5. Data retained for 90 days (recoverable).
6. After 90 days: ERPNext archived, can be restored on request.

#### Termination

Owner-requested or post-suspension expiry.

Procedure:
1. Final settlement payout.
2. Data export offered (full ERPNext backup downloadable).
3. ERPNext instance archived.
4. Tenant config purged after 30 days (after data export window).
5. Audit log retained 7 years.

### 24.7 Catalog operations

#### Adding a master product

Daily moderation queue. Reviewer:
1. Reviews proposed master.
2. Verifies image quality, name accuracy, brand assignment.
3. Approves, rejects, or edits-and-approves.
4. Approved masters become visible in customer app within 5 minutes.

#### Merging duplicates

Triggered by nightly dedup job:
1. Reviewer compares two candidates side by side.
2. Picks keeper (usually the one with better data).
3. Confirms merge.
4. Background job updates all `store_listing` rows.

#### Brand claim verification

Quarterly review of claim requests:
1. Verify business email matches brand domain.
2. Verify GSTIN/PAN.
3. Grant brand-claim privilege.
4. Brand rep can now edit their products.

### 24.8 Status page

Public status page (`status.qm.example`) showing:
- Overall platform health
- Customer app status
- Storefront API status
- Razorpay integration
- Per-region status

Updates auto-posted from synthetic monitors. Manual incident updates posted by on-call.

### 24.9 App release engineering

Two Flutter apps (Customer, Picker; Rider deferred per §16.7) and four Next.js apps (operator dashboard, owner portal, admin dashboard, onboarding wizard). Plus a customer web PWA. Plus the POSNext fork. Each has its own release pipeline.

**Store accounts and signing.**

- **Google Play Console:** one organization-owned account. Two separate apps (Customer, Picker). Production listing in English/Malayalam/Hindi. Signing keys stored in AWS Secrets Manager and accessed only by the release-build CI job — not on developer laptops. Backup of the keystore is in cold storage with multi-person retrieval (compromise of any one person doesn't unlock the keystore).
- **Apple App Store Connect:** one organization-owned account, business entity is the company. Two apps (Customer, Picker). Same backup discipline as Play; iOS distribution certs auto-rotate via fastlane.
- **App Store optimization:** screenshots, descriptions, keywords stored in `apps/store-listings/` repo and updated via PR. Localized to en/ml/hi.

**Release cadence and rollout.**

| Surface | Cadence | Rollout |
|---|---|---|
| Customer app (Android) | Every 2 weeks | Staged: 5% → 20% → 50% → 100% over 4 days |
| Customer app (iOS) | Every 2 weeks | TestFlight beta 48h, then phased release 1d→7d |
| Picker app (Android) | Every 2 weeks | Internal track 24h → 100% (small audience, no staging benefit) |
| Operator dashboard | Continuous | Canary 1 tenant → 10% → 100% within 4h |
| Storefront API | Continuous | Blue/green; auto-rollback on error rate spike |
| Bridge | Continuous | Same as Storefront |
| `connector_app` | Per Part 4.6 | Stage-1 single-bench upgrade procedure |
| POSNext fork | Per Part 5 | Per-store opt-in; staged store-by-store |
| `store-edge-service` | Monthly | Pull-based update on store edge box; scheduled 03:00 IST window |

**Force-update policy.** Native apps have a minimum version embedded in the app and validated on every API call. When the platform releases a breaking API change, the apps below the minimum version receive a 426 Upgrade Required response and the app shows a non-dismissable "Please update Quickmart" screen with a link to the store. Force-updates are P3 events (planned, communicated) — never used to recover from a deploy mistake.

**Crash reporting and adoption tracking.**

- Sentry on all surfaces. Crash-free-session rate is a P3 alert at <99%, P2 at <98%.
- A weekly "version adoption" dashboard shows what fraction of customers/pickers are on the latest version, the version before, and so on. When a version drops below 5% adoption AND a newer version has been out for >60 days, the older version is added to the deprecation list.
- Deprecated versions get a soft warning ("This version will stop working on YYYY-MM-DD") for 30 days, then move to force-update.

**Internal testing.**

- Internal Play Track and TestFlight Internal feed every commit on `main` to ~10 internal devices.
- Beta testers (paid pilot store staff) opt in via a separate track that gets RCs 7 days before public release.

**App review process.**

- Customer-facing copy in app store listings reviewed by the operations lead (not just engineering) before submission.
- Privacy nutrition labels (iOS) and Data Safety section (Android) auto-generated from a privacy-mapping file in `apps/customer-app/privacy.json` — kept in sync with the platform DPDP commitments. CI fails if the privacy file is missing required disclosures.

**Recovery from a bad release.**

- Native apps: cannot roll back published versions, only halt rollout. The recovery is a hot-fix release through the same staged-rollout process. Bug must be triaged, fixed, tested, and submitted within 24 hours for P1; the staged rollout means at most 5% of users see the bad version in the worst case.
- Web/server surfaces: blue/green rollback in <5 minutes.
- POSNext: per-store rollback documented in Part 24.3.

---

## Part 25 — Risk Register

A living catalog of known risks. Updated quarterly. Each risk has: description, likelihood, impact, mitigation, owner.

### 25.1 Top risks (v1)

| ID | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| R-01 | First-store onboarding **calendar time** stretches to 4+ weeks due to data mess + parallel-run extension | High | High | Honest timing communication (Part 14.2.1a); skilled onboarder for first 10 stores; AI matching pipeline; reconciliation gate forces issues to surface early rather than at month 1 GST filing |
| R-01b | Owner-side data preparation for Act 4 (gathering bank statements, supplier ledgers, opening stock with HSN) takes longer than expected | High | Medium | Worksheet-based async flow lets owner take days; rough-start mode for owners who refuse; onboarding specialist available |
| R-02 | Catalog quality drops as scale increases | High | High | Moderation queue + brand claims + customer error feedback |
| R-03 | Bridge ↔ ERPNext sync gets unreliable | Medium | High | Custom Frappe app push + periodic snapshot reconciliation + circuit breakers + idempotency contract per Part 7.1b |
| R-04 | Store doesn't trust routing fairness | Medium | High | Transparent routing log + per-store explanation UI |
| R-05 | Customer app can't compete with Blinkit speed | Low | Medium | Don't try to; compete on coverage and trust |
| R-06 | Razorpay Route onboarding rejection or holding-reserve imposed on new merchant | Medium | High | Pre-onboarding KYC checklist; have backup gateway (Cashfree); communicate reserve possibility to store at signup so cash-flow is not surprised |
| R-07 | Gemini cost spikes due to bad caching | Medium | Medium | Hard budget limits; daily cost alerts; aggressive cache |
| R-08 | OTP delivery failures (MSG91 issues) | Low | High | WhatsApp fallback; dual SMS provider |
| R-09 | Multi-tenant ERPNext doesn't scale to 50+ tenants on shared bench | Medium | High | Pre-plan Stage 2 (multi-bench) before reaching 30 tenants; per-tenant resource budgets; capacity tests at 10/20/30/40 tenant marks |
| R-10 | Owner deletes critical data via direct ERPNext access | Medium | High | Restrict ERPNext direct access; require manager approval for deletes; daily backups |
| R-11 | Customer fraud (refund abuse, account farming) | Medium | Medium | Rate limits, device fingerprinting, manual review for refunds |
| R-12 | Store fraud (fake substitutions to upsell) | Medium | Medium | Customer rating linked to substitutions; auto-flag suspicious patterns |
| R-13 | Phantom inventory (ERPNext says X in stock, shelf has 0) | Very High | Medium | Routing math weights by `stock_confidence` per Part 9.4 (revised); confidence updated per Part 3.10; substitution flow always available |
| R-14 | Power/network outage at store | High | Medium | Operator dashboard remembers state; orders queue gracefully; POSNext fork has offline-first mode |
| R-15 | Compliance gap (FSSAI, DPDP, state-specific Shop & Establishment Act) | Medium | High | Lawyer review before launch; designated DPO; state-specific compliance items tracked per state |
| R-16 | Founder burnout / single point of failure | High | Critical | Hire co-founder early; document everything (this doc) |
| R-17 | Competitor copies the model | Low | Low | Catalog and store relationships are the moat; copies don't matter for 2 years |
| R-18 | Big player enters the segment (Reliance, Tata) | Medium | High | Stay close to stores; deep integration is hard to replicate |
| R-19 | Regulatory action (e-commerce rules tighten) | Low | High | Stay compliant; engage industry bodies |
| R-20 | Data breach | Low | Critical | Defenses in [Part 21](#part-21--security-and-compliance); incident response plan |
| R-21 | POSNext fork drifts too far from upstream to merge improvements | Medium | Medium | **Decided per ADR-027:** customizations live in clearly-separated module boundaries; the fork accepts permanent divergence as a cost; quarterly upstream review only for security patches and ERPNext-API-affecting changes, not feature merges |
| R-22 | POS hardware integration breaks on specific store setups (scales, scanners, printers) | High | Medium | Pre-flight check (Part 4.9.6) runs BEFORE wizard; supported-hardware list; per-store integration runbook in Part 24; re-runs automatically on hardware change |
| R-23 | Parallel-run dual-entry burden causes owners to abandon onboarding | Medium | High | Make daily reconciliation surface beautiful and 5-min; Legacy Mimic produces a same-day InfoSHOPPE-shaped summary so the dual entry is fast; cap parallel-run at 14 days unless owner explicitly extends |
| R-24 | Legacy Mimic transformations drift as platform features create data the legacy format can't represent | Medium | Medium | Drift logged and surfaced to consumer; mimic per consumer can be deprecated when no longer used; never silently misrepresent |
| R-25 | Reconciliation gate (Act 6) fails repeatedly for a store, blocking onboarding completion | Medium | High | Remediation flow with onboarding specialist; rough-start mode option; remediation cost is recouped because the alternative is a wrong first GST return |
| R-26 | Temporal Cloud workflow state stored outside India region, breaking ADR-012 data residency | Medium | High | **Per ADR-024:** verify Mumbai region availability before commit; if unavailable, self-host Temporal in `ap-south-1` rather than use Temporal Cloud |
| R-27 | Gemini API cross-border data flow violates DPDP localization expectation | Medium | Medium | **Per ADR-026:** PII scrubbing before Gemini calls (Part 19.8); use Vertex AI Mumbai region where available; document the data flows in DPA with stores |
| R-28 | Multi-tenant ERPNext upgrade pushes a breaking change to 50 stores at once on shared bench | Medium | Critical | Stage 2 (multi-bench, region-sharded) reached before tenant 30; canary deploys upgrades to 1 bench first; smoke tests gate promotion; rollback plan tested quarterly |
| R-29 | India Compliance app dependency for Form 52, eInvoice, eWayBill, GSTR-1 generation creates a single point of compatibility risk | Medium | High | Treat India Compliance as a hard dependency in the architecture; pin to known-working versions; subscribe to Frappe India Compliance release notes; have a manual fallback path (export raw transaction data, generate forms via separate tool) for any compliance form during India Compliance outage windows |
| R-30 | FCM messages dropped/delayed by Xiaomi/MIUI, OPPO/ColorOS, Vivo, Realme OEM battery management — affects rider location updates and customer notifications | Very High | High | **Per Part 18.8:** dual-channel design (FCM + foregrounded polling). **Per Part 16.2.4:** rider app uses foreground service for location, with OEM-specific permission onboarding (R-00 screen). Server-side rider liveness check reassigns deliveries on stale ping |
| R-31 | mTLS certificate rotation between Storefront API and Provisioning Agent (Part 21.9) fails silently, breaking onboarding | Medium | Medium | Automated rotation every 30 days; `tls.cert.expires_in_days` Prometheus metric with alert at 7 days; on rotation failure, the Provisioning Agent retains the previous cert until a fresh one is loaded — no provisioning outage, alert fires before expiry |
| R-32 | Postgres → Meilisearch outbox sync drifts, causing search results to lag catalog reality | Medium | Medium | **Per Part 8.12:** lag is measured continuously (unprocessed-row count metric); P3 alert at p99 > 60s for 5 minutes; daily reconciliation job streams Postgres catalog through to Meilisearch and reports any divergence |
| R-33 | Magic List quality at Phase 4 falls below the 70% per-item match rate gate | Medium | Medium | **Per Part 27 (revised):** explicit quality gate measured on real Kerala grocery lists. If <70%, the feature is reframed as "Magic List Beta" with explicit "verify each item" prompts and is not a customer-facing primary feature until matching improves. Avoids over-promising and under-delivering on a UX that's high-visibility |

### 25.2 Quarterly review

Each quarter, the team:
1. Re-rates likelihood and impact.
2. Adds new risks.
3. Closes mitigated risks.
4. Allocates engineering capacity to top mitigations.

---

## Part 26 — Open Questions and Future Work

### 26.1 Open questions for v1

These need explicit answers before or during build:

1. **Brand name and domain** — pick the actual product name. Replace "Quickmart" throughout.
2. **Free tier exact limit** — 100 orders feels right; validate with first 3 stores.
3. **Subscription pricing** — ₹5,000/mo. Test elasticity in Phase 4.
4. **Service polygon size default** — 3 km radius default. Validate.
5. **Razorpay vs Cashfree primary** — Razorpay primary (already committed in ADR-010 via Razorpay Route); Cashfree is the fallback per R-06. This question is settled; kept here only as a reminder to verify in Phase 0.
6. ~~Data residency~~ — settled by ADR-012 (AWS Mumbai). Removed from open questions in v3.0; remaining nuance (Temporal Cloud Mumbai, Gemini cross-border) is tracked as ADR-024 and ADR-026 respectively.
7. **Order timeout for picker acceptance** — 60 seconds initial. Tune in Phase 4.
8. **COD acceptance default** — yes (most Indian stores want COD). Configurable per store.
9. **Refund policy default** — 24-hour window? Per-item or all-or-nothing?
10. **Cancellation policy** — customer cancels free until accepted; after that, charge?
11. **Parallel-run default duration** — 14 days. Validate after first 5 stores; some may need 7, some may need 21.
12. **Reconciliation gate tolerance** — 0.5% trial-balance variance, 95% top-30-stock match. Tune based on first 5 stores' actual data.
13. **Storefront activation prerequisites** (Part 14.2.6) — full list defined; question is whether stock_confidence ≥ 0.7 across 80% SKUs is the right threshold or too strict.

### 26.2 Explicitly out of scope for v1

These are deferred to v2 or later:

- **Customer loyalty programs** beyond basic order history.
- **In-store-pickup** option (customer orders, picks up themselves).
- **Subscription orders** (weekly milk delivery, etc.).
- **B2B / wholesale** mode.
- **Multi-store cart** (order from two stores at once).
- **Recipes / meal kits** as composite items.
- **Advanced demand forecasting** for stores.
- **Auto-replenishment / Material Request automation**.
- **Marketing automation** (segments, campaigns).
- **White-label customer apps** for chain stores.
- **Voice-driven onboarding** in Malayalam.
- **AR product preview** (laughable but mentioned for completeness).
- **Same-store delivery comparison shopping** (showing prices across nearby stores; against the brand promise).

### 26.3 v2 priorities (Year 2)

Based on Phase 6 validation insights:

1. **Loyalty / repeat customer engagement** — store-specific promotions.
2. **Demand forecasting** — help stores stock smarter.
3. **Customer support chatbot** with Gemini.
4. **Supplier integration** — automate supplier orders from low stock.
5. **Multi-language** Hindi, Tamil.
6. **iOS rider app** if Android-only is limiting.
7. **Embedded finance** — store working capital loans (with NBFC partner).
8. **B2B mode** — kiranas ordering from distributors via the platform.

### 26.4 Architectural debt to track

Things we'll do quickly in v1 that need refactoring later:

- Single Postgres instance for all platform data → split into per-domain DBs.
- Single Frappe bench for all tenants → multi-bench, then K8s.
- Hand-tuned routing weights → ML-driven.
- Manual catalog moderation → AI-assisted with reviewer-as-validator only.
- Notification templates as code → admin UI for template editing.
- Single-region deployment → multi-region with read replicas.

---


## Part 27 — The Magic List Feature

### 27.1 Vision

Magic List lets a customer take a photo of a paper grocery list and have every item automatically added to their cart, identified, and quantified. Zero typing, zero searching, zero friction.

The use case is everywhere in Indian households. The wife or mother writes the weekly list on paper. The husband, son, or daughter goes shopping. Today they walk store aisles hunting for each item; with Magic List, they snap one photo and the cart fills itself.

### 27.2 Why this matters strategically

Every quick-commerce app in India has a search bar, categories, and "order again." None of them know how to read a handwritten list in mixed Malayalam-English. The few "scan list" features that exist handle only printed text in a single language.

Magic List is differentiating because it maps to actual user behavior, not idealized app usage. The technical barrier is real — multilingual OCR plus entity matching at scale is not trivial. It converts on first use because the "wow" is immediate. And it compounds with the universal catalog: every list processed makes future lists easier as the platform learns regional vocabulary.

### 27.3 Scope

In v1: printed and handwritten grocery lists, in English, Malayalam, Hindi, and mixed-script. Quantity inference from text or numerals (Latin and Indic digits). A confirmation step before adding to cart.

Out of v1 (per your direction): voice memos, WhatsApp text shares.

Also out of v1, deferred: recipe-to-list conversion ("make biryani for 4" → ingredient list); photo of a previous bill or receipt — that's a different feature with different ambiguity tradeoffs.

### 27.4 The user-facing flow

Magic List is reachable from three places in the customer app: a prominent button on the home screen next to the search bar, a floating action button on the cart screen, and a camera-icon shortcut in the search area.

The flow has four steps. First, **capture** — the camera opens with a guide overlay ("Hold the list flat, fill the frame"), the user snaps a photo or picks from gallery, with support for multiple photos for long lists. Second, **processing** — a loading screen with progressive status messages: "Reading your list..." then "Understanding your items..." then "Matching to products..." Should complete under eight seconds for a typical fifteen-item list. Third, **review** — a list view shows each detected line in one of three states: matched (shows product card with image, quantity, price, tap to change), ambiguous (shows top 3 candidates, user picks), not found (shows the original text, offers manual search). Fourth, **confirm** — user reviews, makes adjustments, hits "Add all to cart."

Several UX principles are binding. Confirmation before commitment — never silently add items the user did not approve. The review step is non-skippable. Show the original text alongside the matched product, so the user can verify the match. Default quantities to user-friendly numbers — if a line says "atta" with no quantity, default to one of the most-common pack size at the resolved store. Failed items don't fail the flow — a 12-item list where 2 items aren't recognized still adds the 10 that worked, with clear "we couldn't find: tomato, oil — search manually?" options. Latency is critical — anything over 10 seconds feels broken; show progress, not a frozen spinner. Privacy clarity — before first capture, show "Your list photo is processed on our servers and deleted within 24 hours."

### 27.5 Architecture overview

The customer app captures the image and uploads it to the Storefront API, which validates the image, stores it briefly, enqueues a parse job, and returns a job ID. A dedicated Magic List worker pool (running under the Storefront service, not as a separate microservice) picks up the job and runs the pipeline. Results are cached in Redis. The customer app receives updates via WebSocket as the pipeline progresses. The user reviews results, confirms, and the confirmed items go into the standard cart.

Reasons for the worker-pool choice rather than a separate service: it's I/O-heavy via Gemini calls, so isolating it from the main HTTP server's event loop is sufficient — full microservice decomposition is premature; failures in Magic List should not affect ordering, which the worker pool achieves; it scales independently with BullMQ.

### 27.6 The pipeline in detail

The pipeline has six stages. Each stage has a clear input and output, can be tested independently, and degrades gracefully if a downstream stage fails.

**Stage 1 is OCR.** Use Gemini Pro Vision for OCR. The reasons are specific. Native multimodal — no separate OCR engine needed. Strong handwriting recognition for major Indian scripts. Mixed-script handling (English + Malayalam in the same image) is handled natively. Single API call instead of OCR plus post-processing. Already in the platform's stack per Architecture Document Part 19.

A nuance from the research: Gemini Vision optimizes for semantic understanding rather than letter-perfect transcription. This is actually fine for Magic List — we don't need character-perfect OCR; we need correct items. A blurry "tomatoes" that Gemini interprets as "tomatoes" matches the catalog correctly even if a few pixels are wrong.

The prompt for Stage 1 instructs Gemini to extract each grocery item exactly as written, in the original script, without translating or normalizing. It outputs a JSON object listing each line with raw text, language hint, and confidence — plus an image-quality flag (clear, blurry, too dark, partial, unreadable) and any warnings. Skip headers like "Shopping List" or "For Sunday." Skip non-grocery content like phone numbers or doodles. Split lines that have multiple items separated by commas. Keep original quantity expressions including in Malayalam or Hindi.

Stage 1's only job is "what does the paper say." Interpretation comes later.

**Stage 2 is line segmentation and cleanup.** Mostly already done by Gemini in Stage 1, but a Python post-processor de-duplicates exact-match lines (Gemini sometimes repeats), strips obvious header/footer noise, and detects lines that are pure quantity expressions ("2 kg") that should be merged into the previous line.

**Stage 3 is entity extraction.** For each line, extract the canonical English item name, the original-script name where applicable, the language, the quantity value and unit, brand if specified, pack size if specified, free-text notes ("the green one", "fresh"), and confidence. This is a separate Gemini call (Flash, faster and cheaper) per batch.

The extraction prompt has critical localization rules. It must use Indian shopkeeper vocabulary, not literal English translations. "Atta" stays as "atta," not "wheat flour." "Dal" stays as "dal," not "lentils." Common Malayalam-to-English mappings are listed (തക്കാളി → tomato, സവാള → onion, etc.). Common Hindi mappings too (टमाटर → tomato, प्याज़ → onion, etc.). Indic digits are converted to Arabic numerals. Ambiguous items ("dal" — which dal?) get the generic name and ambiguity reflected in the confidence score.

**Stage 4 is catalog matching.** For each extracted entity, search the master catalog. This reuses the existing matching infrastructure from Part 8.7 of the main architecture, with one extension: it accepts both English and native-script item names.

The search proceeds in cascading attempts. First an exact-match attempt against the master catalog index using English name plus brand plus pack size. Then a fuzzy-match attempt via Meilisearch's typo tolerance. Then a native-script match if the original-script name exists, against the catalog's multilingual fields (added per Part 27.10). Finally, an AI fallback — if none of those succeed, send to Gemini Flash for matching against top-20 catalog candidates, using the same prompt structure as the existing matching pipeline.

The output is one of three: a single confident match (score above 0.85) which is used directly; multiple candidates (top score 0.5 to 0.85, or multiple competing) which is marked ambiguous and surfaced to the user; or no match (below 0.5) which is marked not-found and the raw text is shown to the user.

**Stage 5 is quantity inference.** Even after extraction, quantities need contextual interpretation. Examples: detected "2 kg" with item "tomato (loose)" means 2 kg of loose tomato; detected quantity 2 with no unit and item "atta 5kg pack" means 2 packets of 5kg atta = 10kg total; quantity null with item "onion" defaults to 1 kg (most common quantity for produce); "1 packet" with item "salt" means 1 of the standard salt pack at the store; "½" with item "ginger" means 0.5 kg (loose item, kg assumed). Inference rules per item type are codified in a config table; ambiguous cases are marked "needs user confirmation."

**Stage 6 is review-list build.** The pipeline emits a structured result: a job ID, status, image quality, the list of items each with its state (matched / ambiguous / not_found), the original raw text, the detected language, the matched product details (or candidates, or nothing), the extracted fields, and any warnings. Aggregate metrics — total lines detected, matched count, ambiguous count, not-found count, total processing time — are also returned for telemetry.

### 27.7 Backend implementation notes

Magic List runs as a worker pool under the Storefront API service rather than as a separate microservice. Reasoning above in Part 27.5.

The endpoints expose: a parse endpoint that accepts the image and returns a job ID; a job-status endpoint that returns the result or a "still processing" indicator; a confirm endpoint that takes the user's chosen items and adds them to the cart (calling the existing cart endpoint internally); a feedback endpoint for storing user corrections (used for model improvement per Part 27.13); and a WebSocket channel for live status updates.

For storage: images upload to S3 or R2 with a 24-hour signed-URL TTL. After processing or 24 hours (whichever sooner), they are deleted. Original images are never stored long-term, even for failed jobs. Result JSON lives in Redis with a 7-day TTL. After 7 days, results are soft-archived to a feedback database (anonymized) for model improvement.

### 27.8 Failure modes

The known failure modes and their handling:

Image too dark or blurry — Gemini reports the quality flag. The user sees "Couldn't read clearly — try again with more light?" with a retake button.

Empty result, no items detected — the user sees "We couldn't find any items in this photo. Make sure it's a grocery list?" Logged as an anomaly.

Gemini timeout exceeding 15 seconds — worker timeout fires. The user sees "Taking longer than expected — try again?" Auto-retry runs once before surfacing.

Mixed-in noise causing many low-confidence lines — best-effort match runs, many "ambiguous" lines. The user cleans up in the review step.

Catalog has zero matches across all lines — usually a sign the list contains regional items not yet in the catalog. The user sees all lines as "search manually" while the team investigates.

Tenant goes offline mid-job — the tenant resolver fails, the job is saved, the user is notified, and the system retries on tenant recovery. This follows the standard pattern from Part 7 of the main architecture.

### 27.9 Latency targets

Image upload to API should be under 2 seconds on 4G. OCR via Gemini Vision should complete in under 3 seconds. Entity extraction via Gemini Flash, batched, should run in under 2 seconds. Catalog matching, parallelized, should finish in under 2 seconds. Total end-to-end under 8 seconds at the 95th percentile. If total exceeds 10 seconds, the user gets a "still working" message with options to wait or cancel.

### 27.10 Catalog extensions needed

To support Magic List well, the master catalog (defined in Part 8 of the main architecture) needs three new fields per master product: a Malayalam canonical name, a Hindi canonical name, and arrays of colloquial names per language (English colloquials like ["dal", "lentils", "pulses"]; Malayalam and Hindi equivalents).

Search indexes are added for each language so the matching pipeline can look up native-script names directly without translation round-trips.

The catalog-seeding pipeline gets a multilingual enrichment pass that runs once per master product. For "Aashirvaad Atta — Whole Wheat — 5kg" it produces a Malayalam canonical name "ആശിർവാദ് ആട്ട — 5 കിലോ", Hindi canonical "आशीर्वाद आटा — 5 किलो", English colloquials including "atta", "wheat flour", "wheat", "flour", and the equivalent native-script colloquials. This is one Gemini call per master, paid once during seeding. Estimated total cost for a full catalog seed is around $50.

### 27.11 Privacy and DPDP compliance

Magic List handles handwritten content from the user's home. This is sensitive PII even when not financial.

The rules are non-negotiable. Image deletion within 24 hours, automated, not opt-in. No image content sent to analytics — only aggregate metrics like line count and confidence distribution. No image used for training without explicit consent — Gemini's data-retention settings are checked, and the API mode that doesn't retain prompts is preferred. Disclosure in the privacy policy with an explicit Magic List section detailing what's processed and retained. A first-time consent prompt before first capture: "We'll process your list using AI. The image is deleted within 24 hours. [Read more] [I agree]." A per-user opt-out — a setting to disable Magic List entirely.

### 27.12 Cost analysis

Per Magic List parse for a typical 15-item list: Gemini Vision Pro OCR is about $0.005, Gemini Flash entity extraction (one batched call) about $0.001, Gemini Flash catalog matching for the few ambiguous items about $0.0005. Total per parse around $0.007.

For 1,000 daily parses, that's $7 per day or roughly $210 per month. Negligible at the unit-economics level.

Cost goes down over time as cache hit rates improve (the same items repeatedly matched), as prompt-output caching covers similar handwriting styles, and potentially as a future optimization adds local OCR fallback for printed-only lists.

### 27.13 Continuous improvement

Each Magic List parse generates training signal. OCR accuracy is measured by user corrections to items versus what Gemini extracted. Match quality is measured by which suggested matches the user accepted versus replaced. Common-but-missing items are identified by raw_text values that consistently end up not_found and get manually searched.

A weekly pipeline anonymizes feedback data, identifies the top 50 "missing" items not in the catalog (these flag for catalog moderation), identifies common misinterpretations (these refine prompts), and identifies items where users frequently reject the auto-match (these adjust matching weights).

Prompts are versioned per the AI Gateway pattern from Part 19.4. New versions are A/B tested against baseline before promotion.

### 27.14 Why this works in v1

The reason this is feasible without exotic ML infrastructure is that Gemini Pro Vision handles multilingual handwriting natively, the entity extraction is a structured-output task LLMs do well with good prompts, the catalog matching reuses existing infrastructure, and the user always confirms before commit so model imperfections are forgiven by design.

The hard part isn't the AI — it's the UX. Making the confirmation step fast and non-annoying. Making failure modes recoverable. Showing enough trust signal (raw text alongside matched product) that users believe the system.

### 27.15 Future evolution

In v2 and beyond, the pipeline can extend in several directions. Voice memos could use the same pipeline with audio input plus Gemini. Recipe-to-list — "make sambar for 4" producing an ingredient list with quantities — is a natural extension. Reuse last list — showing recently-parsed lists for one-tap reorder. Family lists — shared lists between family members on different accounts. Smart suggestions — "you often add curry leaves to lists like this" preempting missing items.

### 27.16 Testing strategy

Specific to Magic List, four testing approaches matter. First, a test corpus of 500+ real grocery lists collected from friends and early users, categorized by language, handwriting clarity, and length. Run regressions on this corpus per prompt change. Second, confidence calibration — periodically check that high-confidence matches are actually correct ≥95% of the time. Third, an end-to-end synthetic monitor every 30 minutes runs a known test list through the pipeline. Alert if matched_count drops. Fourth, user-feedback dashboards tracking per-day Magic List satisfaction score, drop-off in the review step, and items frequently overridden.

### 27.17 Phase-4 quality gate (per R-33)

Magic List is differentiating IF it works well. If it doesn't, it's a high-visibility "AI feature that doesn't deliver" — exactly the wrong impression to leave on a new user. v4.0 introduces an explicit quality gate at Phase 4 (when the customer app launches publicly).

**The gate:** before Magic List ships as a primary entry point on the customer app home screen, it must achieve **≥70% per-item correct-match rate** on a held-out test corpus of 200 real Kerala grocery lists collected from pilot users. "Correct match" means the user accepts the suggested product without changing it during review.

**Sub-metrics measured at the same time:**
- Lists with 100% correct matches: target ≥30%.
- Lists where the user adds at least one item to cart: target ≥80% (i.e., even imperfect lists usually produce some value).
- Median review-step duration: target ≤20 seconds for a 15-item list (longer = the matching is producing noise).
- p95 end-to-end pipeline latency: target ≤8 seconds.

**If the gate fails:**

1. **Magic List ships as "Magic List Beta" with explicit "verify each item" framing.** The home-screen entry point is moved to a less prominent location (e.g., search-bar overflow). The review step shows "Beta — please double-check each item" copy.
2. The team commits a focused 2-week effort on the dominant failure mode identified in the corpus (typically: handwriting recognition for a specific script, or catalog gaps in a specific category).
3. Re-evaluate the gate after the focused effort. If still failing, accept that Magic List is a v2 feature and document the rework needed.

**Why this matters:** in research-grade ML pipelines (which Magic List is, regardless of how the engineering team frames it internally), shipping below quality threshold creates a reputation hit that's hard to recover from. Better to ship a smaller, more confident feature that becomes a delight than to ship the splashy version that disappoints. This gate makes the trade-off explicit rather than discovering it post-launch.

---

## Part 28 — agency-agents Integration

### 28.1 What `agency-agents` actually is

The `msitarzewski/agency-agents` repository is a collection of AI agent personality and role definitions designed for AI coding assistants — Claude Code, GitHub Copilot, Cursor, Aider, Windsurf, Gemini CLI, and others.

It is not a runtime agent framework like LangGraph, CrewAI, or AutoGen. It is not an orchestration platform. It is not a library you import into application code. It is not an MCP server.

It is roughly 144 markdown files, each defining a specialist persona — Frontend Developer, Backend Architect, Security Engineer, Code Reviewer, Database Optimizer, and so on. Each persona has a personality, mission, deliverables, success metrics, and workflow. The files are installed into the AI tool's configuration directory (for example, `~/.claude/agents/` for Claude Code). Personas are activated by referencing them in the AI tool's chat: "Use the Backend Architect agent to design this API."

The implication is important: agency-agents is a development-time productivity tool, not a production runtime component. It does not appear in customer-facing code paths. It does not affect Magic List, the Bridge, or any other architectural component at runtime.

### 28.2 How it fits into the Quickmart project

There are two complementary uses.

**Use Case A — As a coding-assistant productivity layer.** When developers (or AI coding agents) work on the codebase, they invoke specific personas for specialized tasks. Building the Bridge layer activates Backend Architect. Writing customer app screens activates Frontend Developer plus Mobile App Builder plus UX Architect. Reviewing a PR activates Code Reviewer plus Security Engineer. Debugging a slow query activates Database Optimizer. Onboarding a new engineer activates Codebase Onboarding Engineer. Designing the routing engine activates Software Architect plus AI Engineer. Investigating an incident activates Incident Response Commander plus SRE. Building Magic List prompts activates AI Engineer plus Voice AI Integration Engineer (which despite the name handles structured-extraction pipelines well) plus Technical Writer for prompt documentation.

Each persona is a markdown file copied to the AI tool's agents directory. When you invoke "use the Backend Architect," the AI follows that persona's instructions for the duration of that task.

**Use Case B — As a template for Quickmart-specific custom agents.** The repo's structure (frontmatter, sections, deliverables, success metrics) is a good template for Quickmart-specific agents your team writes for repeated tasks. Examples: a Quickmart Bridge Engineer agent with deep knowledge of your specific Bridge architecture, custom field mappings, and idempotency rules. A Quickmart ERPNext Specialist who knows your `connector_app` versioning, custom DocTypes, and tenant-isolation patterns. A Quickmart Onboarding QA agent that reviews changes to the migrator wizard against your UX rules. A Quickmart Routing Engine Tuner specialized for the scoring function and fairness constraints.

These would live in your repo at `.agents/quickmart/` and be installed alongside agency-agents.

### 28.3 Installation approach

Add agency-agents as a Git submodule pinned to a specific commit. This makes the version reproducible across the team. The repo ships an installer script that auto-detects which AI tools each developer uses locally and copies (or symlinks) the agent files into the right place for each one.

Each developer runs the installer once on their machine after cloning. Custom Quickmart agents from `.agents/quickmart/` are installed alongside via a small companion script that reads the same target directories.

### 28.4 Phase-mapped recommendations

Mapped to the Build Plan in Part 23 of the main architecture document:

In Phase 0 (Design), the most useful personas are Software Architect for finalizing architectural decisions, Product Manager for PRD-style writeups, Technical Writer for documentation protocol setup, and UX Researcher plus UX Architect for app design.

In Phase 1 (Foundation slice), reach for Backend Architect for Bridge and Storefront API design, Database Optimizer for Postgres schemas including PostGIS, Frontend Developer plus Mobile App Builder for the customer app v0, Senior Developer for the critical path bits, and Code Reviewer to set up PR review patterns from day one.

In Phase 2 (Migrator), the relevant ones are AI Engineer for the catalog matching pipeline, Voice AI Integration Engineer for Magic List and OCR pipeline thinking (closest fit despite the name), and Codebase Onboarding Engineer for documenting `connector_app`.

In Phase 3 (Fulfillment), use DevOps Automator for CI/CD maturity, Mobile App Builder for picker and rider apps, and Performance Benchmarker to load-test the routing engine.

In Phase 4 (Pilot), bring in SRE for production reliability practices, Incident Response Commander for runbooks for first incidents, and Security Engineer for the first proper security review.

From Phase 5 onward, add Threat Detection Engineer for fraud monitoring and Compliance Auditor for DPDP and GST compliance audit.

### 28.5 What agency-agents does NOT solve

Critical clarity to prevent confusion. Magic List runtime — Magic List is built with Gemini API calls in production code, as detailed in Part 27; agency-agents is for the engineers building Magic List, not the running system. Customer-facing AI features use Gemini directly through the AI Gateway from Part 19, not agency-agents. Production monitoring is the observability stack from Part 20, not agency-agents. Anti-hallucination protocols at runtime are covered in Part 29 and the documentation protocol.

agency-agents is fundamentally a way to give AI coding assistants better instructions for specific tasks. That's it. Powerful for development velocity, irrelevant for runtime architecture.

### 28.6 Custom Quickmart agents — what they encode

The custom Quickmart agents serve a second purpose related to Part 29: they encode binding architectural constraints that an AI coding agent cannot ignore.

For example, a "Quickmart Bridge Engineer" agent's instructions include rules such as: always include tenant_id as a required parameter on every Bridge operation; always check `Platform Order Map` for idempotency before creating Sales Orders; never write to ERPNext's MariaDB directly from the Bridge; always wrap multi-step writes in a Temporal workflow with explicit compensation steps; always log with tenant_id and request_id in structured fields.

When an AI tool is configured with these agents, it has those rules in its prompt context. Combined with the documentation protocol's verification gates from Part 29.13, this materially reduces hallucinated output. An AI agent given a vague instruction like "speed up the Bridge" won't suggest direct database writes as a solution because the agent's persona forbids it.

### 28.7 Recommended reading order for the team

Each engineer should read these specific agency-agents files within their first week, in this order:

First, `engineering/engineering-codebase-onboarding-engineer.md` — sets the tone for understanding before changing. Second, `engineering/engineering-software-architect.md` — establishes architecture vocabulary. Third, `engineering/engineering-code-reviewer.md` — review standards. Fourth, `engineering/engineering-incident-response-commander.md` — what to do when things break. Fifth, `testing/testing-reality-checker.md` — quality gates. Sixth, the custom Quickmart agents in `.agents/quickmart/`.

For non-engineering roles: product managers read `product/product-manager.md` and `product/product-feedback-synthesizer.md`. Designers read `design/design-ux-architect.md` and `design/design-ui-designer.md`.

### 28.8 Maintenance over time

The submodule is pinned to a specific commit for reproducibility. A quarterly review pulls latest, evaluates new agents, and decides if any are worth adopting. New versions of agency-agents do not auto-propagate. Updating is a deliberate decision logged in an ADR.

### 28.9 Summary

agency-agents is a developer-experience accelerator, not architecture. It speeds up coding-assistant interactions for the whole team and provides a template for project-specific specialist agents. It does not appear in production code paths and has no runtime effect on Quickmart customers or operations.

This decision is logged as ADR-014: Adopt agency-agents for development workflow.
---

## Part 29 — Documentation Protocol

### 29.1 Why this exists

When a feature breaks at 2 AM and an on-call engineer (human or AI) needs to fix it, they should be able to find the answer in 90 seconds. Not through code archaeology. Not through Slack search. Not by paging the original author.

The documentation protocol is the contract that makes this possible. It defines what gets documented, where it lives, who owns it, when it's updated, and how it interlinks. The protocol applies to every feature, every architectural decision, every incident, every change. It is not optional, and it is enforced via CI checks (described in Part 29.15).

The protocol is also explicitly designed for AI coding agents who frequently work on the codebase. AI agents read documentation more thoroughly than humans and benefit disproportionately from clear, machine-readable structure.

### 29.2 The eight document types

Every form of project knowledge falls into one of these types. Anything that doesn't fit is either redundant or belongs in a sub-type.

**PRD (Product Requirements Document).** Captures what we're building and why. Lives at `docs/prd/`. Lifetime: until shipped, then archived.

**ADR (Architecture Decision Record).** Captures why we chose a specific technical approach. Lives at `docs/adr/`. Permanent — ADRs become immutable once accepted; if the decision changes, a new ADR supersedes the old one.

**FEATURE.md.** Captures how a specific feature works end-to-end. Lives at `docs/features/`. Living document, updated alongside the feature.

**RUNBOOK.md.** Captures how to handle a specific operational scenario. Lives at `docs/runbooks/`. Living, version-controlled.

**CHANGELOG.md.** Captures what changed in this component, when. One per service or app, at the root of that service's directory. Append-only.

**POSTMORTEM.md.** Captures what broke and what we learned. Lives at `docs/postmortems/`. Permanent and immutable once published.

**DEBUGPLAYBOOK.md.** Captures how to diagnose specific failure modes that aren't outright outages. Lives at `docs/playbooks/`. Living.

**README.md.** Captures what this thing is and how to develop on it. One per package. Living, kept current with code.

These eight together form the Doc Graph — every other doc is implementation detail of one of these.

### 29.3 The Doc Graph

The eight types interlink in a specific shape. A product question — "Why does Magic List exist?" — lands on a PRD. The PRD references the ADRs that document the technical choices made to realize it. The ADRs are implemented in a feature, captured in a FEATURE.md. The FEATURE.md lists its owner, its tests, its code paths, and links to the runbooks for known failure modes and the playbooks for diagnostic patterns. When an incident occurs, the on-call follows the runbook. If the incident is severe, a postmortem is written, which may itself produce a new ADR (for example, "we will standardize backoff for all AI calls"), which feeds back into the FEATURE.md as an updated section.

The graph is bidirectional. A PRD links to its ADRs, ADRs link back to their PRD. A FEATURE.md links to its runbooks, runbooks link back. This bidirectionality is enforced via link checking in CI.

### 29.4 The PRD

A PRD answers four questions in order. What is the problem and for whom? What does success look like in measurable terms? What's in scope and what's explicitly out of scope? What architectural considerations and ADRs flow from this?

A PRD has a status: Draft, In Review, Approved, Building, Shipped, or Archived. It has an owner (the product DRI) and an approver. It tracks open questions with assigned owners, a decision log of choices made along the way, and links to related docs.

The discipline that makes PRDs useful: they ask for outcomes, not implementations. A PRD that says "we will use Gemini Vision" has leaked architecture into product. That sentence belongs in an ADR. A PRD that says "users must be able to convert a paper list into a cart in under 30 seconds" is doing its job — it sets the outcome and lets the ADRs work out how.

### 29.5 The ADR

An ADR captures one architecturally significant decision. It records the context (what problem and constraints drove this), the decision drivers (cost, latency, security, team skills, etc.), the considered alternatives with explicit pros and cons, the chosen option, and the consequences — both positive and negative, plus risks.

An ADR has a status: Proposed, Accepted, Superseded, or Deprecated. It has owners (the engineer responsible, reviewers, optionally an approver). It has a date.

Three rules make ADRs work over time. First, accepted ADRs are immutable — if the decision changes, a new ADR supersedes the old one with a link between them. This preserves the historical reasoning. Second, ADRs are short — typically one page. If they need more, they link to evidence (benchmarks, tickets, RFCs) rather than embedding it. Third, ADRs are storied — they explicitly list the alternatives that were rejected, because the value isn't just the chosen path but the reasoning that excluded other paths.

An ADR is the thing a future engineer reads when they ask "why did we build it this way?" If the answer requires asking the original author, the ADR has failed.

### 29.6 The FEATURE.md — the most important document type

This is the day-to-day reference for "how does this thing work?" Every customer-visible feature has one.

A FEATURE.md has fourteen mandatory sections. The first three set context: what it does in plain language readable by a non-technical person; why it exists, with a link to the PRD; and the user-facing behavior step-by-step, the way a tester or customer support person needs to read it.

The next two cover technical shape: an architecture overview with a diagram and a list of involved components, and a section on the APIs the feature owns plus the external APIs it calls.

The middle sections cover state and configuration: the data model (tables, Redis keys, S3 paths, what's stored where with what TTL), and configuration (environment variables, feature flags, tenant settings).

The next three are operational. Observability lists the key metrics the feature emits, the logs it produces and how to search them, the dashboards that visualize its health, and the alerts that fire on degradation. Failure modes is a table: every known failure, what it looks like, what the user sees, and which runbook handles it. Security and privacy covers DPDP scope, data classification, retention policy, logging restrictions, and encryption.

The last three are practical. Rollout describes how the feature was deployed (feature flags, canary percentage, expansion plan). Known limitations and gotchas lists things that "look like bugs" but are intentional or known. Related links to the PRD, ADRs, runbooks, playbooks, and code paths.

The 90-second test from Part 29.19 is satisfied if a stranger can read the FEATURE.md and understand the feature well enough to debug it. If they can't, the FEATURE.md is incomplete.

### 29.7 The RUNBOOK.md

For specific operational scenarios. One file per scenario.

A runbook has a clear summary of what's happening, the severity classification, detection signals (which alert fires, what the dashboard looks like, what users report), and a diagnosis section listing the first checks. It has a table of common causes with their indicators and fixes. It has resolution steps broken out by scenario — different causes have different remediations. It has verification steps to confirm the fix worked. It has communication guidance — who to tell, internal and external. And it links to related runbooks, playbooks, and the FEATURE.md.

A runbook is drilled, not just written. The "last drilled" date is in the runbook's metadata. If a runbook hasn't been drilled in 6 months, it's suspect — it might be stale relative to the system.

### 29.8 The POSTMORTEM

Written for every P1 incident, and any recurring P2. Immutable once published.

A postmortem opens with a summary — what happened, severity, duration, impact. Then a precise timeline in IST with timestamps for detection, acknowledgment, diagnosis, mitigation, and resolution. Then the impact in concrete terms: users affected, money lost, support tickets generated, brand impact.

The core of the postmortem is the root cause. Not the trigger — the underlying structural reason it was possible to happen. A postmortem that says "an engineer pushed a bad config" is incomplete; the real question is why the bad config wasn't caught and why the system was vulnerable to it.

Then "why didn't tests catch this?" — a section that surfaces the testing gap. Then "what went well" and "what went poorly" — both honest. Then action items in a table with owners and due dates. Then lessons learned — short, generalizable principles.

Postmortems are blameless. The point is to fix systems, not blame humans. Language like "the engineer should have noticed" is replaced with "the system did not surface the issue."

### 29.9 The DEBUGPLAYBOOK

For diagnosing fuzzy "feature works but seems off" issues — different from runbooks, which handle outright outages.

A playbook starts with a symptom: what's the visible signal that triggers using this playbook? Then a hypothesis space — the candidate causes, ranked or grouped. Then a set of diagnostic queries — actual SQL or analytics queries the engineer runs to differentiate hypotheses. Then a decision tree: based on which queries return what, which hypothesis is most likely. Then remediation playbooks per cause — typically short, five to ten lines each.

The discipline a playbook enforces: when something "feels off," you don't guess. You run the queries, walk the tree, and act on evidence.

### 29.10 The README per package

Every app, service, package, and Frappe app has a README at its root. Mandatory sections are: purpose (one paragraph: what is this and what's it for), quickstart (exactly the commands needed to get this running on a fresh machine), tech stack (language, framework, key libraries), key files (entry points and major directories), configuration (environment variables required, with examples but no secrets), tests (how to run them, what they cover), owner (handle of the current DRI, with reference to the CODEOWNERS file for changes), and related docs.

The README is what a new engineer reads first. If they can't go from "I cloned the repo" to "I have this package running locally" using only the README, the README has failed.

### 29.11 The CHANGELOG per service

Each service or app has its own CHANGELOG, append-only, following the Keep a Changelog convention. Each release has a version, a date, and sections for Added, Changed, Deprecated, Removed, Fixed, and Security. An "Unreleased" section accumulates work since the last release.

The discipline: every PR that ships a user-visible change updates the CHANGELOG. PR review checks for it.

### 29.12 The lifecycle

When a feature is built, it goes through a defined sequence. A PRD is created in Draft, reviewed, and moved to Approved. ADRs are written for major technical decisions. A FEATURE.md is created with at minimum the first five sections filled, and the rest marked TBD if not yet known. As code is written, each PR updates the relevant FEATURE.md sections. Before the feature ships to canary, all sections of the FEATURE.md are filled, at least one runbook exists for known failure modes, and the observability dashboard exists. When the feature ships, the PRD status moves to Shipped, the FEATURE doc status to Live, and the CHANGELOG is updated.

When something breaks, the on-call follows the applicable runbook. If the incident is P1 or recurring P2, a postmortem is written within five business days. The postmortem may produce: new ADRs to prevent recurrence, updates to the FEATURE.md with lessons learned, updates to the RUNBOOK with a better resolution path, a new playbook for a new diagnostic pattern, and action items tracked in the issue tracker.

When an architectural change happens, a new ADR is written in Proposed status, reviewed at the architecture forum, and moved to Accepted. If it supersedes an old ADR, the old one's status changes to Superseded with a link to the new. Affected FEATURE docs are updated. The code change is tracked back to the ADR via the PR description.

### 29.13 The anti-hallucination protocol

This is a specific subset of the documentation protocol designed to prevent AI coding agents from generating wrong, fabricated, or outdated information.

**Rule 1: Cite the source.** Every claim in code comments, PR descriptions, or commit messages that references project knowledge must cite a doc. Comments like "Per FEATURE-magic-list § 5.1, this endpoint is rate-limited to 10/hour/user" are the norm, not the exception. PR descriptions must cite the relevant FEATURE, ADR, or PRD. The PR template makes this explicit and required.

**Rule 2: No invented facts.** When an AI agent (or human) doesn't know something, the protocol is: search the docs first; if not found, ask in the PR or ticket; if asked to proceed without an answer, write a TODO with an explicit `// UNCONFIRMED:` marker. Never write code that "looks right" without verification. The UNCONFIRMED marker is grep-able and reviewed before merge — CI blocks merges that contain it.

**Rule 3: Fact-check assertions.** A monthly job (manual at first, automatable later) goes through random samples of FEATURE.md files and verifies cited endpoints actually exist with claimed signatures, cited config flags actually exist with claimed defaults, cited metrics actually exist in dashboards, and cited code paths actually exist. Any drift triggers an issue.

**Rule 4: Living docs vs frozen docs.** ADRs, once accepted, and postmortems are immutable — the historical record is the value. FEATURE.md, RUNBOOK.md, and README.md are living and must reflect current state. For mutable docs, a `last_reviewed` field is mandatory; docs whose `last_reviewed` is more than 180 days old trigger a stale-doc alert.

**Rule 5: AI-generated content is labeled.** If documentation is drafted by an AI agent and not yet human-verified, the section is marked with a clear note: "This section was drafted by AI on [date]. Verified by: [handle] on [date]." Unverified AI sections are visible to readers as such until a human signs off.

### 29.14 Linking conventions

Every doc cross-link uses relative paths within the repo for internal docs, so they survive moves and renames better than absolute paths. External links (Figma, Notion, status pages) use full URLs and are tagged with a comment so a future link-checker knows they're expected to resolve externally.

### 29.15 CI enforcement

A GitHub Actions workflow runs on every PR. It checks links — every internal link in changed docs must resolve. It checks doc completeness — every FEATURE.md must have all required sections, every ADR must have status, date, and owner. It checks for stale docs as a warning rather than a hard failure. It blocks merge if `// UNCONFIRMED:` markers are present in the changed code.

The enforcement is mechanical because human reviewers reliably miss this kind of structural check. The point isn't gotcha — it's automation of the boring parts so reviewers can focus on substance.

### 29.16 Review cadence

Different doc types are reviewed at different cadences. Per-PR, the author and reviewer cover any new or modified docs in that PR. Weekly, the engineering DRI reviews new PRDs, ADRs, and postmortems. Monthly, the tech lead runs a stale-doc check and a sample fact-check. Quarterly, the team re-reads the top-10 most-referenced docs to verify they're still accurate. Yearly, the founders do a full architecture document review.

### 29.17 Tooling

Several tools make the protocol smooth. `adr-tools` is a CLI that scaffolds new ADRs with the right numbering. `lychee` is a link checker. `markdownlint` enforces consistent markdown style. The repo includes a `new-doc.sh` script that scaffolds a new document of any of the eight types, copies the template, and opens it for editing — this removes the friction that often kills documentation discipline.

### 29.18 Anti-patterns to avoid

A few patterns reliably degrade documentation over time.

Code as documentation. Code shows what; docs show why. They are not substitutes.

Stale TODOs. TODOs without owners and dates accumulate forever. They are deleted on sight.

Wiki-rot. Docs that nobody reads should be archived, not preserved. Quarterly review surfaces these.

Snowflake docs. A doc with a unique structure that doesn't match any template is a smell. Either rewrite to fit a template or split into the right pieces.

Documentation as ceremony. If a doc isn't being read, the protocol has failed for that doc. Investigate why before forcing more docs of that type.

Hidden knowledge. Anything that lives only in someone's head is a liability. The protocol's job is to capture it before that person leaves.

### 29.19 The 90-second test

The protocol's success metric is operational. When an unfamiliar engineer (or AI agent) gets paged for a feature they've never touched, can they find the FEATURE.md in under 30 seconds? Understand the failure mode in under 30 seconds? Find the runbook in under 30 seconds?

If yes, the protocol is working. If no, the docs need restructuring.

This test is run informally during onboarding (give a new engineer a real but low-severity issue and see how long it takes them to get to the right doc) and explicitly during quarterly reviews.

### 29.20 Templates directory

All templates live at `docs/templates/`. There is one file per document type — PRD, ADR, FEATURE, RUNBOOK, POSTMORTEM, PLAYBOOK, and a package README template. The `new-doc.sh` helper copies the appropriate template, fills in the type-specific metadata (number, slug, date), and opens it in the user's editor.

The templates themselves are the source of truth for what each document type contains. They are versioned in the repo and reviewed when new sections are added or removed.

---

## Part 30 — Production-Grade Repo and CI/CD

This part describes the structure and discipline of a production-grade repository for the Quickmart platform — what to set up, why, and in what order. It is opinionated and tailored to the architecture in this document. It does not include code; the implementation belongs in the repo, not in this spec.

### 30.1 The shape of the repository

The repository is a monorepo. All eight client apps, all five backend services, the custom Frappe app, the shared packages, the infrastructure manifests, and all documentation live in one Git repository. This choice is deliberate; the alternative (polyrepo, one repo per service) is operationally simpler at first but rapidly becomes painful when changes span services — and almost every meaningful Quickmart change does.

The top-level layout has eight directories with clear purposes. `apps/` contains every customer-facing or operator-facing application — the customer mobile app, the customer web PWA, the operator dashboard, the picker app, the rider app, the owner portal, the admin dashboard, and the onboarding wizard. `services/` contains the backend services — the storefront API, the bridge, the notification service, the tenant provisioning service, and the AI gateway. `frappe-apps/` contains the custom Frappe app `connector_app` that installs into every tenant's ERPNext. `packages/` contains shared libraries — API types, shared utilities, prompt definitions, the design system, and shared TypeScript and ESLint configs. `infra/` contains infrastructure-as-code: Terraform for cloud resources, Kubernetes manifests, and Docker Compose for local development. `docs/` contains all documentation per Part 29 — PRDs, ADRs, features, runbooks, postmortems, playbooks, templates, and API specs. `scripts/` contains operational scripts that span the repo. `tools/` contains development tooling, including the agency-agents submodule. The `.agents/` directory at the top level holds custom Quickmart AI agents per Part 28. The `.github/` directory holds CI workflows and issue/PR templates.

This layout is not arbitrary. `apps/` and `services/` are the runtime artifacts; `packages/` is the shared substrate; `infra/` and `frappe-apps/` are deployment artifacts; `docs/`, `scripts/`, `tools/`, `.agents/`, and `.github/` are development artifacts. The separation makes path-based CI filters straightforward and makes it obvious where new code goes.

### 30.2 Choice of tools

The toolchain is chosen for the specific tech stack: TypeScript and Node.js for client apps, frontend, the Storefront API, the Bridge, and `store-edge-service`; Dart and Flutter for mobile apps; Frappe Python for the `connector_app` (the only Python in the stack — see ADR-030).

For JavaScript and TypeScript, the package manager is **pnpm** with workspaces. pnpm is chosen over npm and yarn for two reasons: it's significantly faster for monorepos due to its symlink-based `node_modules`, and its strict dependency resolution prevents phantom dependencies that npm and yarn allow.

The build orchestrator is **Turborepo**. Turborepo provides task scheduling, dependency graph analysis between packages, and aggressive caching — both local and remote. Its key feature for the Quickmart use case is "affected detection": running CI only for packages that changed (and packages that depend on them) rather than the whole repo. With ~25 distinct packages, this is the difference between a 30-minute CI run and a 5-minute one.

For the connector_app (Python), the package manager is **uv**. uv is roughly 10x faster than pip-tools or Poetry for installs, has a clean lockfile model, and integrates well with monorepos. The `connector_app` has its own `pyproject.toml` and its own virtual environment, but since it's deployed via Frappe's `bench` tooling, the Python toolchain is contained to that one app.

For Dart and Flutter, **melos** is the multi-package coordinator. It plays a similar role to pnpm workspaces for the Flutter side of the repo.

For the Frappe app, the standard **bench** tooling is used. The connector_app lives in the repo at `frappe-apps/connector_app/` but is deployed via bench's standard install flow.

For commit hygiene, **Husky** runs Git hooks, **lint-staged** runs formatters and linters only on changed files in pre-commit, and **pre-commit** (the cross-language tool) runs additional checks like trailing whitespace, large files, and **gitleaks** for secret detection.

For changelogs and versioning, **Changesets** is used. When a PR makes a user-visible change, the author runs `pnpm changeset` and answers a few prompts; this generates a markdown file describing the change. At release time, Changesets aggregates these into per-package CHANGELOGs and bumps versions.

### 30.3 Code quality baseline

Every TypeScript file is checked by **ESLint** with a shared config in `packages/eslint-config/`. Strict mode is on. The `any` type is allowed only with explicit justification in a comment. Console logs are linted as warnings.

Every TypeScript file is formatted by **Prettier**. The config is small and consistent: 100-char line width, single quotes, trailing commas, semicolons, two-space indent, LF line endings. There is no negotiation about formatting; Prettier wins.

Every Python file is checked by **ruff** for linting and formatting (ruff replaces black, isort, flake8, and pyupgrade in one tool). Type checking is via **mypy** in strict mode — full type hints are mandatory. Run-time validation of API payloads is via **Pydantic**.

Every Dart file is checked by `dart analyze` and formatted by `dart format`.

The convention is enforced at three layers. The pre-commit hook runs on every commit locally. CI re-runs the same checks because pre-commit can be bypassed with `--no-verify`. Pull request status checks block merge if any check fails.

### 30.4 Local development

A `docker-compose.yml` at `infra/docker-compose/dev.yml` brings up the dependencies: Postgres with PostGIS for geo, Redis, Meilisearch for search, MailHog for fake email, and a single-tenant ERPNext for testing. A top-level Makefile exposes `make dev` (start everything), `make dev-down` (stop), `make dev-clean` (stop and wipe data), `make install` (install all package dependencies across the monorepo), `make lint`, `make fmt`, `make test`, and `make reset`.

Engineers do not need to install Postgres or Redis on their machine. Docker provides everything. The only host-machine prerequisites are Node 20+, Python 3.11+, Docker, Git, Flutter 3.22+, plus the global tools pnpm, uv, pre-commit, and adr-tools.

Environment variables are managed via `.env.example` files at every level. Each engineer copies `.env.example` to `.env.local`, fills in development keys (provided by the team via a secure channel — never committed to the repo), and the services pick them up automatically. **Real production secrets never appear in `.env` files**; they live in AWS Secrets Manager or HashiCorp Vault and are injected by the deployment environment.

### 30.5 The CI pipelines

There are three CI workflows, each with a clear purpose.

**The PR validation workflow** runs on every pull request. It detects which paths changed (apps, services, frappe, docs, infra) and runs only the relevant checks. It validates the PR title follows Conventional Commits (feat, fix, docs, chore, etc.). It runs format checks, lints, and type checks for affected TypeScript packages using Turborepo's affected-only filter. It runs ruff and mypy for affected Python services. It runs the test suites for affected packages. It runs documentation checks: every internal markdown link must resolve, every FEATURE.md must have all required sections, every ADR must have proper metadata, no `// UNCONFIRMED:` markers in code. It runs security scans: gitleaks for accidental secrets, Trivy for vulnerable dependencies. The workflow's final job aggregates results and is the only one required by branch protection — this keeps the protection rule simple even as individual checks are added or removed.

**The staging deployment workflow** runs on every push to `main` (which only happens via merged PR). It detects which services changed since the last deployment. For each changed service, it builds a Docker image with multi-stage builds for minimal image size, tags it with the Git SHA and `staging-latest`, pushes it to ECR. It then deploys the new images to the staging Kubernetes cluster using rolling updates. It runs smoke tests against the staging environment (health endpoints, basic flows). For frontend apps that build to static sites (the customer web PWA, operator dashboard, owner portal), it deploys to Vercel. It posts the result to Slack.

**The production deployment workflow** is manual (`workflow_dispatch`) and gated. The triggering engineer specifies which service to deploy and which Git SHA. The workflow first runs preflight checks: the SHA must already be running in staging, and the SHA must have passed all PR checks. It then deploys to production as a canary with 10% of traffic, waits 5 minutes, checks error rate and latency metrics, and either promotes to 100% or rolls back. Production smoke tests run after promotion. Slack notification posts the result.

The split into three workflows is deliberate. PR validation is fast and frequent. Staging deployment is automatic to keep staging fresh. Production deployment is deliberate, gated, and observable.

### 30.6 Environments and promotion

Three environments: local, staging, production. Each has its own Kubernetes cluster (or, in early phases, single VM with Docker Compose for staging). Each has its own Postgres, Redis, Meilisearch, and ERPNext deployment. Each has its own Razorpay account (test mode for local and staging, live for production). Each has its own Gemini quota and API key.

Code reaches production only by passing through staging. There is no "hotfix to production" path that skips staging — even urgent fixes go through the same pipeline because skipping it is how outages get worse. Hotfixes are accelerated, not bypassed: a hotfix gets a tightly-scoped PR merged to main, deployed to staging, smoke-tested for 5 minutes, then promoted.

Staging is meant to be production-like in shape but not in scale. The same Kubernetes manifests, the same service topology, the same tools — different secrets, smaller resource limits, smaller databases, lower replica counts. Test data in staging is anonymized but realistic.

### 30.7 Secrets management

Secrets never enter the repo. Pre-commit's gitleaks check catches accidental commits and blocks them. CI re-runs gitleaks as a backup.

For local development, secrets live in `.env.local` files that are gitignored. The team distributes development keys via a secure password manager.

For staging and production, secrets live in **AWS Secrets Manager**. Services read them at startup via the AWS SDK or via Kubernetes secret injectors. Secrets are rotated on a schedule: Razorpay keys every 180 days, ERPNext API keys per tenant every 90 days, internal service tokens every 90 days, JWT signing keys every 365 days with overlap.

GitHub Actions Secrets store the AWS credentials needed for CI itself to access Secrets Manager and to deploy. These are scoped tightly — the staging deploy role can only deploy to staging, the production deploy role requires manual approval.

### 30.8 Anti-hallucination tooling at the repo level

In addition to the documentation-protocol enforcement from Part 29, the repo includes specific configuration files that constrain AI coding agents.

A `.cursorrules` file at the repo root provides instructions to Cursor users. A `.github/copilot-instructions.md` file does the same for GitHub Copilot. A `.claude/CLAUDE.md` file does the same for Claude Code.

All three contain the same core guidance, adapted to each tool's expected format. The guidance lists the architectural invariants from Appendix B of the architecture document — Bridge is the only path to ERPNext, universal catalog is platform-owned, SaaS-only no commission, single-store carts, etc. It lists the binding rules — never invent endpoints or schemas, never reference services not in the architecture document, use `// UNCONFIRMED:` markers when unsure (which CI will catch). It lists the project's style requirements — TypeScript strict mode, full Python type hints, structured JSON logs only, tests are not optional.

When an engineer asks an AI tool to make a change, these files are automatically in the AI's prompt context. The AI thus operates with the project's invariants embedded, not as suggestions.

The custom Quickmart agents in `.agents/quickmart/` (per Part 28) layer additional specialist context on top of these baseline rules.

### 30.9 Observability scaffolding

A shared package, `packages/observability/`, provides structured logging, metrics emission, and tracing initialization with consistent shape across all services. Every service imports from this package rather than rolling its own logger. Logs are JSON with mandatory fields (timestamp, service, level, request_id, tenant_id where applicable, user_id where applicable). Metrics are emitted via Prometheus format with consistent naming. Traces use OpenTelemetry.

Locally, traces and metrics go to a Grafana stack running in Docker Compose. In staging and production, they go to the hosted observability provider per Architecture Document Part 20.

This package is one of the most important packages in the repo: it makes observability a default rather than a per-service concern.

### 30.10 Repo structure for the documentation protocol

The `docs/` directory has subdirectories for each of the eight document types: `prd/`, `adr/`, `features/`, `runbooks/`, `postmortems/`, `playbooks/`, `templates/`, plus `api/` for OpenAPI specs.

The `templates/` directory contains one template per document type. The `scripts/new-doc.sh` helper takes a type and a slug, generates the next-numbered file with appropriate frontmatter, and opens it for editing.

The CI workflow's documentation checks reference these directories explicitly: it knows where FEATURE.md files should be, where ADRs should be numbered, and what required sections each must have.

### 30.11 Onboarding new engineers

Day one of a new engineer follows a defined sequence designed to be completable in a single working day.

The first hour is setup: clone the repo, run `make install`, copy `.env.example` to `.env.local`, fill in development keys provided by the team. The second hour is running locally: `make dev` brings up the dependencies, `pnpm dev` runs all services in watch mode in another terminal. The third hour is reading documentation in a specific order — the top-level README, the architecture document (this one), the top five ADRs, one current FEATURE.md, and skim all runbooks. The fourth hour is activating AI tooling: `cd tools/agency-agents && ./scripts/install.sh` to install personas into the engineer's AI tool of choice. The fifth hour is the first PR — the engineer picks a "good first issue"-labeled ticket, branches, commits, pushes, opens a PR.

By end of day one, a new engineer has a fully working local environment, has read the architectural foundations, and has their first PR open. The PR may not be merged on day one — that's fine. The point is to confirm the pipeline works for them end to end.

### 30.12 Common pitfalls

Five issues commonly bite new monorepo setups, in approximate order of likelihood.

**Mismatched workspace dependencies between packages.** When `apps/customer-web` depends on `packages/shared-utils` but they reference different versions, builds break in subtle ways. Fixed by lint rules that enforce `workspace:*` references and a CI check that lockfile is consistent.

**Turbo cache poisoned by uncommitted files.** When local files affect a build output and the result gets cached, subsequent runs may produce wrong results. Fixed by being explicit about Turbo's `inputs` declarations and using `turbo run build --force` to bypass cache when investigating.

**Secrets accidentally committed despite the hooks.** Pre-commit can be bypassed with `--no-verify`, and engineers do this in a hurry. CI re-runs gitleaks as a backup. When a secret is found, immediate rotation is mandatory — assume the secret is public the moment it touches the repo.

**Forgetting to update `pnpm-workspace.yaml` when adding a new package.** The new package isn't recognized; imports fail mysteriously. The PR template includes a checkbox reminding the author.

**Doc rot — features change but FEATURE.md doesn't.** The PR template requires doc updates; CI checks `last_reviewed` dates. Quarterly review surfaces stale docs. The discipline only works if it's enforced consistently.

### 30.13 Phasing the setup over time

The full setup described here doesn't need to exist on day one. Phase it appropriately.

In Phase 0 (architecture and design), set up the bare repo, the directory structure, the documentation templates, and the basic CI for linting and link-checking. No Docker, no Kubernetes yet.

In Phase 1 (foundational slice), add the local development Docker Compose, the basic GitHub Actions workflows for PR validation, the package structure for the Storefront API and Bridge, and the observability package skeleton.

In Phase 2 (migrator), add the staging deployment pipeline, ECR or registry setup, and the first real Kubernetes deployment. Probably still on a single small cluster.

In Phase 3 (fulfillment), add the production deployment pipeline with canary, the secrets management proper, and the full observability stack with dashboards and alerts.

In Phase 4 (pilot), add the security scanning, dependency vulnerability monitoring, and the formal incident-response tooling. Add the first proper backup-and-restore drills.

In Phase 5 (scale prep), revisit the entire infrastructure with an eye on multi-region, blue-green deployments, and the move from VMs/ECS to managed Kubernetes if not already there.

Don't try to do all of this in week one. Stage it, and let the build plan from Part 23 of the main architecture drive the priorities.

### 30.14 When to deviate

This architecture is a "first 90 days" recipe, not a forever-blueprint. Deviate when there's a real reason.

Deviate when the team has a strong preference for a different package manager — fine, but commit to one and never mix.

Deviate when scale demands it — past 50 tenants, single Frappe bench gets painful and you need multi-bench or Kubernetes deployment per Part 4.2 of the main architecture.

Deviate when hiring fast is killing process velocity — relax some doc requirements for a sprint, but do it deliberately and revert when stable.

Deviate when a specific tool genuinely solves a problem better than what's listed — but record the decision in an ADR so future engineers know why.

Don't deviate just because something newer came out. Stability beats novelty in production infrastructure. The cost of switching is almost always higher than the benefit, unless the new tool addresses a specific and documented pain.

---


## Appendix A — Glossary

| Term | Definition |
|---|---|
| **Anchored store** | The tenant attached to a customer's session for browsing-time prices |
| **Bench** | A Frappe deployment unit hosting one or more sites |
| **Bridge** | The platform's middleware layer between Storefront and ERPNext |
| **`connector_app`** | Custom Frappe app installed on every tenant's ERPNext |
| **DocType** | A model definition in Frappe (table + UI + business logic) |
| **Family** (product) | Soft grouping of variants (e.g., 1kg/5kg of same product) |
| **Listing** (store) | Per-store data (price, stock) for a master product |
| **LocalItem** | A store-specific item with no master product |
| **Master Product** | The universal canonical record of a SKU |
| **MTTR** | Mean time to recovery |
| **OTP** | One-time password (6-digit, SMS/WhatsApp delivered) |
| **Picker** | Staff who picks items for orders |
| **Polygon** (service) | Geographic area a store delivers to |
| **POS** | Point of Sale (the billing counter system) |
| **RPC** | Remote procedure call (Frappe whitelisted methods) |
| **Saga** | A multi-step distributed transaction with compensation |
| **Site** | A single tenant's ERPNext database (Frappe terminology) |
| **SKU** | Stock keeping unit (a uniquely-priced variant) |
| **Storefront** | The platform's customer-facing API |
| **Tenant** | A supermarket on the platform (one tenant = one store, except for chains) |

## Appendix B — Decision Log

This is a living log. Each significant architectural or product decision recorded with date and rationale. Format: ADR (Architecture Decision Record).

### ADR-001: Multi-tenant ERPNext over single shared instance
**Date:** 2026-04 (Phase 0)
**Decision:** Each supermarket gets its own ERPNext site (separate database) on a shared bench.
**Rationale:** Data isolation, independent backups, independent upgrades, no cross-tenant query complexity. Cost is acceptable at our scale.
**Status:** Active.

### ADR-002: Bridge as the only ERPNext access path
**Date:** 2026-04
**Decision:** Storefront never calls ERPNext directly. Bridge is the sole intermediary.
**Rationale:** Caching, retries, multi-tenancy, future replacement of ERPNext if needed. Documented in Part 7.
**Status:** Active.

### ADR-003: Universal catalog over per-store catalog
**Date:** 2026-04
**Decision:** A platform-owned master product database; per-store listings reference master.
**Rationale:** Customer UX (consistent images/names); network effect (each store improves catalog for all).
**Status:** Active. See Part 8.

### ADR-004: Customer doesn't see store name
**Date:** 2026-04
**Decision:** The customer app does not show "Krishna Supermarket vs Devi Stores." Routing is invisible.
**Rationale:** UX simplicity; differentiates from Instacart-style aggregators.
**Status:** Active.

### ADR-005: SaaS pricing, no commission
**Date:** 2026-04
**Decision:** Platform charges flat monthly fee. No per-order commission ever.
**Rationale:** Strategic moat against Swiggy/Blinkit. Aligns incentives with stores.
**Status:** Active.

### ADR-006: Flutter for all mobile apps
**Date:** 2026-04
**Decision:** Customer, Picker, Rider apps all in Flutter.
**Rationale:** Single codebase, faster team, consistent design system.
**Status:** Active. Reconsider only if a specific app needs native-only capabilities.

### ADR-007: Gemini as the LLM
**Date:** 2026-04
**Decision:** Gemini Flash for high-volume tasks (matching, HSN); Gemini Pro for chat/vision.
**Rationale:** User direction; cost-effective for our workloads.
**Status:** Active.

### ADR-008: Temporal for sagas
**Date:** 2026-04
**Decision:** Use Temporal Cloud for multi-step workflows that span Storefront and ERPNext.
**Rationale:** Sagas with compensation are too error-prone to roll our own.
**Status:** **Superseded by ADR-031** (v4.0). v1 uses a Postgres-backed state machine; Temporal reopens for v2 if saga complexity justifies it.

### ADR-009: PostGIS for geo
**Date:** 2026-04
**Decision:** Postgres extension PostGIS for service polygons and geo queries.
**Rationale:** Mature, well-tested, free; alternatives (MongoDB Atlas Geo, Elasticsearch geo_shape) add operational complexity.
**Status:** Active.

### ADR-010: Razorpay Route for split settlement
**Date:** 2026-04
**Decision:** Each tenant is a Razorpay Linked Account; payments split at gateway.
**Rationale:** Cleanest path for multi-merchant settlement; avoids holding customer money.
**Status:** Active.

### ADR-011: Single repo (monorepo) over polyrepo
**Date:** 2026-04
**Decision:** All code in one Git repository.
**Rationale:** Easier cross-cutting changes; shared types; simpler CI for small team.
**Status:** Active. Revisit if team >20 engineers.

### ADR-012: AWS Mumbai as primary region
**Date:** 2026-04
**Decision:** All production infrastructure in AWS Mumbai (`ap-south-1`).
**Rationale:** Data residency, latency, India market.
**Status:** Active.

### ADR-013: One-supermarket-per-cart
**Date:** 2026-04
**Decision:** A customer's cart can only contain items from one resolved store.
**Rationale:** Multi-store fulfillment is operationally a nightmare. Routing engine handles which single store.
**Status:** Active. Revisit only if Phase 6 data shows strong demand for multi-store.

### ADR-014: Adopt agency-agents for development workflow
**Date:** 2026-04-29
**Decision:** Use `msitarzewski/agency-agents` as a Git submodule for AI-coding-assistant productivity. Custom Quickmart agents committed at `.agents/quickmart/`.
**Rationale:** Specialist personas accelerate development for a small team and provide a template for project-specific agents. agency-agents has no runtime impact.
**Status:** Active. See Part 28.

### ADR-015: Gemini Pro Vision for Magic List OCR
**Date:** 2026-04-29
**Decision:** Use Gemini Pro Vision as the OCR engine for Magic List, with no fallback in v1. Cloud Vision API as a fallback to be reconsidered in v1.5 if accuracy data shows it's needed.
**Rationale:** Multilingual handwriting capability, single-vendor consistency with the existing AI choice from ADR-007.
**Status:** Active. See Part 27.

### ADR-016: Magic List as worker pool, not separate service
**Date:** 2026-04-29
**Decision:** Implement Magic List as BullMQ workers under the existing Storefront API service rather than a separate microservice.
**Rationale:** Avoid premature service decomposition; workers scale independently; failures isolated.
**Status:** Active.

### ADR-017: Documentation Protocol Option B (Full)
**Date:** 2026-04-29
**Decision:** Adopt the full documentation protocol with eight document types: PRD, ADR, FEATURE.md, RUNBOOK.md, CHANGELOG, POSTMORTEM, DEBUGPLAYBOOK, README.
**Rationale:** The 90-second debug test is the founder priority; heavier upfront protocol pays off massively when debugging.
**Status:** Active. See Part 29.

### ADR-018: Repo and CI/CD setup pattern
**Date:** 2026-04-29
**Decision:** pnpm + Turborepo monorepo plus uv for Python plus GitHub Actions for CI/CD.
**Rationale:** Industry-standard for the chosen tech stack, mature tooling, affected-only execution scales.
**Status:** Active. See Part 30.

### ADR-019: Fork POSNext rather than use ERPNext's built-in POS
**Date:** 2026-04-29
**Decision:** The in-store billing application is a fork of POSNext heavily customized for Indian supermarkets, not ERPNext's stock POS. The fork adds keyboard-first action layer, price-embedded barcode parsing, networked weighing scale integration, khata billing, suspended bill management, hardened offline-first operation, multilingual quick search, and Kerala-specific bill print templates.
**Rationale:** ERPNext's built-in POS has unacceptable input-speed friction (mouse-driven where cashiers need keyboard-only), integration friction (no native price-embedded barcode parsing, weak hardware support), and workflow friction (no native khata, suspended bills, multilingual search). The combined cost makes it unusable for the target market. Stores will not switch from InfoSHOPPE to a slower POS regardless of how good the rest of the platform is.
**Status:** Active. See Part 5. Phase 1 critical path.

### ADR-020 (revised v3.0): Earn report retirement rather than chase parity
**Date:** 2026-04-29 (original) / 2026-04-30 (revised)
**Decision:** The operator dashboard does NOT commit to all ~50 legacy reports as a build target. Instead, Phase 1 ships ten specific high-value reports natively (Part 15.3a) and serves the remaining surface as Legacy Mimic exports (Part 4.9.4). Reports graduate to native build only when usage telemetry shows they're worth it.
**Rationale:** v2.0 of this ADR committed to feature parity with InfoSHOPPE/Marg/Tally — the exact anti-pattern Fowler/Cartwright/Horn/Lewis warn against in https://martinfowler.com/articles/patterns-legacy-displacement/feature-parity.html. The new framing aligns with Fowler's "earn retirement" pattern: build what's used, mimic what's needed, deprecate when unused.
**Status:** Active. Supersedes the v2.0 framing of this ADR. See Part 15.

### ADR-021: Migration is displacement, not cutover
**Date:** 2026-04-30
**Decision:** Onboarding runs as a Fowler-style legacy displacement: parallel run for 14 days (configurable 7–30), reconciliation gate as Act 6, Legacy Mimic for legacy-shaped exports, 30-day rollback window. The "single-day cutover" implied by v2.0 is rejected.
**Rationale:** The whole platform is a legacy displacement project. Cutover-style migrations are the most common cause of failed legacy modernizations. Adding the transitional architecture is the highest-leverage risk reduction available.
**Status:** Active. See Part 4.9.

### ADR-022: Reconciliation gate is non-skippable
**Date:** 2026-04-30
**Decision:** Onboarding does not declare completion until trial-balance, top-30 stock, and 10-sample GST output match the legacy system within tolerance. Failure routes to remediation; rough-start mode is opt-in with explicit warnings.
**Rationale:** Without reconciliation, wrong opening books surface as compliance failures on the next GST return. That's a 30-day delayed bomb. The gate forces issues to surface within Day 7 instead.
**Status:** Active. See Part 14.2.2 Act 6 and Part 4.9.3.

### ADR-023: Multi-branch tenant model via organization layer
**Date:** 2026-04-30
**Decision:** A new `organization` table sits above `tenant`. Solo stores have a 1:1 organization:tenant. Chains have 1:N. Billing rolls up to organization; data isolation remains per tenant. v1 supports only 1:1 in the wizard; multi-branch is Phase 5.
**Rationale:** v2.0 referenced "multi-branch" in pricing tiers but had no data model for it. Without an explicit model, every chain feature would have ad-hoc cross-tenant queries.
**Status:** Active. See Part 3.8.

### ADR-024: Verify Temporal Cloud Mumbai region before commit (else self-host)
**Date:** 2026-04-30
**Decision:** Temporal Cloud is the preferred saga engine (ADR-008), but only if Mumbai region is available at v1 launch time. If not, Temporal is self-hosted in `ap-south-1`. This is verified during Phase 0; if the answer changes during Phase 1, sagas migrate before pilot launch.
**Rationale:** ADR-012 commits to data residency in Mumbai. Workflow state outside India breaks that. The choice between managed and self-hosted depends on whether the managed service supports the residency constraint.
**Status:** **Moot for v1** because ADR-031 defers Temporal to v2. Re-activates when ADR-031 reopens. R-26 in the risk register similarly deactivates for v1.

### ADR-025: Meilisearch for customer-facing search
**Date:** 2026-04-30
**Decision:** Meilisearch is the customer-facing search engine for the master catalog (typo-tolerant, multilingual, and lightweight). Postgres GIN remains for admin-side exact catalog search. Magic List uses Meilisearch via the same index.
**Rationale:** v2.0 left this informal. Postgres GIN is acceptable for exact-match Indian-language search but not for typo-tolerant search at customer scale. Elasticsearch is heavier than the team can operate. Meilisearch is the lightest option that meets the requirements.
**Status:** Active. See Parts 8.12 and 27.6.

### ADR-026: Gemini cross-border data flow position
**Date:** 2026-04-30
**Decision:** PII (customer names, phone numbers, addresses) is scrubbed before any Gemini call (Part 19.8). Where Vertex AI Mumbai region supports the model class needed, it is used; otherwise the cross-border flow is documented in the DPA and disclosed in the privacy policy.
**Rationale:** DPDP Act compliance + ADR-012 residency commitment. Total localization is currently impossible for some Gemini capabilities; the position is "scrub PII first, disclose what remains."
**Status:** Active. See Part 19.8 and Part 21.3.

### ADR-027: POSNext fork — accept divergence as cost
**Date:** 2026-04-30
**Decision:** The POSNext fork accepts permanent divergence from upstream as a cost of being correct for the target market. Quarterly upstream reviews focus only on (a) security patches and (b) ERPNext-API-affecting changes. Feature parity with upstream is NOT a goal. The fork is, in practice, an internal product.
**Rationale:** v2.0's R-21 mitigation ("minimize modifications, isolate customizations, quarterly upstream-merge review") was inconsistent with the fork's purpose, which is to add 8 major feature areas the upstream lacks. Pretending the fork can stay close to upstream creates pressure to under-customize and produces a worse POS.
**Status:** Active. See Part 5 and R-21.

### ADR-028: Documentation Protocol — lighter version for small team
**Date:** 2026-04-30
**Decision:** Reduce ADR-017's eight-document-per-feature protocol to a four-document core for v1: PRD (one per feature), README (in every directory), CHANGELOG (per service), and POSTMORTEM (per incident). FEATURE.md, RUNBOOK.md, DEBUGPLAYBOOK become recommended-not-required and are produced when the feature's complexity warrants them. ADR remains a separate document type maintained at the platform level.
**Rationale:** A 4-engineer team cannot maintain 8 documents per feature without document rot, which is worse than fewer documents. The 90-second debug test (the founder priority) is met by a good README + a current CHANGELOG + a postmortem trail; the others are accelerators, not foundations.
**Status:** Active. Supersedes ADR-017 for v1; ADR-017's full protocol is the v2 target if team grows past 10 engineers.

### ADR-029: agency-agents — vendor it in
**Date:** 2026-04-30
**Decision:** agency-agents (ADR-014) is vendored into the repo as a copied subdirectory at `.agents/external/agency-agents/`, not used as a Git submodule. Updates pulled manually on quarterly review.
**Rationale:** A submodule pointing at a third-party GitHub repo is a supply-chain coupling. If that repo is deleted, renamed, or compromised, the dev workflow breaks. Vendoring trades freshness for reliability — appropriate for a developer tool that does not need to be on the latest commit.
**Status:** Active. Supersedes the submodule clause in ADR-014.

### ADR-030: Single backend language — TypeScript everywhere except connector_app
**Date:** 2026-04-30
**Decision:** All platform backend code is TypeScript on Node.js 20+. The Bridge moves from Python/FastAPI (v3.0) to TypeScript/Fastify. `connector_app` remains Python because Frappe requires it; that is the sole Python in the platform.
**Rationale:** v3.0's Python-Bridge / Node-Storefront split doubled the operational surface (two dependency policies, two CI lanes, two observability shims, type-sharing friction at the boundary) for marginal benefit. The Frappe-ecosystem affinity argument for Python in the Bridge is weak: the Bridge talks to Frappe over HTTP, not in-process. A single language reduces context-switching cost for the small team. Zod replaces Pydantic for runtime validation; TypeScript types replace Python type hints; both ecosystems have mature async stories.
**Status:** Active.

### ADR-031: Defer Temporal — Postgres state machine for v1 sagas
**Date:** 2026-04-30
**Decision:** v1 saga orchestration uses a Postgres-backed state machine with a transactional outbox (Part 7.7). Temporal is deferred to v2.
**Rationale:** Temporal's strengths (long-running workflows with replayable history, sophisticated retry/timer policies, signals) don't earn their cost (Temporal Cloud subscription, Mumbai-region uncertainty per ADR-024, learning curve, workflow versioning discipline) for the v1 saga catalog. v1 sagas are short (≤30 seconds typical), few (~5), and human-in-the-loop is rare. A Postgres state machine handles all v1 cases; the team migrates to Temporal when saga complexity justifies it (likely Year 2 with refunds across multiple legs, multi-store fulfillment, or scheduled subscription orders).
**Status:** Active. Reopens at >10 saga types or any saga running >5 minutes typical.

### ADR-032: Riverpod for Flutter state management
**Date:** 2026-04-30
**Decision:** All three Flutter apps (Customer, Picker, Rider) use Riverpod 2.5+. The "Riverpod or BLoC" hedge from v3.0 is closed.
**Rationale:** Decision deferral on state management produces real cost — code review divergence between team members defaulting to different patterns, mid-build refactors when one app's pattern is "promoted" to the others. Riverpod's testability, lower boilerplate, and AsyncValue model match this codebase's heavy server-state use. BLoC is also fine; the cost is choosing one and committing, not which one is chosen.
**Status:** Active.

### ADR-033: Style Dictionary for design tokens shared across Flutter and React
**Date:** 2026-04-30
**Decision:** Design tokens live in `packages/design-tokens/` as Style Dictionary source. Build outputs CSS for the web stack, Dart constants for Flutter, and TypeScript constants for one-off JS uses (Part 22.7).
**Rationale:** Eight UI surfaces across two ecosystems will drift if there is no single source of truth for color/typography/spacing. Style Dictionary is the mature OSS tool for this; alternatives (Theo, Specify) are either deprecated or paid SaaS. The cost of the Style Dictionary build pipeline is paid once; the cost of drift compounds forever.
**Status:** Active.

### ADR-034: Single hardware driver service — `store-edge-service`
**Date:** 2026-04-30
**Decision:** All in-store hardware integrations (scales, scanners, printers, customer displays) live in `store-edge-service`, a small Node.js service deployed on a Raspberry Pi 4 or Linux box on the in-store LAN. Both POSNext and the Picker App consume it via HTTP/WS.
**Rationale:** v3.0 specified hardware drivers in two places (POS, Picker app), guaranteeing eventual divergence — the same scale model would work in one app and fail in the other. A single service is the source of truth; adding a new scale brand updates one codebase, not two. mTLS between consumers and the edge service prevents same-LAN attackers from spoofing scale readings.
**Status:** Active. Phase 1 ships with the smallest viable surface (one scale brand, one printer); Phase 2+ extends.

### ADR-035: Reservation-before-payment saga ordering
**Date:** 2026-04-30
**Decision:** The order-creation saga reserves stock first, charges payment second, commits the ERP order third. v3.0's charge-then-create ordering is reversed.
**Rationale:** Charge-then-create produces post-payment refunds whenever stock is lost between cart-add and place-order — a textbook race. Reservation-before-payment requires `connector_app` to support stock reservations (a custom DocType with TTL-based reaper), which is real complexity, but it eliminates the customer-experience failure of "we charged you, then we couldn't fulfill, here's a refund in 7 days." The reservation TTL (120s default) gives the saga ample margin to complete; the reaper handles abandoned reservations gracefully.
**Status:** Active. Implementation in Part 7.7.

### ADR-036: HOTP for delivery OTP, not TOTP, not server-only
**Date:** 2026-04-30
**Decision:** Delivery OTP uses HOTP (RFC 4226) with a per-order seed pushed to both customer and rider apps at order placement. Counter increments on order edits.
**Rationale:** v3.0's "OTP generated client-side from server-side seed; works without network" was the right idea but unspecified. TOTP fails on rider phones with clock drift (common in tier-2/3 India). HOTP with explicit counter increments handles edits-after-assignment cleanly. Per-order seed (not per-user) means an OTP leak on one delivery doesn't compromise other deliveries.
**Status:** Active.

### ADR-037: Server-side JWT blocklist for force-logout
**Date:** 2026-04-30
**Decision:** Force-logout-all-devices is enforced via Redis `auth:revoked:<user_id>` (TTL = 15 min) checked on every authenticated request, plus refresh-token revocation, plus WS `force_logout` channel.
**Rationale:** v3.0's "force-logout invalidates all sessions" is impossible against pure stateless JWT. The blocklist adds one Redis GET per request (sub-ms; acceptable). The 15-min TTL bridges the access-token lifetime; after that the token has expired anyway. This is the standard pattern for stateless auth + revocation.
**Status:** Active.

### ADR-038: WebSocket token refresh via auth.refresh frame
**Date:** 2026-04-30
**Decision:** Long-lived WebSocket connections handle access-token expiry via an in-band `auth.refresh` frame protocol (Part 11.6). Server tracks expiry; client refreshes ~1 minute before; server enforces close-on-expired.
**Rationale:** 15-minute access tokens cannot break operator dashboards open all day. Either the connection re-authenticates in-band, or the dashboard reconnects every 15 minutes (causing UI churn and missed events at the boundary). In-band refresh is the cleaner pattern.
**Status:** Active.

### ADR-039: Unified upload service `/v1/uploads/*`
**Date:** 2026-04-30
**Decision:** Every file upload across the platform — product images, GST certificates, magic-list photos, delivery proofs, filled worksheets — uses the unified `/v1/uploads/*` endpoints (Part 11.9) with per-kind allowlists, EXIF stripping, virus scan, and retention rules.
**Rationale:** v3.0 implied per-feature upload flows. Each feature reinvents content-type validation, size limits, virus scanning, EXIF privacy stripping. A unified service ensures every upload gets the same security treatment and one team can be the upload-pipeline owner.
**Status:** Active.

### ADR-040: Modular monolith with explicit graduation rules
**Date:** 2026-04-30
**Decision:** v1 deploys two backend services (Storefront API, Bridge). v3.0's Notification Service, Tenant Provisioning Service, and AI Gateway are collapsed into modules within the Storefront API monolith with explicit graduation rules (Part 11.1).
**Rationale:** Five backend services for a 4-engineer team produces synthetic operational complexity (five sets of logs, deploys, circuit breakers, dashboards) for marginal architectural benefit. Modular monolith is a well-trodden pattern: clean module boundaries with TypeScript module interfaces enforced; cross-module calls via in-process function calls, not HTTP; each module ships its own tests. Splitting a module out into its own service later is a half-day of work because the module API is already explicit. The graduation rules (notification volume >50K/day, AI cost >$1000/month, etc.) trigger the split when scale actually demands it.
**Status:** Active.

---

*End of architecture document v4.0.*

*This document is the canonical reference. When in doubt, this document wins. When this document is wrong, file a PR to update it before changing code.*

*v4.0 changelog summary at the top. The senior-engineer-review pass is the through-line of this revision: v3.0 was good at "why"; v4.0 fixes "how."*
