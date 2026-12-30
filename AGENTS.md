# TurfDesk

## Description

TurfDesk is a web application for one existing Nigerian shop that sells artificial carpet grass, flowers and related products.
Customers, staff and the owner each use it with different permissions, listed under "Who uses it".
Its one outcome is that every sale, payment and stock change in the shop is recorded in TurfDesk, so the owner can trust the day's numbers without being in the shop.

Source of truth: the PRD file named in the Folder map. If this file and the PRD differ, stop and ask before writing code. The user decisions listed under Stack override the PRD.

## Who uses it

- CUSTOMER: browses products, sends enquiries, requests orders and follows their own purchases. Sees their own records only.
- STAFF: uses `/desk`. Answers enquiries, checks recorded stock, records counts, builds orders within the owner's price limits, finalizes, records and verifies payments and releases goods. Each action needs the flag the owner grants for it (PRD 6.1).
- OWNER: uses `/desk` and `/desk/owner`. Sets prices, approves concessions, records incoming stock and its cost, records the daily cash handover and approves knowledge. Owner-only actions are not flags and cannot be granted to staff.
- Signed-out visitor: browses the public catalogue and uses only the public assistant tools listed in PRD 7.9.

## One thing the agent must do well

Enforce the money, stock and permission rules in server services, never only in the UI. The PRD says: "Frontend visibility is never the control." The database rules are only those in PRD 8.10 (plus any Flutterwave-specific constraints later approved in `.agents/rules/flutterwave.md`). Add or change none.

- Every stock change is one stock movement in the same transaction (FR-15). Stock is deducted only at release (FR-37), whatever the payment method. The only code that writes a sale release movement is `fulfilmentService.release()`.
- Staff may agree any price from the minimum up to the standard price (A-21). A lower price needs a price approval (FR-21 to FR-23). The server calculates every line, subtotal and total, and ignores totals sent by the client (AC-21.4).
- A payment is verified only when the credited amount equals the sale total. A sale has at most one verified payment (FR-31 to FR-34).
- Sales, audit rows, stock movements, cash handovers and stock corrections are never edited or deleted. A fix is a new row or, for a sale, a cancellation and a new order.
- Order statuses and allowed moves are the table in PRD 6.0. Any other move fails with `INVALID_TRANSITION` (FR-27).
- Customer queries use the session's customer profile only. Another customer's record returns 404 (FR-6). Owner-only data, as defined in Definitions, is read only by the owner.
- Every create and state change takes an idempotency key. Every error uses the body in FR-50 and the codes in PRD 8.8.
- The assistant has no tool for payment verification, fulfilment release, stock movement, stock correction, price setting, price approval decisions, procurement writes, knowledge approval, staff management or settings (7.11). An agreed price on a draft line goes through the same minimum price check as the screen.
- When knowledge search finds no confident match, the assistant says it does not know and offers the enquiry or escalation route (7.8).

## MVP scope (PRD 5.1)

1. Customer registration, login and account recovery (FR-1 to FR-3).
2. Staff accounts and staff permissions managed by the owner (FR-4, FR-5).
3. Product catalogue with categories, variants and photos (FR-7 to FR-9).
4. Area and quantity helper for grass (FR-10).
5. Customer enquiries, staff enquiry inbox and owner escalations (FR-11 to FR-13).
6. Recorded stock levels, stock movement ledger and physical stock counts (FR-14 to FR-16).
7. Owner-only stock receipts, purchase costs and procurement payments (FR-17 to FR-19).
8. Owner price management, staff negotiation inside the range, concession requests and owner approval (FR-20 to FR-23).
9. Orders, finalized sales, status history and cancellation (FR-24 to FR-28).
10. Payment recording and verification for bank transfer, POS and cash (FR-29 to FR-34).
11. Collection and delivery handover with the stock deduction rule (FR-35 to FR-38).
12. Customer purchase history and order tracking (FR-39, FR-40).
13. Business knowledge with drafts, owner approval and versions (FR-41 to FR-43).
14. AI assistant for customers, staff and owner with MCP tools (FR-44 to FR-46).
15. Owner daily overview, audit log, AI activity review and business settings (FR-47 to FR-49).
16. Failure handling and audit logging (FR-50, FR-51).
17. Action PIN for money and stock actions (FR-52).
18. Daily cash handover (FR-53).
19. Owner alerts (FR-54).
20. AI spend cap (FR-55).

