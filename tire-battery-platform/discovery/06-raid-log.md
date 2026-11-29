# RAID Log

**Owner:** project-manager · Risks RISK-01…10 are preloaded from the project-manager skill (Spec §9 plus launch context). Likelihood and impact are 1–5 and are first estimates for review.

## Risks
| ID | Risk | L | I | Mitigation | Owner | Status |
|---|---|---|---|---|---|---|
| RISK-01 | Dispatch fails under SOS pressure | 3 | 5 | Human-in-the-loop control tower, conservative per-zone SLAs (RULE-06) | operations-dispatch | Open |
| RISK-02 | Van and app inventory don't match | 4 | 4 | Scan-to-consume, nightly closing counts, daily variance review | inventory-warehouse | Open |
| RISK-03 | Fitment data errors | 3 | 4 | Licensed data, local overrides, customer photo confirmation | product-manager | Open |
| RISK-04 | Fawry/Paymob adjustment or refund limits | 4 | 4 | Sandbox in Discovery (04), cancel-and-reissue fallback | solution-architect | Open |
| RISK-05 | Cash leakage | 3 | 4 | Wallet limits, same-day deposit, unannounced reconciliation (RULE-07) | finance-risk | Open |
| RISK-06 | Regulatory exposure (e-invoice, hazardous waste, PDPL, consumer finance) | 3 | 5 | Phase 1 items with named owners, counsel memos (03) | security-compliance | Open |
| RISK-07 | Over-building before unit economics are proven | 4 | 4 | Phase gates on margin per job | product-manager | Open |
| RISK-08 | Inter-city distance and coverage gaps in Upper Egypt | 4 | 3 | Zone-type SLAs, offline-first app, partner fallback | operations-dispatch | Open |
| RISK-09 | Technician hiring and certification lead time | 3 | 4 | Start recruitment at M1 | project-manager | Open |
| RISK-10 | Insurance limits and excess unknown | 4 | 3 | Obtain them before damage-claim approvals are configured (REG-07) | finance-risk | Open |
| RISK-11 | Full Spec not in the repo. Discovery outputs may diverge from it | 5 | 3 | Add the Spec (OQ-01). Reconcile all drafts before approval | business-analyst | **Open — new** |

## Assumptions
| ID | Assumption | Source | Validate by |
|---|---|---|---|
| A-01 | Inventory is platform-owned, technicians are employees, and installation damage is insured | Pack README (Spec §10 confirmed) | — (confirmed) |
| A-02 | Phase 1 runs in one to two zones and is van-led only (no partners) | Pack README (Spec §7) | — (confirmed) |
| A-03 | Customers mainly reach the platform through WhatsApp, and cash and Fawry reference codes are common | business-analyst skill | Customer research (product-manager) |
| A-04 | Location comes from a GPS pin plus landmark text. Street addresses are not relied on | business-analyst skill | Field test |

## Issues
| ID | Issue | Owner | Status |
|---|---|---|---|
| ISS-01 | No sponsor or start date recorded (OQ-02) | sponsor | Open |

## Dependencies
External dependencies are tracked in `02-open-questions.md` (OQ-05…OQ-15) and `03-regulatory-register.md`.
