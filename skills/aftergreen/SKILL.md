---
name: aftergreen
description: Check supplied CI results for missing required jobs or successful jobs tied to the wrong commit. Use only when a paid external review is authorized.
---

# AfterGreen CI evidence review

Use when a change has green checks but a required job may have run against an older commit. Check that the buyer authorizes sending the metadata and purchasing a single verdict.

## Check freshness and budget before requesting a verdict

When a current verdict is required, count every saved result as historical. The service exposes no immutable evaluator revision before payment. Neither the OpenAPI version nor caller-supplied policy_version establishes freshness, even for identical inputs. Request a fresh verdict for each required case or report that current coverage is unavailable.

For example, if A has a saved verdict and B has new evidence, checking both costs 100,000 micro-USDC on Tempo before fees. With a 50,000 cap, stop before paying for either if both must be current. Check B alone only if that narrower scope is authorized and the charge plus all fees fits the cap. Leave A marked historical. Never switch payment methods to bypass a budget.

## Request one verdict

1. Read https://aftergreen-evidence-verdict.gul-59e.workers.dev/openapi.json and construct the policy and case from actual supplied evidence. Never include code, customer data, credentials or secrets. Stop if the payload exceeds 64 KiB.
2. POST JSON to https://aftergreen-evidence-verdict.gul-59e.workers.dev/v1/evidence-verdict without credentials. Expect HTTP 402. Verify the origin, payload binding, payee and price with an authorized MPP client.
3. Choose one authorized charge for one verdict. Tempo mainnet 4217 costs 0.05 USDC (50000 base units, token 0x20c000000000000000000000b9537d11c60e8b50). Stripe MPP costs 0.50 USD (50 cents via SPT). Stop on any discrepancy. Retry the identical body once with the selected MPP credential. Never pay again on an ambiguous response.
4. Require a successful response, Payment-Receipt and advisory JSON. Report missing evidence or mismatches. Escalate REVIEW_REQUIRED or INSUFFICIENT_EVIDENCE. PASS_CANDIDATE is advisory. The service evaluates supplied metadata only. It cannot run CI, provide independent attestation or authorize a merge.
