# COD Shield — Product & Functional Specification (MVP)

## 1. What is COD Shield?
**COD Shield** is a B2B Micro-SaaS web platform (Web App / PWA) built for Egyptian e-commerce brands to reduce **Cash-on-Delivery (COD) Return-to-Origin (RTO)** rates *before* packages leave the warehouse.

### The Core Problem
In Egypt, 75%+ of e-commerce orders are COD, and 15–30% fail delivery (fake numbers, customers turning off phones, refusing packages). Each returned order costs the merchant round-trip shipping (80–120 EGP), packaging, wasted ad spend, and frozen inventory—plus salaries for call-center staff manually calling every customer.

### The Solution
COD Shield sits **between the e-commerce store and the shipping company** as an automated pre-shipment defense layer. Every incoming COD order is scored for fraud/RTO risk using local rules plus an anonymized cross-merchant reputation network, verified via automated WhatsApp messages, and synced back to the store so the merchant only prints shipping labels for confirmed, high-trust orders.

---

## 2. Actors & External Integrations
- **Merchant (Brand Owner):** Connects their store and WhatsApp Business API, configures risk/deposit rules, uploads historical orders, views savings analytics, and receives daily WhatsApp summaries.
- **Operations Staff:** Reviews flagged orders (`NEEDS_CALL` / `AWAITING_DEPOSIT`), calls unresponsive customers, and manually confirms or cancels orders.
- **End Customer:** Receives an automated WhatsApp message immediately after placing an order and taps a button to confirm, cancel, or follow deposit instructions.
- **E-commerce Platforms (MVP):** **EasyOrders** and **Shopify** (connected via `StoreAdapter` webhooks & REST APIs).
- **Messaging Channel:** **Meta WhatsApp Cloud API** (official `Utility` message templates + interactive Quick Reply buttons).

---

## 3. Core Functional Modules & Exact Features

