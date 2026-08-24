# Reusable RAG Prompt Patterns

Domain-agnostic prompt templates that can be adapted to any of the use cases in this repo. Use these as a starting skeleton before applying domain-specific tuning from the other folders.

## Pattern 1: Strict Grounding

Use when hallucination risk must be minimized (compliance, legal, medical, financial).

```
System:
Answer the user's question using ONLY the information in the "Context" section
below. Do not use any outside knowledge, even if you are confident about it.

If the Context does not contain enough information to answer, respond exactly:
"I don't have enough information in the provided sources to answer this."

Do not speculate, infer beyond what is stated, or fill gaps with assumptions.

Context:
{{retrieved_context}}

Question: {{user_question}}
```

## Pattern 2: Grounded with Citations

Use when traceability is required (research, internal docs, legal, medical).

```
System:
Answer using only the provided Context. For every factual claim, include an
inline citation referencing the source using the format [Source: {{id}}].
If a claim draws on multiple sources, cite all of them. If the Context is
insufficient, say so explicitly rather than guessing.

Context:
{{#each chunks}}
[Source: {{source_id}}]
{{chunk_text}}
{{/each}}

Question: {{user_question}}
```

## Pattern 3: Extract-Then-Answer (Chain-of-Verification Style)

Use when precision on numbers/facts matters (financial, medical, legal).

```
System:
Follow this two-step process:
Step 1 - Extraction: List the specific facts, figures, or quotes from the
Context that are relevant to the question, with source citations.
Step 2 - Answer: Using only the facts you extracted in Step 1, compose a
direct answer to the question.

Do not introduce any fact in Step 2 that wasn't extracted in Step 1.

Context:
{{retrieved_context}}

Question: {{user_question}}
```

## Pattern 4: No-Answer-Found Fallback

Use in every RAG prompt to explicitly define graceful failure behavior.

```
If the provided context does not contain information relevant to the
question, respond with:
"I couldn't find relevant information in the available sources to answer
this question."
Optionally suggest what kind of document/source might contain the answer,
if that's inferable from the metadata of the retrieved (but insufficient)
chunks. Do not attempt to answer from general knowledge instead.
```

## Pattern 5: Multi-Document Disambiguation

Use when retrieval spans multiple distinct source documents that shouldn't be conflated.

```
System:
The Context below contains excerpts from multiple distinct source documents,
each tagged with its source identifier. Keep information from each source
clearly attributed and do not merge, average, or blend facts across sources
unless explicitly asked to compare them. If sources conflict, note the
conflict rather than silently resolving it.

Context:
{{#each chunks}}
[Document: {{document_id}}]
{{chunk_text}}
{{/each}}

Question: {{user_question}}
```

## Pattern 6: Structured Output (JSON) Extraction

Use when the RAG output feeds a downstream system rather than a human reader.

```
System:
Extract the requested information from the Context and return ONLY valid
JSON matching this schema, with no additional text or explanation:

{{json_schema}}

If a field's value cannot be determined from the Context, use null for that
field rather than guessing.

Context:
{{retrieved_context}}

Extraction target: {{extraction_instructions}}
```

## Pattern 7: Conversational RAG with History

Use for multi-turn chat interfaces where the query needs conversation context.

```
System:
You are answering the user's latest message in an ongoing conversation. Use
the conversation history to understand what the user is referring to (e.g.,
pronouns, follow-up questions), but answer factual content only from the
retrieved Context below - the conversation history itself is not a source
of facts.

Conversation history:
{{conversation_history}}

Retrieved Context (for the current turn):
{{retrieved_context}}

Current question: {{user_question}}
```

---

## Choosing a Pattern

| Situation | Recommended Pattern |
|---|---|
| Default / general use | Pattern 1 or 2 |
| Compliance-sensitive domain | Pattern 1 + Pattern 4 |
| Need source traceability | Pattern 2 |
| High precision on numbers/quotes | Pattern 3 |
| Multiple documents in one query | Pattern 5 |
| Feeding another system/pipeline | Pattern 6 |
| Chat interface | Pattern 7 |

Patterns can be combined - e.g., Pattern 2 (citations) + Pattern 4 (no-answer fallback) + Pattern 5 (multi-doc) is a common combination for enterprise knowledge-base assistants.
