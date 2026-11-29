# Regulatory Register

**Owner:** security-compliance · **Confirmation:** local counsel (not yet engaged → `TBD — owner: project-manager`) · **Gate:** Discovery ("regulators list confirmed by local counsel") · **Risk:** RISK-06

Nothing in this register is legal advice or a settled obligation. Every obligation is a **question for counsel**. The status
column moves to `Confirmed` only with a counsel memo reference.

| ID | Area | Body | Questions for counsel | Platform areas affected | Phase needed | Status |
|---|---|---|---|---|---|---|
| REG-01 | E-invoicing / e-receipt, VAT, withholding tax | Egyptian Tax Authority | Is B2C an e-receipt and B2B an e-invoice? What is the issuance trigger (payment, job close, delivery)? How do credit notes work for refunds, adjustments and core reversals? What registration or certification is needed, and through which integrator? What are the retention periods? | H ledger and e-invoice, B checkout, F returns | Phase 1 (P0) | TBD — counsel |
| REG-02 | Hazardous waste (lead-acid batteries) | Ministry of Environment | Is a manifest needed per batch? What are the hauler licence requirements and how are they checked? What does the certificate of disposal contain? What are the storage limits and conditions at the warehouse and van base? How long are records kept? | F core and waste, E battery storage | Phase 1 (P0, cores are collected from day 1) | TBD — counsel |
| REG-03 | Consumer finance / BNPL | Financial Regulatory Authority | Who must be the licensed lender? What disclosures are required? What role may the platform play (referrer, agent)? | H tenders (BNPL is Phase 2) | Phase 2 | TBD — counsel |
| REG-04 | Consumer protection | Consumer Protection Agency | How must prices be displayed (VAT-inclusive)? What are the minimum cancellation and returns terms, and how are cancellation fees limited (RULE-08)? What are the minimum warranty terms (RULE-04)? What are the complaint-handling obligations? | B, F, J | Phase 1 (P0) | TBD — counsel |
| REG-05 | Personal data (PDPL) | Personal Data Protection Center | What is the lawful basis per data type (phone, GPS, plate/VIN, photos, signatures, call recordings)? What consent records are needed? How are data-subject rights handled? What are the cross-border transfer rules (cloud hosting region)? What licensing or registration is needed? How are breaches notified? | L, all customer and technician apps, hosting choice | Phase 1 (P0) | TBD — counsel |
| REG-06 | Employee cash handling | Labor law (via counsel) | May cash shortages be recovered from employees, and how? What is the lawful basis for unannounced checks? Who owns technician device monitoring and location tracking? | H cash wallet (RULE-07), D, operations | Phase 1 (P0) | TBD — counsel |
| REG-07 | Installation damage insurance | Insurer (contract, not a regulator) | What are the limits and the excess per claim? Which cause codes are covered? What evidence is required? How long does settlement take? | F damage claims, liability matrix | Phase 1 (P0) | TBD — insurer |

Bodies REG-01…05 come from the skills pack's regulatory map ("per Spec §10"). REG-06 and REG-07 come from the pack's open
items (employment cash policy, insurance limits). **Ask counsel whether any other body applies.** Examples to ask about:
van commercial-vehicle licensing, roadside work permissions, municipal business licences per governorate, and import or
authorized-distributor rules for tires and batteries. These are listed as questions, not as known requirements.

## Exit criteria
- [ ] Counsel engaged (named firm, scope letter) → project-manager
- [ ] Counsel memo per REG row, with status `Confirmed` or `Not applicable`
- [ ] Any new body counsel names is added as a REG row
- [ ] Phase 1 obligations turned into requirements (`NFR-`/`FR-`) with owners
