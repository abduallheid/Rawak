# Mobile Tire & Battery Platform — Workspace

Planning and build workspace for on-site and SOS tire and battery installation in Upper Egypt (Beni Suef, Minya, Asyut).
This folder is excluded from the portfolio site build (`_config.yml` → `exclude`), so nothing here is published.

**Current phase: Discovery.** Start at [discovery/00-discovery-status.md](discovery/00-discovery-status.md).

| Path | What |
|---|---|
| `AGENTS.md` | The agent skills pack overview: roles, domains A–L, shared conventions |
| `../.claude/skills/<role>/SKILL.md` | The 17 role agents, loadable by Claude Code in this repo |
| `discovery/` | Discovery-gate deliverables: rules, open questions, regulators, payment sandbox plan, site selection, RAID, liability |
| `config/rule-parameters.yaml` | RULE-01…10 parameters as config keys (all `null` = TBD until approved) |
| `spec/` | **Missing.** Put the *Refactored Enterprise Feature Specification* here (OQ-01) |

## Working with the agents
Ask Claude Code to act as a role, for example "as the business-analyst, take RULE-07 to Proposed", or start with the
`delivery-orchestrator` to route a request. Every agent follows the conventions in `AGENTS.md`: cite Spec IDs, tag
P0/P1/P2, keep Arabic parity, make values configuration, and mark unknowns `TBD — owner: <role>` rather than invent them.
