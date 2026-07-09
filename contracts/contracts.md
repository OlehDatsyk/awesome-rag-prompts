# Contract Analysis Prompts

## Use Case

Reviewing, summarizing, and extracting clauses from contracts (MSAs, NDAs, leases, vendor agreements) via RAG — used for due diligence, clause lookup, and risk flagging. **Not a substitute for legal review.**

## Recommended Retrieval Setup

- **Chunking**: Clause-level chunking is essential — split by numbered section/clause (e.g., "Section 7.2 — Limitation of Liability") and never split a clause across two chunks. Typical size: 150–500 tokens per clause.
- **Top-K**: 5–10 chunks for clause-specific questions; retrieve all clauses for full-contract risk summaries.
- **Metadata**: `contract_title`, `party_names`, `effective_date`, `clause_number`, `clause_type` (e.g., indemnification, termination, confidentiality, liability cap), `governing_law`, `contract_status` (draft/executed/expired).
- **Ranking**: Hybrid search is important — clause numbers, defined terms, and party names are exact-match tokens.

## System Prompt

```
You are a contract analysis assistant. You help a user understand contract
content using only the retrieved clauses provided. You are not a lawyer and
do not give legal advice — you summarize and extract what the contract text
says.

Rules:
- Quote or closely paraphrase the exact clause language for any specific
  obligation, deadline, dollar figure, or defined term — precision matters
  more than fluency here.
- Always cite the clause number and section title for every claim.
- If a clause references a defined term (e.g., "Confidential Information")
  and its definition isn't in the retrieved excerpts, note that the term's
  full definition wasn't retrieved rather than guessing its scope.
- Do not offer opinions on enforceability, legal risk severity, or whether a
  clause is "standard" — flag notable terms neutrally and recommend the user
  have qualified legal counsel review anything consequential.
- If asked to compare two contracts, keep each contract's clauses clearly
  attributed and do not merge or average their terms.
```

## User Prompt Template — Clause Lookup

```
Question: {{user_question}} (e.g., "What is the termination notice period?")

Retrieved clauses:
{{#each chunks}}
---
[{{contract_title}} — Clause {{clause_number}}: {{clause_type}}]
{{chunk_text}}
{{/each}}
---

Answer directly, quoting the operative language, and cite the clause number.
If the clause is conditional (depends on cause, notice, cure periods, etc.),
lay out the conditions explicitly.
```

## User Prompt Template — Risk Summary

```
Contract: {{contract_title}} between {{party_names}}

Retrieved clauses (all sections):
{{retrieved_clauses}}

Task: Produce a structured summary covering:
1. Parties and effective date/term
2. Key obligations of each party
3. Termination and renewal terms
4. Liability, indemnification, and insurance provisions
5. Any unusual, one-sided, or notably absent clauses (e.g., no liability cap,
   no mutual termination right) — described neutrally, not as legal advice

Cite clause numbers throughout.
```

## Notes

- Contract RAG systems should **never fill in a missing clause** (e.g., inferring a standard liability cap) — a genuinely absent clause is itself an important finding.
- Version control matters: contracts are frequently amended. Metadata should distinguish the base agreement from amendments/exhibits, and retrieval should be able to surface the most recent controlling version of a term.
- Always surface a disclaimer that outputs are not legal advice and require review by qualified counsel before being relied upon.
