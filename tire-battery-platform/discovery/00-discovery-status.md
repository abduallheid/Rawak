# Discovery — Gate Status Board

**Owner:** delivery-orchestrator · **Phase:** Discovery (before Phase 1 build) · **Overall: 🔴 Not ready to exit**

Discovery exit criteria come from the orchestrator's phase gates. All four are required.

| # | Exit criterion | Deliverable | Status | Next action | Owner |
|---|---|---|---|---|---|
| G1 | RULE-01…10 drafted with owners | [01-business-rules.md](01-business-rules.md), [../config/rule-parameters.yaml](../config/rule-parameters.yaml) | 🟡 Drafted. 0/10 approved. 3 conflicts open | Owners review each rule → `Proposed`. Reconcile with the Spec (OQ-01) | business-analyst |
| G2 | Regulators list confirmed by local counsel | [03-regulatory-register.md](03-regulatory-register.md) | 🔴 7 questions listed. Counsel not engaged | Engage counsel (OQ-08) | project-manager, security-compliance |
| G3 | Fawry & Paymob sandboxes tested for refund/adjust/void | [04-payment-sandbox-test-plan.md](04-payment-sandbox-test-plan.md) | 🔴 Plan written (17 capabilities). Not run | Get sandbox accounts (P-1, P-2) | solution-architect, finance-risk |
| G4 | Warehouse and first van base chosen | [05-site-selection.md](05-site-selection.md) | 🔴 Scoring method written. No data | Collect S-1…S-8 evidence | inventory-warehouse, operations-dispatch |

Supporting: [02-open-questions.md](02-open-questions.md) (17 open) · [06-raid-log.md](06-raid-log.md) (11 risks) · [07-liability-matrix.md](07-liability-matrix.md) (draft, 8 `DMG-` codes)

## Decisions needed from a human (orchestrator guardrails)
1. **Add the Spec** to `tire-battery-platform/spec/` (OQ-01). Every draft here says where it may differ from the Spec.
2. Name the **sponsor and start date** (OQ-02).
3. **Engage local counsel** and **request the insurer's limits and excess** (OQ-08, OQ-06).
4. **Open Fawry and Paymob sandbox accounts** (prerequisites P-1, P-2).
5. Approve the **site-selection weights** in 05.

## What can start in parallel (allowed before rule approval: prototyping only)
- UX prototypes: SOS 3-tap flow and the technician job card, Arabic RTL first (ux-ui-designer)
- Architecture ADR drafts that don't depend on G3: stack, offline-sync approach, geo/zones (solution-architect)
- Persona research plan for Beni Suef, Minya, Asyut (product-manager)
- Technician recruitment plan (RISK-09, project-manager)
