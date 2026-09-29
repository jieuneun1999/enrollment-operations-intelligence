# Architecture

## Operating flow

The platform models four connected operations capabilities:

1. **Lead data quality** — normalize source fields, detect duplicates and conflicting values, and attach explicit quality flags before records move downstream.
2. **Funnel intelligence and recovery** — derive stage movement from timestamped events, identify stalled records against a stated service window, and prioritize advisor follow-up.
3. **Guarded qualification** — evaluate explicit requirements deterministically, constrain any language-model assistance to a structured explanation, and route uncertain or conflicting cases to human review.
4. **Executive operations reporting** — validate period metrics, calculate aggregates deterministically, produce a concise narrative, and stop or alert on malformed inputs before publishing a report.

## Data boundaries

Synthetic CSV and JSONL fixtures are the only data examples shipped here. Workflow exports retain integration node shapes for portfolio review, but private account references and credential objects have been removed. Drive, Sheets, and Slack values are inert placeholders that must be configured in an operator-owned n8n instance.

## Decision ownership

Data normalization, deduplication, metric calculations, eligibility rules, and routing are deterministic. Language-model output is limited to explanatory text and is not the system of record for eligibility, enrollment, or recovery priority. Ambiguous, missing, or conflicting data routes to a human-owned review state.

## Failure behavior

Input validation precedes downstream writes or messages. Invalid records and malformed metrics should stop before reporting or external delivery. Retriable external operations should use stable business keys and idempotent update patterns; operators should read back the target state after a write. These exports are inactive templates and require target-specific integration review before execution.