### Feature 1: Merchant Onboarding & Configuration
- Merchants register, log in, and get an isolated tenant workspace (`merchant_id`).
- Connect store credentials (EasyOrders / Shopify API keys & webhook secrets) — stored **encrypted at rest**.
- Connect Meta WhatsApp Cloud API credentials (Phone Number ID, Access Token, WABA ID).
- Configure merchant-specific rules (stored in `settings_json`):
  - Average shipping cost per order (used to calculate money saved).
  - Reminder delay (default: 4 hours) and manual-call escalation delay (default: 12 hours).
  - High-Risk action mode: either **Request Shipping Deposit** (with merchant's InstaPay handle / Vodafone Cash number + deposit amount) OR **Direct Manual Call** (`NEEDS_CALL`).
  - Toggle for nightly WhatsApp summary sent to the merchant's own phone.

### Feature 2: Real-Time Order Ingestion (Webhook Pipeline)
- Exposes platform-specific webhook endpoints (e.g., `/webhooks/shopify/:merchantId`, `/webhooks/easyorders/:merchantId`).
- Verifies incoming webhook cryptographic signatures.
- Logs the raw incoming payload in `webhook_logs` for debugging and auditability.
- Ensures **idempotency**: duplicate webhook deliveries for the same `(merchant_id, external_order_id)` must never create duplicate orders or send duplicate WhatsApp messages.
- Enqueues the job to Redis and returns `200 OK` within 200ms so platforms never time out or retry aggressively.
- Only processes **COD orders** (already-paid online orders are ignored or marked skipped).

### Feature 3: Egyptian Phone Normalizer & Privacy-First Hashing
- Cleans and standardizes any Egyptian phone format into `+201XXXXXXXXX`:
  - Converts Arabic-Indic digits (`٠١٢٣٤٥٦٧٨٩`) to Western digits.
  - Strips spaces, dashes, parentheses, and stray prefixes.
  - Handles `01xxxxxxxxx`, `1xxxxxxxxx`, `201xxxxxxxxx`, `00201xxxxxxxxx`, `+201xxxxxxxxx`.
- Detects invalid lengths, non-Egyptian mobile prefixes (valid prefixes: `010`, `011`, `012`, `015`), and obvious fake/repeated patterns (`01000000000`, `01234567890`).
- Hashes the normalized number using **`HMAC-SHA256`** with a server-side secret (`SYSTEM_PEPPER`) to generate `phone_hash`. Plain SHA-256 is forbidden to prevent rainbow-table reversal.

### Feature 4: Risk Scoring Engine (0–100) & Shared RTO Network
When the background worker processes a queued order, it calculates a deterministic `risk_score` (capped at 100) and records the exact breakdown of triggered reasons (`risk_reasons_json`) so the merchant knows *why* an order was flagged:
1. **Invalid or fake phone pattern:** `+50` points.
2. **Short or vague address:** less than 15 characters, missing street/landmark details, or generic single-word city names (e.g., "المعادي"): `+20` points.
3. **Rapid duplicate order:** same `phone_hash` placed another order at the same merchant within the last 24 hours: `+30` points.
4. **Poor Shared Network Reputation (`global_phone_reputation`):** lookup by `phone_hash` across all merchants. If `rto_count >= 2` AND RTO ratio (`rto_count / total_orders`) > 50%: `+50` points.

**Risk Levels:**
- **LOW (Green):** score 0–29
- **MEDIUM (Yellow):** score 30–60
- **HIGH (Red):** score 61–100

**Strict Privacy Rule:** `global_phone_reputation` stores ONLY `phone_hash`, `total_orders`, `delivered_count`, `rto_count`, and `last_seen_at`. No customer name, address, or `merchant_id` is ever stored or exposed. Merchants only see aggregate signals (e.g., "Network delivery rate: 25% across 4 orders").

### Feature 5: Automated WhatsApp Confirmation & High-Risk Routing
Based on the calculated `risk_level`, the system sends an official Meta `Utility` template message and stores the returned `wamid` in `whatsapp_messages`:
- **LOW / MEDIUM Risk:** Sends order summary (Brand name, items/total price, short address) with two interactive Quick Reply buttons:
  - `[تأكيد الأوردر]` (Confirm Order)
  - `[إلغاء الطلب]` (Cancel Order)
- **HIGH Risk (Deposit Fallback):**
  - If the merchant enabled **Deposit Mode**, sends a polite WhatsApp template requesting prepayment of shipping fees (e.g., 80 EGP) via InstaPay or Vodafone Cash to confirm shipment, and sets order status to `AWAITING_DEPOSIT`.
  - Otherwise, skips automated confirmation and routes the order directly to `NEEDS_CALL`.

### Feature 6: Customer Reply Handling & Two-Way Store Sync
- Receives Meta WhatsApp webhook callbacks when customers tap Confirm/Cancel or when delivery statuses (`sent`, `delivered`, `read`, `failed`) arrive.
- Matches the callback to the exact order via `wamid` (idempotently—tapping twice does nothing).
- Updates `confirmation_status` to `CONFIRMED` or `CANCELLED`.
- Calls `StoreAdapter.syncOrderStatus()` to push a tag/note back to Shopify or EasyOrders (e.g., `COD_CONFIRMED` or `COD_CANCELLED`) so fulfillment/shipping integrations only pick up confirmed orders.

### Feature 7: Delayed Reminder & Manual Escalation Jobs
- **4-Hour Check (Delayed Job):** If the order is still `PENDING` 4 hours after the first message, sends **one** polite reminder message and marks `reminder_sent = true`.
- **12-Hour Escalation (Delayed Job):** If the order is still `PENDING` 12 hours after creation (or if the WhatsApp message failed because the number has no WhatsApp), automatically moves status to `NEEDS_CALL` so staff only call the unresponsive minority.

### Feature 8: Reputation Feedback Loop (Closing the Loop)
- Listens to order-fulfillment/status-update webhooks from EasyOrders and Shopify.
- When an order reaches a final logistics outcome (`DELIVERED` or `RTO` / returned), atomically updates `global_phone_reputation` (incrementing `total_orders` and either `delivered_count` or `rto_count`)—guarded by a flag on `orders` (`reputation_recorded = true`) so an order is never counted twice.

### Feature 9: Cold Start Solver (Historical CSV Importer)
- New merchants can upload a CSV/Excel export of their past orders (columns: phone, governorate/city, order status: delivered vs. returned).
- The backend normalizes and hashes the phones, seeds `global_phone_reputation` anonymously (with deduplication), and immediately returns a **Free RTO Insights Report** (overall RTO %, worst-performing governorates, repeat-refusal counts).

### Feature 10: Merchant Dashboard APIs & Daily Summary
- **Orders Management API:** Paginated list with filters (`risk_level`, `confirmation_status`, date range, search), dedicated `NEEDS_CALL` queue view, and manual override endpoints (staff marks an order as `CONFIRMED`, `CANCELLED`, or `DEPOSIT_VERIFIED` -> triggers store tag sync).
- **Analytics & Savings API:** Total orders processed, confirmation rate %, cancellation rate %, estimated EGP saved (`cancelled_high_risk_or_unconfirmed * merchant_shipping_cost`).
- **Nightly Merchant Summary Job:** Scheduled daily job sending a concise WhatsApp summary to the merchant showing orders confirmed, cancellations prevented before shipping, and estimated EGP saved today.

---

## 4. Order Lifecycle (State Machine)
- `PENDING` -> Initial state after WhatsApp confirmation is sent.
- `CONFIRMED` -> Customer tapped Confirm OR staff manually confirmed.
- `CANCELLED` -> Customer tapped Cancel OR staff manually cancelled.
- `AWAITING_DEPOSIT` -> High-risk order waiting for shipping fee transfer confirmation.
- `NEEDS_CALL` -> No WhatsApp response after 12h, WhatsApp failed, or High-Risk direct-call mode.

Final logistics outcome (tracked separately for the reputation loop):
- `UNKNOWN` -> `DELIVERED` | `RTO`

---

## 5. Non-Functional Requirements
- **Multi-Tenant Isolation:** Every query on `orders`, `whatsapp_messages`, and `webhook_logs` MUST be scoped by `merchant_id`.
- **Idempotency:** Webhook ingestion, WhatsApp replies, delayed jobs, and reputation updates must all be safely idempotent.
- **Security:** Encrypt store & WhatsApp API secrets at rest; verify webhook HMAC signatures; validate JWT auth for dashboard APIs.
- **No Over-Engineering:** Strictly exclude WooCommerce/Salla/Zid, ML models, OCR receipt scanning, subscription payment gateways, complex RBAC, and native mobile apps in MVP.