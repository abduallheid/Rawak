# Damage Liability Matrix (Draft)

**Owner:** business-analyst · **Users:** finance-risk (cost allocation), customer-care (claims intake) · **Status:** `Draft`, pending insurer limits and excess (REG-07, RISK-10)

> Spec §10 contains a draft liability matrix that is **not** in this repository. This draft is built from the finance-risk
> skill's cost-bearer categories. Reconcile it with Spec §10 before approval → `TBD — owner: business-analyst`.

Every damage claim carries exactly one `DMG-` cause code. The code decides the cost bearer. Approval limits apply by amount.

| Code | Cause | Example | Evidence required | Cost bearer | Notes |
|---|---|---|---|---|---|
| `DMG-TECH-WORK` | Technician workmanship error (van job) | Scratched rim, over-torqued nut, damaged TPMS sensor | Before and after photos, job card, technician statement | Insurer, minus excess. Platform pays the excess | Phase 1 main case. Limits TBD — insurer |
| `DMG-TECH-SAFETY` | Incident during work caused by not following safety procedure | Vehicle slipped off the jack | Photos, safety checklist record, control-tower log | Insurer, minus excess. Internal review | Links to RULE-10 |
| `DMG-PROD-DEFECT` | Product defect | Battery leak, tire bead failure | Serial/DOT scan, photos, the part itself returned | Supplier, via RMA | Platform may pay upfront and recover from supplier |
| `DMG-CUS-PREEXIST` | Damage that existed before the job | Cracked rim found during the job | **Pre-work photos**, customer acknowledgement in the app | Customer (no platform liability) | Needs pre-work photo step in D |
| `DMG-CUS-DATA` | Wrong vehicle or size data from the customer | Wrong tire fitted because the customer entered the wrong size | Order data, photo confirmation record | Customer | Boundary with RULE-01 fitment guarantee |
| `DMG-PART-WORK` | Partner workshop workmanship (Phase 2) | As `DMG-TECH-WORK`, at a partner | Partner job card, photos | Partner, from settlement holdback (RULE-05) | Not active in Phase 1 |
| `DMG-THIRD` | Third party | Passing vehicle hits the van or the customer's car on the roadside | Photos, police report if any | Third party or their insurer | Needs counsel input on process |
| `DMG-UNDET` | Cause not determined | — | All of the above | Held. Case escalated to the approval chain | Must be resolved to another code before settlement |

## Approval limits (to be set)
| Claim amount (EGP) | Approver | Status |
|---|---|---|
| Up to TBD | Customer-care lead | TBD — finance-risk |
| TBD to TBD | Finance manager | TBD — finance-risk |
| Above TBD, or any `DMG-UNDET` | Finance + Operations head | TBD — finance-risk |

## Open items
- Insurer limits and excess per claim → REG-07
- Whether the excess is ever recovered from technicians → REG-06 (labor law)
- Claim window after the job → aligns with RULE-05 `claim_window_days`
