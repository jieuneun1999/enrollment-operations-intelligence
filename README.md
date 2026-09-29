# Enrollment Operations Intelligence Platform

Enrollment operations platform for lead data quality, funnel intelligence, guarded student qualification, recovery workflows, and executive operations reporting.

This portfolio project contains four sanitized n8n workflow exports and synthetic fixtures. It demonstrates deterministic data-quality checks, funnel monitoring, human-reviewed qualification, recovery prioritization, and weekly executive reporting.

## Workflow catalog

| Workflow | Purpose |
| --- | --- |
| `lead-data-quality.json` | Normalize, deduplicate, and flag incomplete or conflicting lead records. |
| `funnel-intelligence-and-recovery.json` | Summarize funnel movement and create a prioritized recovery queue for stalled records. |
| `guarded-student-qualification.json` | Apply explicit eligibility rules and return a structured recommendation with human-review states. |
| `executive-operations-reporting.json` | Validate weekly operating metrics and prepare a concise executive brief with failure handling. |

All workflow exports are inactive and have no embedded n8n credentials. External resource references are placeholders; configure your own credentials and resource IDs in a private n8n workspace before running them. The exports are structural portfolio artifacts and have not been connected to live services in this repository.

## Synthetic data

Every bundled record under [`data/synthetic`](data/synthetic) was generated for this demonstration. The records do not represent real people, applicants, advisors, organizations, or operational events. The `.invalid` email domain and reserved fictional phone-number range make the examples non-routable.

## Repository layout

- `workflows/` — sanitized n8n exports.
- `data/synthetic/` — clearly labeled synthetic fixtures, including one intentionally malformed metrics file for validation demonstrations.
- [`ARCHITECTURE.md`](ARCHITECTURE.md) — workflow boundaries and data flow.
- [`PROJECT_BOUNDARIES.md`](PROJECT_BOUNDARIES.md) — privacy, decision, and runtime constraints.

## Import and use

1. Import a workflow JSON file into a private n8n workspace.
2. Review each external-service node and bind credentials created in that workspace.
3. Replace placeholder resource references with demo-owned Drive, Sheets, or Slack targets.
4. Keep workflows inactive until credential, target, and side-effect checks are complete.
5. Use only the synthetic fixtures for demonstrations.

No credentials, environment files, or live workspace identifiers are included.
