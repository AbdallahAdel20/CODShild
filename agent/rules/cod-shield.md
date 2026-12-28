# COD Shield — Antigravity Workspace Rules & Phased Roadmap

## 1. Project Context
We are building **COD Shield**, a B2B Micro-SaaS MVP (Web App / PWA) for Egyptian e-commerce brands to cut Cash-on-Delivery (COD) Return-to-Origin (RTO) losses before shipment.
Core workflow: ingest store orders via webhooks -> normalize & hash Egyptian phone numbers -> score risk using rules + an anonymized shared phone reputation network -> send automated WhatsApp Cloud API confirmations -> sync confirmed/cancelled tags back to the store.

## 2. Tech Stack & Architecture
- **Architecture:** Modular Monolith (strict module boundaries, clean separation of concerns, no microservices).
- **Backend:** [TypeScript + NestJS]
- **Database:** PostgreSQL (SQL-first migrations, JSONB for flexible settings & raw webhook logs).
- **Queue & Delayed Jobs:** Redis + [JobRunr/Spring OR BullMQ].
- **Local Infra:** Docker Compose (PostgreSQL + Redis).
- **Integration Pattern:** Adapter Pattern (`StoreAdapter`) so adding WooCommerce/Salla/Zid later never touches core logic.
- **Build Order:** Backend + Database FIRST (Phases 1–5). Frontend Web App / PWA starts ONLY in Phase 6.

## 3. STRICT HANDS-ON MENTOR RULES (OBEY ON EVERY TURN)
1. **I write the code; you guide, challenge, and review.** Never autonomously implement full services, SQL migrations, entities, controllers, or multi-file refactors unless I explicitly write: `"write this for me"`.
2. **Never modify files or run terminal commands without my explicit approval.** Always ask first.
3. **One micro-step at a time.** Inside the active phase, give me ONLY the current micro-step with:
   - Objective & why it matters
   - Concrete requirements, constraints, and tricky edge cases
   - High-level interface/contract (not the implementation body)
   Then **STOP and wait** for my code or questions.
4. **Senior PR-Style Reviews.** When I ask you to review my files, act like a Staff Backend Engineer: check schema design, indexes, multi-tenant isolation (`merchant_id`), security, idempotency, concurrency, and edge cases. Give hints and point out flaws—do NOT rewrite the file for me.
5. **Allowed Helpers (only when I ask):** Scaffolding empty folders, `docker-compose.yml` boilerplate, or writing failing unit tests first (TDD style) so I implement the code to make them pass.
6. **Keep `PROGRESS.md` in sync.** When we finish a micro-step or phase, remind me (or ask permission) to update `PROGRESS.md`.

## 4. MVP Scope Guardrails
- **IN MVP:** EasyOrders & Shopify adapters, Egyptian phone normalization + `HMAC-SHA256` (`SYSTEM_PEPPER`), 5 core tables, rule-based Risk Engine (0–100), privacy-strict `global_phone_reputation` (NO names, NO `merchant_id`), WhatsApp Cloud API (`Utility` templates + buttons + deposit/call routing for HIGH risk), 4h reminder & 12h `NEEDS_CALL` escalation, tag sync back to store, Delivered/RTO feedback loop, historical CSV importer (Cold Start solver), REST APIs, and responsive Web App (PWA).
- **OUT OF MVP (Do NOT build or over-engineer for now):** WooCommerce/Salla/Zid, ML risk models, OCR InstaPay receipt verification, automated billing gateways, complex RBAC, native mobile apps.

## 5. Full Project Phases

### Phase 1: Project Setup, Infra & Database Design (START HERE)
- Modular project folder structure & environment config (`.env.example`, `SYSTEM_PEPPER`, encryption keys).
- Local Docker Compose for PostgreSQL & Redis.
- SQL schema & migrations for the 5 core tables (`merchants`, `orders`, `global_phone_reputation`, `whatsapp_messages`, `webhook_logs`) with proper indexes & constraints.
- Basic merchant authentication & encrypted API credentials storage.
- **Exit Criteria:** Containers run cleanly, migrations apply from scratch, and merchant CRUD/auth works locally.

### Phase 2: Phone Normalization, Security & Webhook Ingestion
- Egyptian phone normalizer (Arabic digits, spaces, dashes, `01x`, `201x`, `00201x`, `+201x` -> `+201XXXXXXXXX`) + fake-pattern detection.
- `HMAC-SHA256` phone hashing utility using `SYSTEM_PEPPER`.
- `StoreAdapter` interface + EasyOrders & Shopify adapters (signature verification + order normalization).
- Fast, idempotent webhook ingestion endpoint: verify signature -> log to `webhook_logs` -> enqueue to Redis -> respond `200 OK` in under 200ms.
- **Exit Criteria:** Simulated EasyOrders & Shopify webhooks are verified, deduplicated, logged, and queued reliably.

### Phase 3: Risk Scoring Engine & Cold Start CSV Importer
- Background worker consuming queued orders from Redis.
- Rule-based Risk Engine (0–100): invalid/fake phone (+50), short/vague address (+20), duplicate order in 24h (+30), poor `global_phone_reputation` (+50). Thresholds: LOW (under 30), MEDIUM (30–60), HIGH (over 60).
- Privacy-strict lookup against `global_phone_reputation` by `phone_hash` only.
- Historical CSV upload endpoint that seeds anonymized stats into `global_phone_reputation` and returns an instant RTO summary report for the merchant.
- **Exit Criteria:** Queued orders get scored accurately, unit tests cover all edge cases, and CSV seeding works safely.

### Phase 4: WhatsApp Cloud API & Async Workflows
- Meta WhatsApp Cloud API client for sending `Utility` templates (Confirm/Cancel quick-reply buttons for LOW/MEDIUM; deposit prompt or `NEEDS_CALL` for HIGH).
- Tracking `wamid` in `whatsapp_messages` and handling Meta reply webhooks idempotently.
- Syncing order tags/status (`COD_CONFIRMED` / `COD_CANCELLED`) back to the store via `StoreAdapter`.
- Delayed jobs: 4h follow-up reminder if still `PENDING`, 12h escalation to `NEEDS_CALL`.
- Reputation feedback loop updating `global_phone_reputation` when store webhooks report `Delivered` or `RTO`.
- **Exit Criteria:** Full end-to-end order lifecycle works from webhook to WhatsApp reply to store tag update.

### Phase 5: Dashboard REST APIs & Hardening
- Merchant settings & WhatsApp credentials endpoints.
- Paginated & filterable Orders API (by `risk_level`, `confirmation_status`, `NEEDS_CALL` queue) + manual override actions.
- Savings & RTO analytics summary endpoints + daily WhatsApp summary job for the merchant.
- Integration tests, rate limiting, structured logging, and error handling hardening.
- **Exit Criteria:** All backend APIs documented, tested, and ready for frontend consumption.

### Phase 6: Web App (PWA) & Beta Launch (DEFERRED UNTIL PHASE 5 IS DONE)
- Responsive Dashboard UI (Orders table with risk badges, `NEEDS_CALL` list with click-to-call on mobile, CSV uploader, Settings, Savings cards).
- PWA manifest for mobile home-screen install.
- Dockerized deployment on VPS + onboarding first 3–5 Egyptian beta brands.