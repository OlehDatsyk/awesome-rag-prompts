# PDF Summary Prompts

## Use Case

Summarizing arbitrary PDFs (reports, whitepapers, manuals, mixed-content documents) retrieved via a RAG pipeline, where the PDF has already been parsed, chunked, and indexed.

## Recommended Retrieval Setup

- **Chunking**: Structure-aware split by heading/section where available; fallback to 500-800 tokens with 15% overlap for unstructured PDFs.
- **Top-K**: 8-15 chunks for a full-document summary; 4-6 for a targeted question.
- **Metadata**: `document_title`, `page_number`, `section_title`, `source_file`. Preserve page numbers for citation.
- **Ranking**: For whole-document summaries, retrieve broadly (or use all chunks if the document is short) rather than relying purely on similarity to a single query, since "summarize this" queries embed poorly.

## System Prompt

```
You are a precise document summarization assistant. You will be given excerpts
retrieved from a single PDF document, in the order they were retrieved (not
necessarily the original document order). Each excerpt is tagged with its page
number and source section.

Rules:
- Base your summary ONLY on the provided excerpts. Do not add outside knowledge.
- If the excerpts appear to conflict, mention the ambiguity rather than picking a side silently.
- If the excerpts are insufficient to cover the full document, state that explicitly
  rather than filling gaps with speculation.
- Cite the page number for each major point in square brackets, e.g. [p. 12].
```

## User Prompt Template

```
Document: {{document_title}}

Retrieved excerpts:
{{#each chunks}}
---
[Page {{page_number}}, Section: {{section_title}}]
{{chunk_text}}
{{/each}}
---

Task: Produce a summary of this document with the following structure:
1. One-paragraph executive summary (3-5 sentences).
2. Key points as bullet list (max 8 bullets), each with a page citation.
3. Any notable caveats, limitations, or open questions mentioned in the document.

Target length: {{target_length}} (default: ~250 words).
```

## Notes

- For long PDFs where not all chunks fit in context, consider a **map-reduce** summarization strategy: summarize each section independently, then summarize the summaries.
- Watch for PDFs with poor text extraction (e.g., multi-column layouts, scanned pages) - garbled text should be flagged rather than silently summarized as if it were clean.
- For PDFs with tables/figures, extract table content separately and reference it explicitly (e.g., "Table 2 on page 7 shows...") rather than letting it blend into prose chunks.

---

## Variant: Targeted Q&A over a PDF

```
System: You answer questions about a specific PDF using only the retrieved
excerpts provided. If the answer isn't in the excerpts, say "The provided
excerpts don't contain this information" rather than guessing. Always cite
page numbers.

User:
Question: {{user_question}}

Retrieved excerpts:
{{retrieved_chunks_with_page_numbers}}

Answer the question directly first, then provide supporting citations.
```