U-1. Online payment through Flutterwave (now listed in PRD 3.1, 5.1, 6.8, 8.1, 8.10, and `PaymentMethod.FLUTTERWAVE` / `flwTxRef` / `flwTransactionId` in PRD 8.11). It pays a sale's full total. Its exact flow is not defined yet. Write no Flutterwave application code until `.agents/rules/flutterwave.md` exists and the user approves it. Whether FR-29 to FR-34 apply to Flutterwave payments is an open question. Ask before building it.

Build order (PRD 5.4): build Stage 1 (FR-1 to FR-40, FR-47 to FR-54) before Stage 2 (FR-41 to FR-43, FR-45, FR-46, FR-55) and Stage 3 (FR-44). The customer assistant setting defaults to off. Only the user decides that a gate is met. The success metrics are M-1, M-2, M-2b, M-3, M-4 and M-5 in PRD section 12. They need no code beyond the screens and data the FRs name.

## Not in scope for the MVP (PRD 3.1, 5.2, 5.3)

- Deposits, instalments or part-payment.
- Supplier directory or supplier logins.
- Delivery partner integration, route planning or a delivery price formula.
- Returns, refunds, damaged stock, offcut and remnant tracking. The only refund feature is the refund fields the owner enters when cancelling a paid order (FR-28). TurfDesk sends no refunds.
- A stock reservation ledger.
- SMS and WhatsApp messaging integration.
- Native Android or iOS apps.
- Accounting, tax and payroll.
- Loyalty points, coupons, reviews and wishlists.
- Multi-branch or multi-business support, or a public marketplace for other sellers.
- Any feature that sets prices for the owner or replaces physical stock counts.
- An assistant that acts on its own. It reads, drafts and asks. People approve.

Deferred to v2 (PRD 5.3): sales reports, margin per sale, reorder suggestions, timed stock holds, delivery fee guidance, SMS or WhatsApp notifications, assistant quality tuning, returns and refunds. Build none of these. The fields PRD 5.3 lists are already in the PRD 8.11 schema. Add no field or table for a v2 feature.

## Stack

Fixed by the user:
- Next.js (App Router) and TypeScript
- Prisma and PostgreSQL
- pgvector for vector data, in the same database as the app tables
- Gemini (free tier in both development and production; model and key read from environment variables only)
- Flutterwave, for online payments only (full total). Bank transfer, POS and cash keep the PRD flows (FR-29 to FR-34).

User decisions reflected in the PRD:
- Online payment is in v1 and uses Flutterwave (`U-1`; `PaymentMethod.FLUTTERWAVE` with `flwTxRef` and `flwTransactionId` in PRD 8.11). Deposits, instalments and part-payment stay out of scope.
- Gemini uses the free tier in both development and production (PRD `A-39`, `7.1`, `8.1`, `11.3`). Read model names and keys from environment variables only. Do not send passwords, PINs, tokens, or owner-only procurement data in prompts.
- The user runs every database migration by hand.

Services and libraries the PRD names (7.1, 8.1, 8.3, 8.6): Vercel hosting, Vercel Cron, Vercel Blob, Neon, Better Auth, Resend, Vercel AI SDK, the MCP TypeScript SDK, Zod, decimal.js, ESLint. Add nothing else without asking.
Do not use the Better Auth `admin` plugin (8.4). Add no Redis, queue service, separate vector database or separate backend server (8.1).

## Folder map

`AGENTS.md` (this file) sits at the project root. Ask before creating any folder not in this table. Route folders under `src/app/` for routes and screens the PRD names are allowed.

