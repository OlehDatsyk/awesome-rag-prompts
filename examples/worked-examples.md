# Worked Examples

End-to-end examples showing retrieval configuration + prompt + expected interaction pattern for a few representative use cases. These illustrate how the pieces (chunking, metadata, retrieval, prompt) fit together in practice.

---

## Example 1: Internal Documentation Assistant

**Scenario**: An engineer asks a Slack bot, "How do I roll back a failed deploy on the payments service?"

**Retrieval config**: top-K = 5, hybrid search (dense + BM25), metadata filter `status != deprecated`, boost on `last_updated` recency.

**Retrieved chunks** (illustrative):
```
[Payments Deploy Runbook | Owner: payments-team | Last updated: 2026-05-02]
"To roll back a failed deploy, run `deploy rollback payments --to <last_good_sha>`.
This triggers a blue-green swap and completes in ~3 minutes..."

[Incident Response Guide | Owner: sre-team | Last updated: 2025-11-14]
"For payment-critical services, always page #payments-oncall before rolling
back during business hours..."
```

**Prompt used**: [Internal Documentation prompt](../documentation/internal-documentation.md) system prompt + user template.

**Expected output shape**:
```
To roll back a failed deploy on the payments service:

1. Run: `deploy rollback payments --to <last_good_sha>`
   This triggers a blue-green swap, completing in ~3 minutes.
2. If this is during business hours, page #payments-oncall first, per the
   Incident Response Guide.

Sources: Payments Deploy Runbook (updated 2026-05-02), Incident Response
Guide (updated 2025-11-14)
```

**Why it works**: the exact command is reproduced verbatim (Pattern 2 - grounded with citations), and the cross-cutting incident-response requirement was surfaced only because retrieval pulled from two different documents rather than relying on one.

---

## Example 2: Financial Report Q&A

**Scenario**: An analyst asks, "What was the company's operating margin in Q2 FY2026 vs. the prior year quarter?"

**Retrieval config**: top-K = 8, metadata filter on `fiscal_period` matching both Q2 FY2026 and Q2 FY2025, table chunks prioritized.

**Retrieved chunks** (illustrative):
```
[Section: Financial Statements | Units: in millions USD | Period: Q2 FY2026]
"Operating income: $184.2M ... Revenue: $1,042.6M"

[Section: Financial Statements | Units: in millions USD | Period: Q2 FY2025]
"Operating income: $156.9M ... Revenue: $941.3M"
```

**Prompt used**: [Financial Reports prompt](../financial/financial-reports.md), Pattern 3 (extract-then-answer) for numeric precision.

**Expected output shape**:
```
Step 1 - Extracted figures:
- Q2 FY2026: Operating income $184.2M, Revenue $1,042.6M -> margin 17.7%
- Q2 FY2025: Operating income $156.9M, Revenue $941.3M -> margin 16.7%

Answer: Operating margin was approximately 17.7% in Q2 FY2026, up from
16.7% in Q2 FY2025 (+1.0 percentage point YoY), based on the figures above.
```

**Why it works**: both periods' figures were explicitly retrieved via metadata filtering rather than relying on the model to "remember" a prior-year figure, and the calculation is shown rather than asserted.

---

## Example 3: Contract Clause Lookup

**Scenario**: "What's the liability cap in the Acme Corp MSA?"

**Retrieval config**: top-K = 6, hybrid search, metadata filter `contract_title = "Acme Corp MSA"`, clause-level chunking.

**Retrieved chunks** (illustrative):
```
[Acme Corp MSA - Clause 9.3: Limitation of Liability]
"Except for breaches of Section 6 (Confidentiality), each party's total
liability under this Agreement shall not exceed the fees paid in the
twelve (12) months preceding the claim."
```

**Prompt used**: [Contracts prompt](../contracts/contracts.md).

**Expected output shape**:
```
Per Clause 9.3 (Limitation of Liability): liability is capped at the fees
paid in the 12 months preceding the claim, EXCEPT for breaches of Section 6
(Confidentiality), which are carved out from this cap.

This is contract text, not legal advice - consult counsel to assess how
this cap applies to a specific claim.
```

**Why it works**: the carve-out exception is preserved (a common failure mode is dropping exceptions when paraphrasing a liability cap), and the answer is scoped to a single, correctly filtered contract.

---

## Takeaways Across Examples

- **Metadata filtering did real work** in every example - it wasn't just a nice-to-have, it was what made the retrieved chunks the *right* chunks.
- **Exact reproduction of numbers/commands/clause language** was explicitly instructed, not left to the model's default paraphrasing tendency.
- **Citations back to source** were included in every output, enabling verification.
- **Domain-specific structure (tables, clauses, commands) was preserved during chunking**, which is what made precise extraction possible in the first place - no prompt can recover information that was destroyed during chunking.
