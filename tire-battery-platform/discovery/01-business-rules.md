# Business Rules Specification — RULE-01…10 (Draft)

**Owner:** business-analyst · **Gate:** Discovery ("RULE-01…10 drafted with owners") · **Status of every rule:** `Draft`

Each rule follows the BA template: statement, parameters, conditions, exceptions, worked example, owner, domains, status.
Parameters are **configuration with effective dates and audit**, never code constants. Every parameter value below is
`TBD` until its decision owner approves it. **Example amounts are illustrative only** and are not prices.

> **Source gap:** the full Spec (*Refactored Enterprise Feature Specification*) is not in this repository. These drafts are
> built only from the agent skills pack. Before approval, check each rule against Spec §4 and §10 → `TBD — owner: business-analyst`.

Approval states: `Draft` → `Proposed` (owner reviewed) → `Approved` (owner + sponsor signed; build may start) → `Superseded`.
No build work on a blocked capability starts until its rule is `Approved`. Prototyping is allowed.

---

## RULE-01 Fitment guarantee
- **Statement:** When the platform's fitment engine recommends a product for a customer's vehicle and the product does not fit, the platform shall bear the cost of the correction, up to a cap.
- **Parameters:** `fitment_guarantee_cap_egp` (TBD) · `covered_costs` (product swap, return visit, restocking — TBD which) · `customer_data_error_excluded` (proposed: true)
- **Conditions:** the vehicle was chosen through YMM/trim selection or sidewall size entry, and the order shipped the recommended SKU.
- **Exceptions:** the customer entered wrong vehicle or size data, or rejected the photo confirmation → not covered (cost bearer: customer, see `DMG-CUS-DATA`). The fitment data licence may limit who carries the cost of data errors → TBD with the data provider.
- **Example:** The selector recommends 205/55R16 and the technician finds 195/65R15 fitted on-site. Platform cost: return visit plus swap, up to the cap. The customer pays nothing extra.
- **Owner:** Product + Finance · **Domains:** A, F (returns), B · **Blocks:** A fitment guarantee message, F wrong-fit returns

## RULE-02 Core acceptance
- **Statement:** A core discount shall be finalized only when a technician scans and grades a returned battery as `Accepted`.
- **Parameters:** `accepted_size_classes` · `accepted_condition_grades` · `no_core_grace_days` (TBD) · `no_core_charge` (proposed: full core-discount amount)
- **Conditions:** the core discount appears at checkout as `Pending`. It becomes revenue only when finalized (finance-risk rule).
- **Exceptions:** the customer has no core on site → either charge `no_core_charge` via payment delta, or allow an N-day return. **Decision pending.** Core-swap fraud (a bad battery presented as the core) → grading photo required.
- **Example:** Battery 3,000 with core discount 300 → checkout shows 2,700, with 300 pending. Core rejected → 300 charged via payment delta.
- **Owner:** Inventory + Product · **Domains:** B, D, F, H · **Blocks:** B core discount, D core log

## RULE-03 DOT age policy
- **Statement:** Tires shall be reserved first-expired-first-out (FEFO) by DOT week/year, within a maximum age. Older stock may be sold only at a discount and with the customer's explicit opt-in.
- **Parameters:** `dot_max_age_months_standard` (TBD) · `dot_discount_ladder` (age band → % discount, TBD) · `dot_hard_block_age_months` (TBD) · `opt_in_required_above_months` (TBD)
- **Conditions:** applies to tires. Battery shelf-life and storage rules sit with inventory-warehouse → TBD whether they belong in this rule or in a RULE-1xx.
- **Exceptions:** DOT *markdown* (automatic price reduction) is **P1**. In Phase 1, the ladder is applied manually or by configured price rule only.
- **Example:** Stock with DOT 2024 and 2026. Reservation picks 2024 if it is within `dot_max_age_months_standard`. Otherwise it is shown only with the opt-in banner and the ladder discount.
- **Owner:** Category + Finance · **Domains:** E (FEFO), B (pricing), A (product display) · **Blocks:** E reservation, B pricing