| Path | Holds |
|---|---|
| `docs/TurfDesk-PRD-v1.1.md` | The PRD, inside `docs/`. If it is missing, stop and ask. |
| `.agents/rules/` | The detailed rules files listed below |
| `src/app/` | Pages and route handlers (App Router) |
| `src/app/desk/owner/` | Owner-only screens |
| `src/app/api/owner/` | Owner-only API routes |
| `src/server/auth/` | `requireActor()` and request context |
| `src/server/services/` | Business rules and transactions |
| `src/server/owner/` | Owner-only server code. Import it only from `src/app/desk/owner/**`, `src/app/api/owner/**` and `src/server/mcp/tools/getOwnerSummary.ts`. |
| `src/server/mcp/` | MCP server and assistant tools |
| `src/server/ai/` | Chat, guards, embeddings |
| `src/server/db/` | Prisma client and owner-only guard extension |
| `prisma/schema.prisma` | Prisma schema |
| `prisma/migrations/` | Migration files for schema changes the user approved in this session. Never write SQL that drops or renames a table, column, constraint, trigger or grant. |
| `middleware.ts` | Session cookie check and redirects only. It never decides access (8.3). The PRD gives no folder. Put it where the installed Next.js version expects it, and ask if unsure. |

## How to work in this codebase

1. Each response implements at most one FR or one fix the user named. Stop after it and wait for the user.
2. Name the FR and AC numbers the change covers. If no FR covers the change, write "No FR" and quote the user's request.
3. Ask before adding, removing or upgrading any package.
4. Never run any `prisma migrate`, `prisma db` or `prisma studio` command, seed, reset or query against any database. Write a migration file only for a schema change the user approved in this session. Then tell the user which migration to run.
5. Write the tests the ACs require, including database tests. Do not run database tests. Give the user the command to run.
6. Put business rules in `src/server/services/`, except owner-only procurement rules, which go in `src/server/owner/` (FR-19). Route handlers and MCP tools call the same service functions.
7. Every route marked with a role or flag in PRD 8.5 calls `requireActor()`. Routes marked Public skip it. `/api/cron/nightly` checks its secret header instead.
8. Every assistant tool re-checks permission in its handler (7.9). Only the public tools in 7.9 run for signed-out visitors.
9. Validate every input with Zod and reject unknown fields.
10. Store money as whole kobo. Calculate with decimal.js, never JavaScript floating point. Details are in `.agents/rules/pricing.md`.
11. Never log or return passwords, PINs, PIN hashes, session tokens or API keys.
12. PRD lines marked ASSUMPTION are build instructions, unless a blocking open question below covers them. Stop and ask when the PRD and this file are both silent on something you need.
13. End every response with a list headed "Assumptions". Write "None" if there are none.

## Where the detailed rules live

Schema, SQL, model names, dimensions, prices, thresholds and environment variable names are not in this file. They live in the rules files below and in the PRD sections named.
All rules files live in `.agents/rules/`, one topic per file. Each starts with trigger frontmatter that the user sets. Do not change it. Do not create or edit rules files unless the user asks. If one is missing, use the PRD section in the table and tell the user it is missing. These file names are proposed and not confirmed by the user.

| Rules file in `.agents/rules/` | Holds | PRD source |
|---|---|---|
| `access.md` | Roles, flags, permission matrix, sessions, owner-only guard | 6.1, 6.2, 8.3, 8.4 |
| `pricing.md` | Price range, concessions, approvals, money arithmetic | 6.6, 8.6 |
| `orders-payments.md` | Order lifecycle, sales, payment verification, PIN, cash handover | 6.0, 6.7, 6.8, FR-52, FR-53 |
| `stock.md` | Recorded, committed and free stock, ledger, counts, release | 6.5, 6.9 |
| `database.md` | Prisma schema, constraints, triggers, grants, transactions | 8.6, 8.10, 8.11 |
| `api-errors.md` | Routes, error codes, idempotency, caching, failure handling | 8.5, 8.7, 8.8, FR-50 |
| `audit.md` | Audit actions and rules | FR-51, 8.9 |
| `ai-assistant.md` | Models, system prompt, guards, refusals, tools, spend cap | 7, FR-44 to FR-46, FR-55 |
| `vector.md` | What is embedded, chunking, retrieval, calibration, index | 9, 10 |
| `flutterwave.md` | Flutterwave payment flow and its checks | None. User decision. |
| `env.md` | Environment variable names and services | 7.1, 8.1, 8.6 |

