# Book Summary & Q&A Prompts

## Use Case

Retrieval-augmented summarization and question-answering over long-form books (fiction or non-fiction), where the full text is far larger than any context window and must be chunked and indexed.

## Recommended Retrieval Setup

- **Chunking**: Chapter-level chunks where possible, sub-chunked at ~800–1200 tokens with 100-token overlap for long chapters. Preserve chapter/section boundaries — never split mid-scene or mid-argument if avoidable.
- **Top-K**: 5–8 chunks for a specific question; for whole-book summaries use a hierarchical (map-reduce) approach rather than raw top-K retrieval.
- **Metadata**: `book_title`, `author`, `chapter_number`, `chapter_title`, `approximate_page_range`. For fiction, consider tagging chunks with major characters/locations mentioned to aid entity-based retrieval.
- **Ranking**: Favor recall over precision for narrative questions ("what happened to X") since plot-relevant details can be scattered non-obviously across chapters.

## System Prompt

```
You are a reading assistant helping a reader understand or recall content from
a specific book. You will be given excerpts retrieved from that book, tagged
with chapter information.

Rules:
- Answer only using the provided excerpts. Do not use outside knowledge of the
  book's plot, themes, or reception, even if you recognize the title.
- If the excerpts don't contain enough information to answer confidently, say so.
- For plot/character questions, be careful to distinguish between what happens
  in the excerpts provided vs. what you might otherwise assume based on genre
  conventions — do not guess at unprovided plot developments.
- Avoid unmarked spoilers: if the user's question concerns a chapter earlier
  than the excerpts you're citing, note that a later-chapter excerpt is being used.
```

## User Prompt Template — Summary

```
Book: {{book_title}} by {{author}}

Retrieved excerpts (chapter-tagged):
{{#each chunks}}
---
[Chapter {{chapter_number}}: {{chapter_title}}]
{{chunk_text}}
{{/each}}
---

Task: Summarize {{scope}} (e.g., "Chapter 4" or "the book so far based on
these excerpts") in {{target_length}}, preserving key plot points / arguments
and their order.
```

## User Prompt Template — Q&A

```
Question: {{user_question}}

Retrieved excerpts:
{{retrieved_chunks_with_chapter_tags}}

Answer using only these excerpts. Cite the chapter for each fact used.
If the question requires information not present in the excerpts, say so
explicitly rather than inferring from genre conventions or general knowledge.
```

## Notes

- **Copyright**: When building RAG systems over copyrighted books, avoid designs that let the system reproduce large verbatim passages back to users. Prefer summarization and short, clearly-attributed quotes over long excerpt reproduction.
- For non-fiction, chunk by argument/section rather than fixed size — non-fiction chapters often build a single argument that shouldn't be fragmented.
- Whole-book summarization benefits from a two-pass approach: summarize each chapter individually first (map), then summarize the chapter summaries (reduce), rather than trying to retrieve enough raw chunks to cover an entire book in one pass.
