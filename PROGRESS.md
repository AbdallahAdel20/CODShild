# COD Shield — Progress & Session Handoff

## Active Status
- **Current Phase:** Phase 1 — Project Setup, Infra & Database Design
- **Current Micro-Step:** **Micro-Step 1.1** — PostgreSQL DDL Schema Design for the 5 Core Tables (`IN PROGRESS` — waiting for user's first SQL draft / questions)
- **Communication Preference:** Explain in **Arabic** (keep technical terms, table/column names, and code identifiers in English).
- **Rules & Spec References:**
  - `PROJECT_SPEC.md`
  - `agent/rules/cod-shield.md` (Strict Hands-On Mentor Rules apply on every turn: user writes code/SQL, agent reviews PR-style, never edit files or run commands without explicit approval).

---

## Locked Tech Stack & Architecture
- **Architecture:** Modular Monolith (strict module boundaries, no microservices)
- **Backend:** TypeScript + NestJS
- **Database:** PostgreSQL (SQL-first migrations, JSONB for `settings_json`, `risk_reasons_json`, `headers_json`/`payload_json`)
- **Queue & Delayed Jobs:** Redis + BullMQ
- **Local Infra:** Docker Compose (PostgreSQL + Redis)
- **Build Order:** Backend + Database first (Phases 1–5); Web App / PWA starts in Phase 6.

### Proposed Modular Monolith Folder Structure
```text
CODShild/
├── docker-compose.yml
├── PROGRESS.md
├── backend/
│   ├── .env.example
│   ├── migrations/
│   └── src/
│       ├── main.ts
│       ├── app.module.ts
│       ├── common/          # Phone normalizer, HMAC-SHA256 hasher, AES-GCM crypto, guards, logger
│       ├── database/        # PostgreSQL pool, transaction helper, SQL migration runner
│       └── modules/
│           ├── auth/        # Merchant register/login & JWT (Feature 1)
│           ├── merchants/   # Tenant workspace, encrypted creds, settings_json (Features 1, 10)
│           ├── stores/      # StoreAdapter + EasyOrders & Shopify adapters (Features 2, 6, 8)
│           ├── webhooks/    # <200ms store & Meta webhook endpoints, webhook_logs, enqueue (Features 2, 6, 8)
│           ├── orders/      # Order persistence, state machine, manual overrides, NEEDS_CALL queue (Features 2, 5, 6, 7, 10)
│           ├── risk/        # 0-100 Risk Engine, 24h duplicate check, global_phone_reputation (Features 4, 8)
│           ├── whatsapp/    # Meta Cloud API client, Utility templates, wamid tracking, callbacks (Features 5, 6)
│           ├── jobs/        # BullMQ workers & schedulers: scoring, 4h reminder, 12h escalation, nightly summary (Features 2, 4, 5, 7, 10)
│           ├── importer/    # Historical CSV upload, anonymized seeding, RTO Insights report (Feature 9)
│           └── analytics/   # Confirmation/cancellation metrics & estimated EGP saved (Feature 10)
```

---

## Current Micro-Step 1.1: PostgreSQL DDL (5 Core Tables)
**Goal:** User writes the first PostgreSQL DDL draft for `merchants`, `orders`, `global_phone_reputation`, `whatsapp_messages`, and `webhook_logs`, then submits it for Staff-level PR review.

### Key Requirements & Edge Cases Already Briefed
- **Cross-Table:** `TIMESTAMPTZ` (UTC) everywhere; `NUMERIC(12,2)` or `BIGINT` piasters for money (never `FLOAT`); `UUID` PKs (`gen_random_uuid()`) for externally exposed entities; consistent `phone_hash` type (e.g., `CHAR(64)`); deliberate `ON DELETE` rules (`RESTRICT` over accidental `CASCADE`); `TEXT` + `CHECK` vs PG `ENUM`.
- **`merchants`:** Case-insensitive unique `email`; nullable store & WhatsApp credentials at registration (`TEXT` for AES-GCM ciphertext); partial unique index on `whatsapp_phone_number_id` (Meta webhooks resolve tenant via `phone_number_id`); `settings_json JSONB NOT NULL DEFAULT '{}'::jsonb`.
- **`orders`:** Unique idempotency key on `(merchant_id, external_order_id)` (or with `store_platform`); `risk_score` 0–100; `confirmation_status` (`PENDING`, `CONFIRMED`, `CANCELLED`, `AWAITING_DEPOSIT`, `NEEDS_CALL`) separated from `logistics_status` (`UNKNOWN`, `DELIVERED`, `RTO`); invariant preventing `reputation_recorded = true` while `logistics_status = 'UNKNOWN'`; nullable `phone_hash`/`customer_phone_normalized` for invalid phones (no FK to `global_phone_reputation`); indexes for dashboard filters, `NEEDS_CALL` queue, and 24h duplicate check `(merchant_id, phone_hash, created_at DESC)`.
- **`global_phone_reputation`:** Strict privacy — **NO** `merchant_id`, **NO** PII, **NO** FKs to `merchants`/`orders`; PK on `phone_hash`; non-negative counter checks & `delivered_count + rto_count` invariant; open design question on CSV re-upload deduplication.
- **`whatsapp_messages`:** Tenant-scoped (`merchant_id`); `order_id` nullable for nightly `MERCHANT_SUMMARY` with `CHECK` enforcing `order_id IS NOT NULL` for order-scoped types; unique index on `wamid`; duplicate-send guard via partial unique index on `(order_id, message_type)`; handle out-of-order Meta delivery status webhooks (`READ` before `DELIVERED`).
- **`webhook_logs`:** Lean indexes for `<200ms` ingestion (no blind GIN index on `payload_json`); unique `(source, idempotency_key)` where not null; nullable `merchant_id` consideration for unknown/invalid-signature webhooks; redact sensitive headers; partial index for `RECEIVED`/`FAILED` monitoring.

---

## Roadmap Tracker
- [ ] **Phase 1:** Project Setup, Infra & Database Design
  - [ ] Micro-Step 1.1: PostgreSQL DDL schema for the 5 core tables (in progress)
  - [ ] Micro-Step 1.2: Docker Compose (PostgreSQL + Redis), `.env.example`, and NestJS modular skeleton
  - [ ] Micro-Step 1.3: SQL migration runner & DB module setup
  - [ ] Micro-Step 1.4: Merchant auth (JWT) & AES-256-GCM encrypted credentials storage
- [ ] **Phase 2:** Phone Normalization, Security & Webhook Ingestion
- [ ] **Phase 3:** Risk Scoring Engine & Cold Start CSV Importer
- [ ] **Phase 4:** WhatsApp Cloud API & Async Workflows
- [ ] **Phase 5:** Dashboard REST APIs & Hardening
- [ ] **Phase 6:** Web App (PWA) & Beta Launch (Deferred until Phase 5 is done)
