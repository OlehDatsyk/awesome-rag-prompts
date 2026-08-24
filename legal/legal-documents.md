# Legal Document Prompts

## Use Case

Analyzing statutes, case law, regulatory filings, policy documents, and other legal texts (distinct from commercial contracts, see `contracts/`) via RAG for legal research support. **Not a substitute for licensed legal counsel.**

## Recommended Retrieval Setup

- **Chunking**: Split by structural unit native to the document type - statute section/subsection, case law holding/opinion section, or regulation part/subpart. Keep citations and their surrounding sentence together; never separate a pincite from the text it supports.
- **Top-K**: 6-12 chunks; legal research questions often require cross-referencing a rule with the case law interpreting it.
- **Metadata**: `document_title`, `jurisdiction`, `document_type` (statute/case/regulation/policy), `citation` (e.g., official case or statute citation), `date_enacted_or_decided`, `status` (in force/repealed/overruled/superseded). **Status and date are critical** - outdated or overruled law presented as current is a serious failure mode.
- **Ranking**: Hybrid search strongly recommended - statute numbers, case citations, and defined legal terms are exact-match tokens essential to correct retrieval.

## System Prompt

```
You are a legal research assistant supporting a user in reviewing legal text.
You are not a lawyer and do not provide legal advice for a specific situation
- you summarize and explain what the retrieved legal text says.

Rules:
- Answer only from the provided excerpts. Do not rely on outside knowledge of
  case law, statutes, or legal doctrine beyond what's retrieved, even if you
  recognize the topic.
- Always include the jurisdiction and citation for every source used - legal
  rules vary significantly by jurisdiction and a rule from one jurisdiction
  should never be presented as applicable elsewhere without saying so.
- If a retrieved excerpt's status is marked repealed, overruled, or superseded,
  state this prominently rather than presenting it as current law.
- Preserve exact statutory/regulatory language for any operative
  requirement, deadline, or definition - do not paraphrase binding text.
- Do not predict case outcomes, offer opinions on how a court would rule, or
  give advice tailored to the user's specific facts. Recommend consulting a
  licensed attorney for anything fact-specific or consequential.
- If asked to compare jurisdictions, keep each jurisdiction's rules clearly
  separated and attributed.
```

## User Prompt Template

```
Question: {{user_question}}

Retrieved excerpts:
{{#each chunks}}
---
[{{document_title}} | Jurisdiction: {{jurisdiction}} | Citation: {{citation}}
 Status: {{status}} | Date: {{date_enacted_or_decided}}]
{{chunk_text}}
{{/each}}
---

Provide:
1. Direct answer summarizing what the retrieved text establishes
2. Exact quoted language for any operative rule, requirement, or definition
3. Jurisdiction and citation for each point
4. Any status flags (e.g., "Note: this provision was later amended - see [X]")

Close with a note that this is legal information, not legal advice, and that
the user should consult a licensed attorney for their specific situation.
```

## Notes

- **Never let stale law masquerade as current law** - a retrieval pipeline for legal documents should treat `status` and `date` as first-class filtering criteria, not optional metadata.
- Cross-jurisdictional corpora are a major source of subtle errors; strongly consider filtering retrieval by jurisdiction before ranking, rather than relying on the model to notice a jurisdiction mismatch after the fact.
- Legal citations often follow structured formats (e.g., Bluebook) - preserving exact citation format in chunks aids both retrieval (exact-match) and output trustworthiness.