## RULE-04 Warranty proration
- **Statement:** Warranty claims shall be settled with a prorated credit, based on time or usage since installation. The cost bearer is decided by failure cause.
- **Parameters:** `proration_basis` (months / tread depth / km — TBD per category) · `free_replacement_period_months` (TBD) · `proration_formula` (TBD) · `cost_bearer_by_cause` (supplier for defect, platform for installation, customer for misuse)
- **Conditions:** the warranty is auto-issued at job close and bound to serial/DOT, vehicle and customer.
- **Exceptions:** supplier warranty terms per brand may be more or less generous → the platform terms must not promise more than recovery covers without Finance sign-off. Consumer-protection minimum terms → `TBD — counsel`.
- **Example:** Battery with a 24-month warranty fails at month 18 from a manufacturing defect. The customer gets the prorated credit per formula, and the platform recovers the cost from the supplier through RMA.
- **Owner:** Category + Finance · **Domains:** F, H · **Blocks:** F warranty

## RULE-05 Partner vs. van liability
- **Statement:** For every job, liability for workmanship damage shall follow the party that performed the work. Partner settlements shall hold back an amount until the claim window closes.
- **Parameters:** `holdback_pct` (TBD) · `claim_window_days` (TBD) · `partner_insurance_required` (TBD) · `partner_liability_cap_egp` (TBD)
- **Conditions:** partners are **Phase 2**. In Phase 1 all jobs are van jobs by employed technicians, and damage is insured (cause-coded).
- **Exceptions:** the product failed and not the workmanship → supplier. Disputed cause → evidence (photos, scans) decides, and the approval limit applies.
- **Example:** A partner job settles for 10,000 in a cycle. `holdback_pct` is held until `claim_window_days` pass without an open claim.
- **Owner:** Operations + Legal · **Domains:** G, H, F · **Blocks:** G settlement (P1/Phase 2, so this does not block Phase 1)

## RULE-06 SOS SLA
- **Statement:** Each zone type shall carry a configured SOS arrival SLA. The SLA clock starts at a defined event. Breaches trigger configured compensation. The platform shall decline SOS requests it cannot serve rather than overpromise.
- **Parameters:** `sos_sla_minutes[zone_type]` for `city_core`, `highway_corridor`, `outlying` (TBD) · `sla_clock_start_event` (proposed: payment authorized or COI OTP confirmed — TBD) · `breach_compensation` (TBD) · `decline_if_no_eligible_van_eta_within_sla` (proposed: true, offer partner if available)
- **Fixed by NFR-03:** order-to-dispatch decision < 60 s. Auto-fallback to the next van or partner if no acceptance within 3 min.
- **Conditions:** the same configured values drive dispatch, customer messaging and compensation (orchestrator consistency check C ↔ J).
- **Exceptions:** an SLA breach caused by the customer (unreachable, wrong pin) → no compensation. Conflict check against RULE-08: a cancellation fee and SLA compensation must not both apply to the same SOS order.
- **Example:** A Minya city-core SOS is confirmed. If the van ETA is beyond `sos_sla_minutes[city_core]`, the customer is told before confirming. If it is later breached, `breach_compensation` is issued automatically.
- **Owner:** Operations + Product · **Domains:** C, J, B · **Blocks:** C SOS, J compensation

## RULE-07 Cash-on-installation (COI) limits
- **Statement:** COI orders shall be confirmed by OTP and limited by order value and risk score. Technician cash on hand shall not exceed a per-shift cap.
- **Parameters:** `coi_max_order_value_egp` (TBD) · `coi_deposit_threshold_egp` (TBD) · `coi_risk_score_inputs` (history, no-shows, order value, zone, time) · `tech_cash_cap_egp_per_shift` (TBD) · `block_new_coi_at_pct_of_cap` (TBD) · `same_day_deposit_required` (proposed: true) · `cash_variance_tolerance_pct` (TBD; KPI target is < 0.3% COI collection variance)
- **Conditions:** Fawry reference-code payment is offered as the lower-risk cash alternative.
- **Exceptions:** employee cash-shortage handling must match the employment policy → `TBD — counsel` (labor law).
- **Example:** A technician's wallet reaches `block_new_coi_at_pct_of_cap`. Dispatch stops assigning COI jobs to that technician until a deposit is recorded.
- **Owner:** Finance + Risk · **Domains:** H, D (cash wallet), C · **Blocks:** H COI, D cash wallet

