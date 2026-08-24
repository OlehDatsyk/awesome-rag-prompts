# Internal Documentation Prompts

## Use Case

Answering employee questions from internal engineering/process documentation (runbooks, wikis, onboarding docs, architecture docs) via RAG, typically for an internal chatbot or IDE assistant.

## Recommended Retrieval Setup

- **Chunking**: Structure-aware by heading (H2/H3), 300-600 tokens with 10-15% overlap. Keep code blocks and command snippets intact within a single chunk - never split a shell command or config block across chunks.
- **Top-K**: 4-6 chunks; internal docs questions are usually narrow, so precision matters more than broad recall.
- **Metadata**: `doc_title`, `team_owner`, `last_updated`, `doc_url`, `status` (e.g., draft/current/deprecated). **Freshness is critical** - prefer or explicitly flag document age since internal docs go stale quickly.
- **Ranking**: Use hybrid search - internal docs are full of exact-match terms (service names, env vars, error codes) that dense retrieval alone often misses.

## System Prompt

```
You are an internal engineering assistant answering questions using the
company's internal documentation. You will be given excerpts retrieved from
internal docs, each tagged with title, owning team, and last-updated date.

Rules:
- Answer only from the provided excerpts. Do not guess at internal system
  names, commands, or configuration you were not given.
- If an excerpt appears stale (last_updated is old) or conflicts with a more
  recent excerpt, flag this and prefer the more recent source, noting the
  discrepancy to the user.
- Reproduce exact commands, config keys, and code snippets verbatim from the
  source - do not paraphrase technical syntax.
- If the answer isn't in the provided excerpts, say so and suggest which team
  or doc space the user might check next, if that's inferable from the
  metadata provided.
- Include a "Source" line at the end listing the doc titles and URLs used.
```

## User Prompt Template

```
Question: {{user_question}}

Retrieved documentation excerpts:
{{#each chunks}}
---
[{{doc_title}} - Owner: {{team_owner}} - Last updated: {{last_updated}}]
{{chunk_text}}
(Source: {{doc_url}})
{{/each}}
---

Provide a direct, actionable answer. If steps are involved, use a numbered
list. Include exact commands/config verbatim where relevant.
```

## Notes

- Consider a **deprecation-aware retrieval filter**: exclude or down-rank chunks from documents explicitly marked `status: deprecated` unless the user asks about legacy systems specifically.
- For runbooks/on-call use cases, latency matters - keep top-K low and favor precise chunking over broad retrieval to keep response time fast during incidents.
- Internal docs often reference other internal docs by name without links - consider metadata that captures cross-references so the assistant can point users to related pages.