For an FR that no rules file covers, read that FR in the PRD.
Open questions that block build (PRD 14): OQ-1 blocks FR-1 to FR-3. OQ-6 blocks stock units and quantities. OQ-8 blocks FR-29 to FR-34. OQ-12 blocks FR-7 to FR-9. OQ-14 blocks FR-21 to FR-23. FR-1 also waits for the week 1 phone sign-in test (8.4). Ask the user for these answers before building them.

## Definitions

- Record type: one of the five types in PRD 6.0: Enquiry, Order, Sale, Payment, Fulfilment. Elsewhere in this file, "record" means any stored row.
- Enquiry: a question or request from a customer, submitted by them or logged by staff.
- Order: a proposed set of items, quantities, prices and fulfilment method. Editable until finalized.
- Sale: the finalized terms of an order. No role can change any field of a sale or its lines. A change needs a cancellation and a new order (AC-26.2).
- Payment: one attempt to pay a sale's full total, with method, reference and verification status. Adding a payment method value is a schema change. Ask first.
- Fulfilment: the physical handover by collection or delivery. Of the five record types, it is the only one that can change stock, and only at release. Release is the moment goods leave the shop with the customer or the delivery person.
- Stock movement: one ledger row for a receipt, a sale release or an owner correction. It is never edited or deleted (FR-15). Recorded stock is the sum of all stock movements for a variant.
- Committed stock: line quantities on orders that are finalized, payment submitted or paid. Free to promise is recorded stock minus committed stock. Staff promise only from free to promise.
- Availability band: the label customers see instead of a quantity. It comes from free to promise and the owner's thresholds. Labels are in FR-8 and AC-8.4.
- Standard price: the owner's list price and the highest price staff may agree (A-21). Minimum price: the lowest price staff may agree without owner approval.
- Concession: a price below the minimum. It needs a price approval: the owner's yes to one price on one order line. An approval expires and can be used once (FR-23).
- Escalation: a question staff send to the owner about an enquiry or an order. It is stored as its own record (FR-13).
- Verified payment: a payment confirmed by the owner or by staff with that method's verify flag (6.1). Customer submissions never count as verified. How a Flutterwave payment becomes verified is an open question.
- Permission flag: one of the staff flags in PRD 6.1, such as ORDER_MANAGE or PAYMENT_VERIFY_TRANSFER.
- Action PIN: a personal PIN required to finalize, verify, release and record a cash handover (FR-52).
- Owner alert: a record of an event that needs the owner and is not already a pending record (FR-54).
- Knowledge entry: shop knowledge with versions marked draft, approved or superseded. Only the current approved version is shown or used (AC-41.1). Its audience, PUBLIC or STAFF, sets who may see it.
- Product profile: generated text for one active product, with no prices or stock (9.1).
- Chunk: a piece of an approved knowledge version or product profile, stored with its embedding for semantic search (PRD 9.3).
- Tool categories (FR-46): a READ tool runs at once. A REVERSIBLE_WRITE tool creates drafts only. An approval-gated tool never runs in the model call; a person confirms it on a card.
- Guard: a server check that blocks an assistant answer containing a price, payment status or stock claim no tool returned (7.6).
- Owner-only data: product costs, procurement records and payments, supplier balances, the audit log, cash handovers, owner alerts, and cross-user AI oversight data (FR-48: all users' `AiConversation`/`AiMessage` review lists, `AiRetrieval`, `AiToolCall`, `AiAnswerReview`, and `AiUsageCounter`). Only the owner reads it. Any request may create audit rows and owner alerts. Customers and staff read only their own `AiConversation`/`AiMessage` chat threads (scoped by `userId: ctx.userId`); the Prisma `OWNER_ONLY` extension in PRD 8.4 covers the 6 non-AI owner-only models only.
- Tier: a service's pricing plan, such as the Gemini free tier and paid tier (PRD 7.1). Stage: one of the three release stages in PRD 5.4.
