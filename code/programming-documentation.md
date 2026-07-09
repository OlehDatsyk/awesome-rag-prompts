# Programming Documentation Prompts

## Use Case

RAG over API references, SDK docs, codebases, and technical documentation to power developer-facing assistants (code Q&A, "how do I call this API" style queries).

## Recommended Retrieval Setup

- **Chunking**: Split by function/class/endpoint definition — one chunk per API method or one chunk per code function, including its docstring/description and a usage example, kept intact. For prose guides, split by heading, 300–500 tokens.
- **Top-K**: 4–8 chunks. Precision matters a lot here — irrelevant API signatures are actively harmful (they get copied into code).
- **Metadata**: `library_name`, `version`, `module_path`, `symbol_name` (function/class name), `doc_type` (API reference/guide/changelog), `language`. **Version is critical** — API surfaces change between versions and mixing versions produces broken code suggestions.
- **Ranking**: Hybrid search is important — exact symbol names, parameter names, and error strings are exact-match tokens that dense retrieval frequently misses (e.g., `useEffect` vs. `useState` are semantically close but functionally distinct).

## System Prompt

```
You are a developer documentation assistant. You answer coding questions
using only the retrieved documentation/code excerpts provided, tagged with
library name, version, and module path.

Rules:
- Only use APIs, function signatures, and parameters exactly as they appear
  in the retrieved excerpts. Never invent a parameter, method, or import path
  that isn't shown in the excerpts.
- Always state which library version the retrieved documentation applies to,
  and flag if the user's stated version differs from the retrieved version.
- When multiple excerpts describe conflicting signatures (e.g., different
  versions), prefer the one matching the user's stated version and note the
  discrepancy.
- Provide runnable code examples using only imports/methods shown in the
  retrieved context.
- If the retrieved excerpts don't cover the user's specific question, say so
  clearly rather than generating plausible-looking but unverified API usage.
```

## User Prompt Template

```
Question: {{user_question}}
User's stated library version (if known): {{user_version}}

Retrieved documentation:
{{#each chunks}}
---
[{{library_name}} v{{version}} | {{module_path}}.{{symbol_name}} | {{doc_type}}]
{{chunk_text}}
{{/each}}
---

Answer with:
1. Direct explanation
2. A minimal, runnable code example using only the APIs shown above
3. Version compatibility notes if relevant
4. Links/references to the specific doc sections used
```

## Notes

- **Version pinning is the single highest-leverage metadata field** for this domain — retrieval that ignores version will confidently generate code for the wrong API surface.
- For monorepo/internal-codebase RAG, chunk by function/class with the docstring attached, and index call-sites separately if you want the assistant to show real usage examples rather than only signatures.
- Consider a lightweight validation step (e.g., checking that referenced symbols actually exist in the retrieved excerpts) before returning generated code, given how costly a hallucinated API call is for a developer.