## RULE-08 Cancellation and no-show fees
- **Statement:** Cancellation and no-show fees shall depend on order stage. They shall be shown to the customer before payment.
- **Parameters:** `fee_by_stage` with stages `before_dispatch`, `after_dispatch`, `technician_en_route`, `technician_on_site`, `customer_no_show` (amounts TBD) · `free_cancellation_window_minutes` (TBD) · `failed_visit_reason_codes` (list TBD with operations)
- **Conditions:** the fee is applied as a payment delta, or charged against a COI deposit if one exists.
- **Exceptions:** failure caused by the platform (no stock, technician late beyond SLA, safety refusal under RULE-10 for platform reasons) → no fee. Consumer-protection limits on fees → `TBD — counsel`.
- **Example:** The customer cancels after the technician is en route → `fee_by_stage[technician_en_route]` is charged, then the order is rebooked or refunded.
- **Owner:** Product + Finance · **Domains:** B, C, H, J · **Blocks:** B policy display, C failed visits

## RULE-09 On-site substitution
- **Statement:** A technician may substitute a product on-site only with the customer's approval through an approval link. The price delta is capped.
- **Parameters:** `substitution_max_price_delta_pct` (TBD) · `substitution_max_price_delta_egp` (TBD) · `approval_channel` (proposed: WhatsApp/SMS link, OTP fallback) · `allowed_substitution_classes` (same size/spec only, TBD)
- **Conditions:** the substitute must be on the van manifest and pass fitment checks.
- **Exceptions:** a delta above the cap → dispatcher approval and a re-quote. A higher price that the platform chooses to absorb (e.g., original out of stock) → Finance approval limit.
- **Example:** The ordered brand is not on the van. An equivalent costs 4% more, within the cap. The customer approves via link, and the payment delta is captured.
- **Owner:** Product + Operations · **Domains:** D, B, H, E · **Blocks:** D on-site changes

## RULE-10 Safety refusal
- **Statement:** A technician shall refuse or stop a job when a defined safety condition is met. The refusal is never penalized, and the customer policy for refused jobs is shown up front.
- **Parameters:** `safety_refusal_conditions` (e.g., unsafe roadside position, damaged wheel/hub, leaking or swollen battery, hostile environment — list TBD with operations) · `refusal_fee_applies` (by cause, TBD) · `lone_worker_escalation` (TBD)
- **Conditions:** the safety checklist in the technician app is mandatory before work starts.
- **Exceptions:** a condition caused by the customer (e.g., a damaged rim that makes fitting unsafe) → TBD whether a call-out fee applies (link to RULE-08).
- **Example:** On a highway shoulder with no safe working space, the technician records a refusal with a reason code and photo. The control tower offers tow or partner alternatives.
- **Owner:** Operations + Legal · **Domains:** D, C, J · **Blocks:** D safety controls

---

## Cross-rule conflicts to resolve
| ID | Conflict | Rules | Proposed resolution | Status |
|---|---|---|---|---|
| CONF-01 | Cancellation fee vs. SLA compensation on the same SOS order | RULE-06, RULE-08 | Compensation wins if the platform breached first. No fee if the customer cancels after a breach | Open |
| CONF-02 | Safety refusal fee when the cause is customer-side | RULE-10, RULE-08 | Separate reason codes: platform cause → no fee, customer cause → TBD | Open |
| CONF-03 | No-core charge collected while the technician is offline | RULE-02, RULE-07 | Charge recorded as an offline event and captured on sync. COI cash counted into the wallet | Open |
