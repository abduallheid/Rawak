# Fawry & Paymob Sandbox Test Plan

**Owners:** solution-architect (design) · finance-risk (acceptance) · devops-engineer (sandbox access) · **Gate:** Discovery ("Fawry & Paymob sandboxes tested for refund/adjust/void") · **Milestone:** M2 · **Risk:** RISK-04

**Purpose:** find out what each provider *actually* supports before the payment abstraction is built. Each row's results
become the adapter's **capability flags**. The pack's rule applies: never assume a provider supports partial adjustment.

**Status: not run.** Every result cell below is `TBD — owner: solution-architect`. Do not fill one in from documentation or
memory. A cell is filled only from an observed sandbox response, with the evidence linked.

## Prerequisites
| # | Item | Owner | Status |
|---|---|---|---|
| P-1 | Fawry merchant sandbox account and credentials (secret names only in docs: `FAWRY_SANDBOX_MERCHANT_CODE`, `FAWRY_SANDBOX_SECURE_KEY`) | finance-risk → devops | TBD |
| P-2 | Paymob sandbox account and credentials (`PAYMOB_SANDBOX_API_KEY`, `PAYMOB_SANDBOX_HMAC_SECRET`) | finance-risk → devops | TBD |
| P-3 | Public HTTPS webhook receiver for the sandbox (request-logging only) | devops-engineer | TBD |
| P-4 | Each provider's current API documentation version, recorded with the date read | solution-architect | TBD |
| P-5 | Fee schedule, settlement timeline and installment products from the commercial contact | finance-risk | TBD |

## Capability matrix (to be filled from sandbox runs)
Adapter interface: `authorize`, `capture`, `refund(partial)`, `void`, `adjust`, `status`, `parseWebhook`.

| ID | Capability | Methods to test | Why it matters | Fawry | Paymob |
|---|---|---|---|---|---|
| CAP-01 | Separate authorize and capture | card, wallet | Hold at checkout, capture at job sign-off | TBD | TBD |
| CAP-02 | Capture an amount **lower** than authorized | card | Removed item on-site (RULE-09) | TBD | TBD |
| CAP-03 | Increase the amount after authorization (adjust up) | card, wallet | Substitution delta, no-core charge (RULE-02/09) | TBD | TBD |
| CAP-04 | Void an authorization before capture | card | Cancellation before dispatch (RULE-08) | TBD | TBD |
| CAP-05 | Void after capture (same day) | card | Wrong charge correction | TBD | TBD |
| CAP-06 | Full refund after capture | card, wallet, reference code | Cancellation, return | TBD | TBD |
| CAP-07 | **Partial** refund, single | card, wallet | Fee retained on cancellation, warranty proration | TBD | TBD |
| CAP-08 | Multiple partial refunds on one transaction | card | Core reversal plus later return | TBD | TBD |
| CAP-09 | Refund for a cash reference-code payment (and how the money reaches the customer) | reference code | Fawry cash alternative to COI | TBD | TBD |
| CAP-10 | Reference-code expiry and how it is configured | reference code | Order hold window | TBD | TBD |
| CAP-11 | Installments / BNPL offered, and who is the lender | card, BNPL | Phase 2 only. FRA question, see regulatory register | TBD | TBD |
| CAP-12 | Webhook events emitted for each state above | all | Webhooks are the source of truth | TBD | TBD |
| CAP-13 | Webhook signature scheme and verification | all | Security control | TBD | TBD |
| CAP-14 | Idempotency key support on money calls | all | NFR-04 | TBD | TBD |
| CAP-15 | Status query for reconciliation | all | Daily reconciliation | TBD | TBD |
| CAP-16 | Hosted page or fields (no card data on platform) | card | PCI scope minimization | TBD | TBD |
| CAP-17 | Refund and adjust time windows (how many days after capture) | card | Warranty and return policy timing | TBD | TBD |

## Test cases per capability
For each CAP row and each provider, record:
1. **Request:** endpoint, payload (no real PAN; sandbox test cards only), idempotency key.
2. **Response:** status code and body (secrets redacted).
3. **Webhook(s):** event name, payload, arrival delay, signature verified yes/no.
4. **Replay:** same call repeated with the same idempotency key → duplicate rejected or no-op?
5. **Result:** `Supported` / `Supported with limits (state them)` / `Not supported` / `Unclear — ask provider`.
6. **Evidence:** link to the saved log in the sandbox evidence folder (not committed if it contains tokens).

## Decisions this test drives
| If not supported | Fallback (architect's reference design) | Rule / domain affected |
|---|---|---|
| Adjust up (CAP-03) | **Cancel-and-reissue**: void or refund the original, issue a new payment for the new total, link both to one `Payment` | RULE-02, RULE-09 · B, D, H |
| Partial refund (CAP-07/08) | Full refund plus a new charge for the retained amount, or a credit note with manual payout | RULE-04, RULE-08 · F, H |
| Separate auth/capture (CAP-01) | Capture at checkout and refund the differences. Higher refund volume, so reconciliation is reviewed | B, H |
| Reference-code refund (CAP-09) | Refund to the customer's wallet or bank via manual payout with approval limit | H, J |

## Exit criteria
- [ ] Every CAP row has a result for both providers, with evidence
- [ ] Capability flags table approved by solution-architect and finance-risk
- [ ] Fallback chosen for every `Not supported` row and written up as an ADR (`ADR-00x Payment adjustment fallback`)
- [ ] Open questions sent to provider account managers, with replies logged
