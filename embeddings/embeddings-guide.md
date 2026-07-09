# Embedding Strategy Guide

Practical guidance for choosing and applying embedding models within a RAG pipeline. Complements the [README's Embeddings overview](../README.md#embeddings).

## Choosing a Model

| Consideration | Guidance |
|---|---|
| Domain | General-purpose models work well for broad content (support docs, general knowledge). Consider domain-tuned or fine-tuned models for legal, medical, or code, where terminology is highly specialized. |
| Query/document asymmetry | If queries are short and documents are long (typical Q&A RAG), use a model/mode designed for asymmetric retrieval rather than a pure sentence-similarity model. |
| Multilingual needs | If your corpus or user base spans languages, use a multilingual embedding model rather than assuming a single-language model will generalize. |
| Max token limit | Confirm the embedding model's max input length is compatible with your chunk size — a chunk larger than the embedding model's limit gets silently truncated in many APIs, quietly degrading retrieval. |
| Cost and latency | Embedding is run at both index time (once per chunk) and query time (once per query) — query-time latency matters most for user-facing systems. |

## Chunk-Level vs. Document-Level Embeddings

- **Chunk-level embeddings** (the standard approach) allow fine-grained retrieval but lose document-level context per chunk.
- **Document-level (or section-summary) embeddings** can help for "which document is relevant" routing, often combined with chunk-level embeddings in a two-stage retrieve-then-drill-down pipeline.
- **Contextualized chunk embeddings**: prepending a short document/section title or summary to each chunk before embedding (sometimes called "contextual retrieval") measurably improves retrieval quality when chunks are short and context-dependent.

## Re-embedding Triggers

Re-embed your corpus when you change any of:

- The embedding model or model version
- Chunk size or overlap
- Chunking strategy (e.g., moving from fixed-size to structure-aware)
- Preprocessing (e.g., fixing broken PDF text extraction)

Treat your embedding pipeline as versioned infrastructure — track which model/config produced which index so a mismatch doesn't silently degrade retrieval quality.

## Common Pitfalls

- Mixing embeddings from two different models in the same vector index (their vector spaces are not comparable).
- Embedding queries with a different model or mode than the one used for indexing documents (breaks asymmetric retrieval models specifically).
- Not normalizing text before embedding (inconsistent whitespace, encoding issues, or leftover HTML/markup can hurt embedding quality).
- Assuming embedding similarity alone determines relevance — always evaluate end-to-end retrieval quality, not just vector similarity scores in isolation.
