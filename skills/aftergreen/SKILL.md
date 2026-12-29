---
name: aftergreen
description: Check supplied CI results for missing required jobs or successful jobs tied to the wrong commit. Use only when a paid external review is authorized.
---

# AfterGreen CI evidence review

Use when a change has green checks but a required job may have run against an older commit. Check that the buyer authorizes sending the metadata and purchasing a single verdict.

## Check freshness and budget before requesting a verdict

Read evaluator_revision from GET https://aftergreen-evidence-verdict.gul-59e.workers.dev/health. Reuse only an original receipted verdict with the same nonempty revision, byte-identical inputs including policy, and explicit freshness and reuse eligibility. Keep unversioned results historical. Check the 402 challenge metadata for evaluator_revision and input_sha256 against health and the exact UTF-8 bytes. Stop on mismatch. Never assume an automatic refund or retry a stale payment.

## Optional single-run check

If the release requires a specific CI run, supply policy.required_run with repository, workflow, ref, run_id, run_attempt and head_sha. For each required job use origin with the same first five fields. Identifiers are strings, including positive decimal run and attempt numbers. Use a trusted target independent of job rows. A different attempt or run triggers review even with matching commits. Missing origin fields prevent a pass. Caller-supplied declarations cannot independently prove origin. Older gateway schemas may omit these fields. Never remove them silently to retry.

For example, if A has an unversioned saved verdict and B has new evidence, checking both costs 100,000 micro-USDC on Tempo before fees. With a 50,000 cap, stop before paying for either if both must be current. Check B alone only if that narrower scope is authorized and the charge plus all fees fits the cap. Leave A marked historical. Never switch payment methods to bypass a budget.

## Request one verdict

1. Read https://aftergreen-evidence-verdict.gul-59e.workers.dev/openapi.json and construct the policy and case from actual supplied evidence. Never include code, customer data, credentials or secrets. Stop if the payload exceeds 64 KiB.
2. POST JSON to https://aftergreen-evidence-verdict.gul-59e.workers.dev/v1/evidence-verdict without credentials. Expect HTTP 402. Verify the origin, payload binding, payee and price with an authorized MPP client.
3. Choose one authorized charge for one verdict. Tempo mainnet 4217 costs 0.05 USDC (50000 base units, token 0x20c000000000000000000000b9537d11c60e8b50). Stripe MPP costs 0.50 USD (50 cents via SPT). Stop on any discrepancy. Retry the identical body once with the selected MPP credential. Never pay again on an ambiguous response.
4. Require a successful response, Payment-Receipt and advisory JSON. Report missing evidence or mismatches. Escalate REVIEW_REQUIRED or INSUFFICIENT_EVIDENCE. PASS_CANDIDATE is advisory. The service evaluates supplied metadata only. It cannot run CI, provide independent attestation or authorize a merge.
