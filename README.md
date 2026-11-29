# SYN-ALAA-001: Synthetic Validation Case

Synthetic validation case for an **AI Email Drafting Assistant**, checked against the live Brief-to-Package Validation API.

- **Case ID:** SYN-ALAA-001
- **Author:** Alaa Al-Bazly
- **Reviewer:** Muhammad Dawood
- **Checkpoint:** Tuesday, 1 December 2026
- **Data:** synthetic only. No real personal or client data is used.

## Files

| File | Purpose |
|---|---|
| `SYN-ALAA-001.json` | The sample brief sent to `/validate` |
| `actual_response.json` | The full response returned by the live API |

## How it was run

1. Woke the service (Render free tier cold-starts) with `GET /health`, which returned `200` and `{"status": "healthy"}`.
2. Reviewed the reference brief with `GET /sample?case_id=VAL-001` to match the expected schema.
3. Sent `SYN-ALAA-001.json` to `POST /validate` via the Swagger UI (`/docs`) with `x-simulate-loss: false`.

Equivalent command:

```bash
curl -X POST 'https://brief-validator-api.onrender.com/validate' \
  -H 'accept: application/json' \
  -H 'x-simulate-loss: false' \
  -H 'Content-Type: application/json' \
  -d @SYN-ALAA-001.json
```

**Run time:** Sun, 29 Nov 2026, 15:32:56 GMT (from the response `date` header).

## Expected vs Actual

| | Expected | Actual |
|---|---|---|
| HTTP status | 200 | 200 |
| validation_status | PASS | PASS |
| score | 100 | 100 |
| Number of checks | 8 | 8 (all `passed: true`) |
| errors | 0 | 0 |
| warnings | 0 | 0 |

Result: **actual matches expected.**

## Checks returned

1. required_fields_presence: passed
2. objectives_not_empty: passed
3. requirements_not_empty: passed
4. deliverables_not_empty: passed
5. requirements_coverage: passed
6. deliverables_coverage: passed
7. project_details_consistency: passed
8. no_information_loss: passed

## Notes

- `budget` and `constraints` are both filled in, so no warnings are raised.
- The first generated `assumptions` entry mentions "knowledge base source files". This text is fixed in the generator and appears to be written for a knowledge-base project, so it does not describe an email drafting assistant. It does not affect any check, but it is worth knowing when reading the generated package.
