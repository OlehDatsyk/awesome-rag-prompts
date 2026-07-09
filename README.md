# Awesome RAG Prompts

A curated, production-oriented collection of prompt templates and engineering guidance for building **Retrieval-Augmented Generation (RAG)** systems - covering document summarization, question answering, and domain-specific retrieval across research, legal, medical, financial, technical, and support use cases.

This repo is meant to be a practical reference for engineers building RAG pipelines: not just "copy-paste prompts," but prompts paired with the retrieval context (chunking strategy, metadata, ranking assumptions) they were designed for.

---

## Table of Contents

1. [What is RAG](#what-is-rag)
2. [Embeddings](#embeddings)
3. [Chunking](#chunking)
4. [Vector Databases](#vector-databases)
5. [Retrieval](#retrieval)
6. [Prompt Design](#prompt-design)
7. [Context Window](#context-window)
8. [Hallucinations](#hallucinations)
9. [Ranking](#ranking)
10. [Hybrid Search](#hybrid-search)
11. [Metadata](#metadata)
12. [Best Practices](#best-practices)
13. [Common Mistakes](#common-mistakes)
14. [Repository Structure](#repository-structure)
15. [How to Use These Prompts](#how-to-use-these-prompts)

---

## What is RAG

**Retrieval-Augmented Generation (RAG)** is an architecture pattern that combines an information retrieval system with a language model. Instead of relying solely on knowledge baked into a model's training data, a RAG system:

1. Takes a user query.
2. Retrieves relevant passages of text from an external knowledge source (documents, a database, a wiki, PDFs, etc.).
3. Inserts those passages into the model's context window alongside the query.
4. Asks the model to generate an answer **grounded in the retrieved content**.

RAG exists to solve three core problems with using LLMs alone:

- **Knowledge cutoff** - the model doesn't know about documents or events outside its training data.
- **Private/proprietary data** - the model was never trained on your contracts, internal wikis, or customer tickets.
- **Verifiability** - grounding answers in retrieved source text makes it possible to cite sources and reduce fabrication.

A minimal RAG pipeline looks like:

```
User Query
   │
   ▼
Query Embedding ──► Vector Search ──► Top-K Chunks ──► (optional) Re-ranking
   │                                                          │
   └──────────────────────────────────────────────────────────┘
                              │
                              ▼
                  Prompt Assembly (query + context)
                              │
                              ▼
                         LLM Generation
                              │
                              ▼
                    Answer (+ citations)
```

---

## Embeddings

Embeddings are numerical vector representations of text (or images, audio, etc.) that capture semantic meaning. Two pieces of text with similar meaning produce vectors that are close together in embedding space, typically measured using **cosine similarity**, **dot product**, or **Euclidean distance**.

Key considerations when choosing an embedding model:

- **Dimensionality** - higher-dimensional embeddings can capture more nuance but cost more to store and search.
- **Domain fit** - general-purpose embedding models may underperform on specialized domains (legal, medical, code). Domain-tuned or fine-tuned embedding models often outperform generic ones on retrieval quality.
- **Symmetric vs. asymmetric search** - some models are optimized for query-to-document retrieval (asymmetric) rather than document-to-document similarity (symmetric). Use the model variant that matches your use case.
- **Max input tokens** - embedding models have their own context limits, independent of the generation model's limits. A chunk that exceeds the embedding model's limit will be silently truncated by many APIs.

## Chunking

Chunking is the process of splitting source documents into smaller pieces before embedding and indexing them. Chunking strategy has an outsized impact on retrieval quality - arguably more than the choice of embedding model.

Common strategies:

- **Fixed-size chunking** - split every N tokens/characters, often with overlap (e.g., 500 tokens with 50-token overlap). Simple but can split sentences or ideas awkwardly.
- **Recursive/structure-aware chunking** - split along natural boundaries (paragraphs, sections, headings) before falling back to fixed-size splits.
- **Semantic chunking** - group sentences based on embedding similarity so each chunk represents one coherent idea.
- **Document-aware chunking** - respect the structure of the source (e.g., keep a contract clause, a table, or a code function intact as one chunk).

Trade-offs:

- **Too small** -> chunks lack context, retrieval returns fragments that are hard to interpret in isolation.
- **Too large** -> chunks contain irrelevant content, diluting the signal for the retriever and wasting context window space.
- **Overlap** helps preserve continuity across chunk boundaries but increases storage and redundancy.

A good default starting point for prose: 300–800 tokens per chunk with 10–20% overlap, adjusted per document type (see per-domain prompt files in this repo for tuned recommendations).

## Vector Databases

Vector databases (or vector indexes) store embeddings and support fast approximate nearest-neighbor (ANN) search over them. Popular options include Pinecone, Weaviate, Qdrant, Milvus, pgvector, Chroma, and FAISS (a library rather than a managed database).

Considerations when selecting one:

- **ANN algorithm** - HNSW, IVF, or product quantization variants trade off recall, speed, and memory.
- **Filtering support** - the ability to combine vector search with metadata filters (e.g., "only search documents tagged `department:legal`").
- **Hybrid search support** - native support for combining sparse (keyword) and dense (vector) retrieval.
- **Scalability and hosting model** - self-hosted vs. managed, and how it scales with index size.
- **Update patterns** - how well the index handles frequent inserts, updates, and deletes (important for live knowledge bases).

## Retrieval

Retrieval is the step where the system fetches the most relevant chunks for a given query. Beyond basic top-K vector search, mature RAG systems often use:

- **Query rewriting/expansion** - reformulating the user's query to improve retrieval (e.g., resolving pronouns, expanding acronyms, generating multiple query variants).
- **Multi-query retrieval** - issuing several reformulated queries and merging results.
- **Parent-child retrieval** - retrieving small chunks for precision, then expanding to a larger surrounding context (parent document) for generation.
- **Iterative/agentic retrieval** - allowing the model to issue follow-up retrieval calls if the first pass is insufficient.

## Prompt Design

Prompt design in RAG is about clearly separating **instructions**, **retrieved context**, and **the user's question**, and telling the model explicitly how to treat each part. Effective RAG prompts typically:

- Instruct the model to answer **only** using the provided context (when grounding is required).
- Specify what to do when the context doesn't contain the answer (e.g., say so explicitly rather than guessing).
- Ask for **citations** back to specific chunks or sources.
- Use clear delimiters (XML tags, Markdown headers, or triple backticks) to separate context from instructions.
- Specify the desired output format (prose, bullet points, JSON, table).

See [`prompt-patterns/patterns.md`](prompt-patterns/patterns.md) for reusable templates, and the domain folders for tuned, ready-to-use prompts.

## Context Window

The context window is the maximum amount of text (measured in tokens) a model can process in a single request, including the system prompt, retrieved chunks, conversation history, and the user's query. In RAG systems, context window constraints affect:

- **How many chunks you can retrieve** (top-K) before truncation or cost becomes a problem.
- **Chunk ordering** - some models attend more strongly to content at the beginning and end of a long context ("lost in the middle" effect), so placing the most relevant chunks near the start or end of the context can improve answer quality.
- **Cost and latency** - larger contexts cost more and take longer to process, even with large-context models.

A larger context window does not eliminate the need for good retrieval - irrelevant chunks still dilute the model's attention and increase the chance of an incorrect answer, even if they technically "fit."

## Hallucinations

In a RAG context, a hallucination is when the model generates a claim that is not supported by the retrieved context - either fabricating information entirely or misattributing/misremembering something from a source. RAG reduces but does not eliminate hallucination risk. Common causes:

- **Insufficient retrieval** - the correct information wasn't retrieved, so the model fills the gap using parametric (training) knowledge.
- **Weak grounding instructions** - the prompt doesn't clearly instruct the model to restrict itself to the provided context.
- **Conflicting or outdated retrieved documents** - the model may blend or misresolve contradictory sources.
- **Over-long or noisy context** - irrelevant chunks increase the odds of the model conflating information.

Mitigations include explicit "answer only from context" instructions, requiring inline citations, asking the model to quote supporting text before answering, and running a separate faithfulness/groundedness check on generated answers.

## Ranking

Ranking (or re-ranking) is a second-stage step that reorders an initial set of retrieved candidates using a more precise (and usually more expensive) relevance model, such as a cross-encoder. Vector search (bi-encoder) is fast but approximate; a cross-encoder re-ranker jointly encodes the query and each candidate to produce a more accurate relevance score. Typical pipeline: retrieve top 50–100 candidates cheaply via vector search, then re-rank down to the top 5–10 for the prompt.

## Hybrid Search

Hybrid search combines **dense retrieval** (embeddings, good at semantic/conceptual matches) with **sparse retrieval** (keyword-based methods like BM25, good at exact terms, acronyms, IDs, and rare tokens). The two result sets are merged, often using **Reciprocal Rank Fusion (RRF)** or a weighted score combination. Hybrid search is especially valuable for domains with exact-match requirements - legal citations, contract clause numbers, product SKUs, medical codes, or error codes - where pure semantic search can miss an exact term that isn't semantically distinctive.

## Metadata

Metadata is structured information attached to each chunk beyond the raw text - e.g., source document, section/page number, author, date, document type, access permissions, or custom tags. Metadata enables:

- **Filtering** - restricting search to a subset of the corpus (e.g., only 2024 filings, only documents a given user is authorized to see).
- **Citation and traceability** - showing the user exactly where an answer came from.
- **Freshness control** - preferring or requiring recent documents, important for fast-changing knowledge bases.
- **Multi-tenancy and access control** - enforcing document-level permissions at retrieval time, not just at the UI layer.

## Best Practices

- Evaluate retrieval and generation **separately** - a wrong answer might stem from bad retrieval, not the generation prompt.
- Build a small, labeled evaluation set (queries + expected answers/sources) early, and track retrieval recall/precision and answer faithfulness over time.
- Prefer structure-aware chunking over naive fixed-size splitting where the source has clear structure (headings, clauses, functions).
- Always instruct the model on what to do when no relevant context is found - don't leave that behavior undefined.
- Log retrieved chunks alongside generated answers for debugging and auditing.
- Use metadata filters to reduce the search space before relying on ranking to do all the work.
- Version your chunking/embedding pipeline - re-embedding is often necessary after changing chunk size, overlap, or embedding model.
- Favor hybrid search for any domain with identifiers, codes, names, or exact terminology.

## Common Mistakes

- **Skipping evaluation** and judging RAG quality anecdotally from a handful of manual tests.
- **Over-relying on a single top-K value** without testing how recall changes with K, or without re-ranking.
- **Chunking without regard to document structure**, splitting tables, code blocks, or contract clauses mid-unit.
- **Not handling the "no answer found" case**, which pushes the model toward hallucinating rather than admitting it doesn't know.
- **Ignoring metadata and access control**, leading to retrieval surfacing content a user shouldn't see, or stale/superseded documents being treated as current.
- **Treating a bigger context window as a substitute for retrieval quality** rather than as a complement to it.
- **Not re-embedding after chunking or model changes**, leaving the vector index inconsistent with the current pipeline.
- **Prompting without clear delimiters** between instructions, context, and the query, which increases the risk of the model conflating the three.

---

## Repository Structure

```
awesome-rag-prompts/
├── README.md                  # This file
├── pdf/                       # Prompts for summarizing and querying PDFs
├── research/                  # Prompts for research paper analysis
├── books/                     # Prompts for long-form book summarization/QA
├── documentation/             # Internal documentation prompts
├── knowledge-base/            # Company knowledge base + customer support prompts
├── contracts/                 # Contract review and extraction prompts
├── financial/                 # Financial report analysis prompts
├── medical/                   # Medical paper analysis prompts
├── legal/                     # Legal document prompts
├── education/                 # Educational content Q&A / tutoring prompts
├── code/                      # Programming documentation prompts
├── embeddings/                # Embedding strategy guides
├── vector-search/             # Vector search & hybrid search guides
├── prompt-patterns/           # Reusable, domain-agnostic prompt templates
└── examples/                  # End-to-end worked examples
```

## How to Use These Prompts

Each prompt file follows a consistent format:

- **Use case** - what the prompt is for.
- **Recommended retrieval setup** - chunking, top-K, and metadata suggestions tuned to that document type.
- **System prompt** - the grounding/role instructions.
- **User prompt template** - with `{{variables}}` for the retrieved context and query.
- **Notes** - domain-specific pitfalls and tuning tips.

Copy the system + user prompt pair into your RAG pipeline, substitute in your retrieved chunks, and adjust the retrieval parameters to match your corpus size and update frequency.

---

## License

MIT - use, adapt, and share freely.
