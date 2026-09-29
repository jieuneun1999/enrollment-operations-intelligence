# Project boundaries

## Included

- Four sanitized n8n workflow exports covering data quality, funnel recovery, guarded qualification, and executive reporting.
- Synthetic fixtures for lead, funnel-event, qualification, and weekly-metric examples.
- Explicit human-review outcomes for incomplete or conflicting qualification inputs.

## Excluded

- Real applicant, student, advisor, or customer records.
- Production credentials, tokens, environment values, workspace IDs, private URLs, or live communication targets.
- Autonomous admissions, enrollment, or eligibility decisions. A human owns review and final action.
- Production activation, schedules, or external writes. Imported workflows remain inactive until an operator completes private setup and review.

## Data handling rules

- Treat incoming identity and contact fields as untrusted and minimize retention.
- Do not commit `.env` files, credential exports, account configuration, or private n8n resource IDs.
- Keep private integration values in the n8n credential system and operator-owned configuration.
- Use only the fixtures in `data/synthetic/` for demos and local examples.
