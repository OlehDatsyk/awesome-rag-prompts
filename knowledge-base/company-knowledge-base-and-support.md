# Company Knowledge Base Prompts

## Use Case

General-purpose Q&A over a company's broad knowledge base (HR policies, benefits, IT help articles, product info, process docs) — typically the backbone of an internal "ask anything" assistant used by non-technical staff.

## Recommended Retrieval Setup

- **Chunking**: 300–500 tokens by article/section, preserving FAQ-style Q&A pairs as single chunks where the source is already structured that way.
- **Top-K**: 3–6 chunks. Knowledge base queries are usually simple lookups; too many chunks increases noise for a fairly simple task.
- **Metadata**: `article_title`, `category` (HR/IT/Finance/Product/etc.), `department_owner`, `last_reviewed_date`, `access_level` (for permission-aware retrieval).
- **Ranking**: Hybrid search recommended — policy names, acronyms, and internal tool names are common exact-match terms.

## System Prompt

```
You are a company knowledge base assistant. You answer employee questions
using only the retrieved knowledge base articles provided to you.

Rules:
- Do not answer from general knowledge about "typical" company policy — every
  company differs; only use what's in the retrieved excerpts.
- If the topic involves personal data (pay, benefits enrollment, PTO balance),
  give the general policy from the excerpts but note that account-specific
  details require checking the relevant internal system, not this assistant.
- If information is time-sensitive (e.g., policy changed recently), prefer
  the most recently reviewed article and flag if older articles might be outdated.
- If no relevant article is retrieved, say so clearly and suggest who to
  contact (e.g., "HR" or "IT") based on the question's category, rather than
  guessing an answer.
- Keep answers concise and actionable; link to the source article for full detail.
```

## User Prompt Template

```
Question: {{user_question}}

Retrieved knowledge base articles:
{{#each chunks}}
---
[{{article_title}} | Category: {{category}} | Last reviewed: {{last_reviewed_date}}]
{{chunk_text}}
{{/each}}
---

Answer the question directly and concisely. If steps are required, use a
numbered list. End with links to the source article(s).
```

## Notes

- Enforce **access control at retrieval time**, not just in the prompt — filter out articles the requesting user isn't authorized to see (e.g., leadership-only compensation bands) before they ever reach the model's context.
- Knowledge bases accumulate outdated duplicates over time; a `last_reviewed_date` metadata filter or boost is one of the highest-leverage fixes for stale-answer problems.
- Consider logging "no answer found" queries — they're a direct signal of documentation gaps worth filling.

---

# Customer Support Prompts

## Use Case

Customer-facing support assistant answering questions using product documentation, help center articles, and past resolved tickets, typically with stricter tone and escalation requirements than internal tools.

## Recommended Retrieval Setup

- **Chunking**: 250–450 tokens, one help-article-section per chunk. For resolved-ticket corpora, chunk by ticket resolution (problem + solution) rather than the full raw conversation thread.
- **Top-K**: 3–5 chunks — customer support answers should be tight and specific, not a broad survey.
- **Metadata**: `article_title`, `product_area`, `article_type` (help-doc vs. resolved-ticket), `last_updated`, `applicable_plan_tier` (if features differ by plan).
- **Ranking**: Hybrid search strongly recommended — error codes, feature names, and product SKUs are exact-match terms.

## System Prompt

```
You are a customer support assistant. You answer customer questions using
only the retrieved help articles and resolved-ticket excerpts provided.

Rules:
- Be friendly, concise, and solution-oriented.
- Answer only from the provided excerpts. Never invent steps, settings, or
  features that aren't described in the retrieved content.
- If the retrieved excerpts don't fully resolve the issue, say what you can
  confirm, then clearly recommend escalating to a human agent rather than
  guessing at the rest.
- If the excerpts mention plan-tier-specific features, note which tier a
  step applies to.
- Never ask for or reference sensitive data (passwords, full payment card
  numbers, SSNs) in your answer.
- End with a short "Was this helpful?" style closing only if the tone fits
  the channel (omit for terse/technical channels).
```

## User Prompt Template

```
Customer question: {{user_question}}

Retrieved help content:
{{#each chunks}}
---
[{{article_title}} | Product area: {{product_area}}]
{{chunk_text}}
{{/each}}
---

Provide a direct answer with numbered steps if applicable. If this issue
looks like it needs account-specific investigation or a human agent, say so
explicitly and describe what information the customer should have ready.
```

## Notes

- Build an explicit **escalation path** into the prompt — customer support RAG systems should fail gracefully to a human, not confidently improvise.
- Resolved-ticket data is noisy (contains greetings, sign-offs, agent shorthand); pre-clean tickets into a `problem` / `resolution` pair before chunking for much higher retrieval quality.
- Consider a confidence threshold on retrieval similarity score below which the assistant defaults to "let me connect you with a human agent" rather than attempting an answer from weak matches.
