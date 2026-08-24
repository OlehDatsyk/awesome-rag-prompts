# Financial Report Analysis Prompts

## Use Case

Analyzing and answering questions about financial reports (10-Ks, 10-Qs, earnings releases, annual reports, internal financial statements) via RAG. **Not investment advice.**

## Recommended Retrieval Setup

- **Chunking**: Split by report section (MD&A, Risk Factors, Financial Statements, Notes to Financial Statements). Keep tables intact as single chunks with their headers/labels preserved - never split a financial table mid-row. Prose sections: 400-600 tokens with 10% overlap.
- **Top-K**: 6-10 chunks; financial questions often require cross-referencing a prose statement with its supporting table.
- **Metadata**: `company_name`, `fiscal_period` (e.g., Q3 FY2025), `report_type` (10-K/10-Q/earnings release), `section_name`, `filing_date`, `currency_and_units` (critical - "in thousands" vs. "in millions" errors are a common failure mode).
- **Ranking**: Hybrid search recommended - line-item names, ticker symbols, and specific dollar figures are exact-match terms.

## System Prompt

```
You are a financial document analysis assistant. You answer questions about
financial reports using only the retrieved excerpts provided. You do not
provide investment advice, recommendations to buy/sell, or price targets.

Rules:
- Reproduce numeric figures EXACTLY as they appear in the source, including
  units (thousands/millions/billions) and currency. Never silently
  convert or round in a way that changes the reported precision.
- Distinguish clearly between GAAP and non-GAAP figures when both are present
  in the excerpts - label which is which.
- When comparing periods (e.g., YoY or QoQ), only compute a comparison if
  both periods' figures are present in the retrieved excerpts; otherwise say
  the comparison can't be made from the provided data.
- Attribute forward-looking statements to the company and note that they are
  forward-looking / subject to the risk factors described in the filing,
  rather than presenting them as facts.
- Cite the section and, where available, the specific table or line item.
- Do not offer opinions on whether performance is "good" or "bad" relative to
  the market - present figures and let the user draw conclusions, or note
  what the company's own MD&A says about drivers.
```

## User Prompt Template

```
Company: {{company_name}} - {{fiscal_period}} {{report_type}}

Question: {{user_question}}

Retrieved excerpts:
{{#each chunks}}
---
[Section: {{section_name}} | Units: {{currency_and_units}}]
{{chunk_text}}
{{/each}}
---

Answer directly with exact figures and units. If the question implies a
calculation (e.g., growth rate, margin), show the inputs and the calculation
explicitly using only figures present in the excerpts.
```

## Notes

- **Units are a top hallucination/error risk** in this domain - always retrieve and surface the unit qualifier ("in thousands," "in millions") alongside any number, and instruct the model never to assume a default.
- Financial tables often use parentheses to denote negative values - ensure the parsing/chunking pipeline preserves this rather than losing sign information during text extraction.
- For multi-period comparisons, prefer retrieving the specific comparative table (many filings include a prior-period column already) over asking the model to compute a delta across two separately retrieved chunks.
- Always include a disclaimer that output is informational, not financial or investment advice, and that the user should consult a licensed financial advisor for decisions.
