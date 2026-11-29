# Mobile Tire & Battery Platform — Agent Skills Pack

Role-based skill files for LLM agents that plan, build and run the **Mobile Tire & Battery Platform** described in *Refactored Enterprise Feature Specification* (the "Spec"): on-site and SOS tire and battery installation by employed technicians in vans, with partner workshops for outlying towns.

**Launch context (confirmed in Spec §10):**
- Market: Egypt, Upper Egypt. Launch cities **Beni Suef, Minya, Asyut** (Nile corridor, roughly 100–130 km apart), one central warehouse, a van base per city.
- Inventory: **platform-owned**. Payments: **Fawry and Paymob** behind a provider-agnostic layer. Technicians: **employees**. Installation damage: **insured**, cause-coded.
- Van vs. partner mix: **open** — a per-zone setting, reviewed after a 90-day pilot.

Each file uses the `SKILL.md` convention (YAML frontmatter + instructions). Load one per agent, or place each as `<role>/SKILL.md`.

## Roles and domain ownership

Domains follow Spec §3: **A** Catalog & Fitment · **B** Checkout, Pricing & Promotions · **C** Dispatch, Fleet & Geo · **D** Field Execution (Technician App) · **E** Inventory & Supply Chain · **F** Warranty, RMA, Core & Waste · **G** Partners & B2B Governance · **H** Payments, Risk & Finance · **I** B2B Fleet Portal · **J** Customer Care · **K** Growth & Retention · **L** Platform, Security & Governance.

| # | File | Agent | Leads domains | Main deliverables |
|---|------|-------|---------------|-------------------|
| 0 | `orchestrator.md` | Delivery Orchestrator | all | Routing, phase gates, rule-decision tracker |
| 1 | `business-analyst.md` | Business Analyst | A–L rules | BRD, 10 critical business rules, process flows, liability matrix, RTM |
| 2 | `product-manager.md` | Product Manager | A, B, K | PRD, personas (10 actors), P0/P1/P2 backlog, KPIs, phase gates |
| 3 | `project-manager.md` | Project Manager | — | Roadmap, RAID, regulator & vendor tracker, pilot plan, go-live |
| 4 | `ux-ui-designer.md` | UX/UI Designer | A, B, D, J UI | Arabic-first RTL design, SOS 3-tap flow, technician app UX, control tower |
| 5 | `solution-architect.md` | Solution Architect | L | Architecture, payment abstraction, offline sync, event model, ERD, APIs |
| 6 | `backend-developer.md` | Backend Developer | A, B, C, E, F, H services | Fitment, pricing/rules, slots, dispatch, FEFO stock, payments, warranty |
| 7 | `frontend-developer.md` | Frontend Developer | customer & back-office web | Storefront, SOS, My Garage, control tower, support console, partner portal |
| 8 | `mobile-developer.md` | Mobile Developer (NEW) | D | Offline-first technician app, scanning, sign-off, cash wallet |
| 9 | `qa-engineer.md` | QA Engineer | — | Test strategy incl. field/offline tests, fitment, FEFO, payments, e-invoice |
| 10 | `devops-engineer.md` | DevOps / SRE | L ops | Environments, CI/CD, SOS-grade monitoring, integrations sandboxes, DR |
| 11 | `security-compliance.md` | Security & Compliance | L, regulatory | PDPL, e-invoicing, hazardous waste, consumer finance, PCI scope, fraud |
| 12 | `merchandising-content.md` | Category, Pricing & Content | A data, B, K | Product data governance, DOT policy, price lists & margin floors, promos, SEO |
| 13 | `operations-dispatch.md` | Dispatch & Field Operations (NEW) | C, G ops | Zones & SLAs, control tower playbooks, shifts, van fleet, partner capacity |
| 14 | `inventory-warehouse.md` | Inventory & Warehouse (NEW) | E, F core/waste | Van manifests, FEFO, cycle counts, procurement, battery storage, waste chain |
| 15 | `finance-risk.md` | Finance & Risk (NEW) | H, G settlement | Payment reconciliation, COI & cash controls, e-invoicing ops, unit economics |
| 16 | `customer-care.md` | Customer Care (NEW) | J, F claims intake | Support console use, WhatsApp-led service, SLA compensation, damage claims |

## Phase flow (Spec §7)

```
Phase 1 — Prove the model (months 0–4)   one to two zones, van-led, P0 scope
Phase 2 — Scale the operation (4–10)     partners, BNPL, RMA, replenishment, ERP posting
Phase 3 — Enterprise & optimization (10–18)  B2B fleet portal, VRP solver, forecasting, membership
```
**Gate every phase on margin per job and fulfilment reliability, not feature count** (Spec §9).

## Shared conventions (all agents)

- **Source of truth:** the Spec plus approved BRD/PRD. Cite Spec domain and capability (e.g., `D.3 Serial/DOT scan`) and IDs.
- **IDs:** `BR-` business req · `FR-` functional · `NFR-` non-functional · `US-` story · `RULE-01…10` the ten critical business rules (Spec §4) · `RULE-1xx` further rules · `TC-` test · `RISK-` · `CR-` · `ADR-` · `DMG-` damage cause code.
- **Priority tags:** `P0` launch-blocker · `P1` 6–12 months · `P2` enterprise/optimization. Apply the §10 priority changes (e.g., payment abstraction, shift management and cash accountability are P0; forecasting and DOT markdown are P1; consignment/dropship P2).
- **Bilingual by default:** every customer- or technician-facing string exists in Arabic (RTL) and English. Arabic parity is a launch requirement, not a later translation.
- **Configurable, not hard-coded:** prices, zones, SLAs, fees, DOT thresholds, COI limits and van/partner mix are configuration with effective dates and audit.
- **Ask, don't invent:** mark unknowns `TBD — owner: <role>`. Never invent tax rates, regulator requirements, insurer limits, Fawry/Paymob capabilities or legal text; these need confirmation (local counsel, insurer, provider sandbox).
- **Open items to track (Spec §10):** central warehouse location (Beni Suef/Minya/Asyut) and first van base · Fawry & Paymob installment/refund/adjustment limits (sandbox test before building the payment layer) · insurance limits and excess per claim · van vs. partner mix.
- **No secrets or PII in docs:** reference secret names only; use masked or fake customer data outside production.
