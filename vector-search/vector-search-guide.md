# Vector Search & Hybrid Search Guide

Practical guidance for retrieval configuration. Complements the README's sections on [Vector Databases](../README.md#vector-databases), [Retrieval](../README.md#retrieval), [Ranking](../README.md#ranking), and [Hybrid Search](../README.md#hybrid-search).

## Choosing top-K

- Start with K=5-10 for narrow factual questions, K=10-20 for broad/summary questions, and tune using a labeled evaluation set (does the correct source appear in the top K?).
- Track **recall@K** (is the right chunk retrieved at all) separately from downstream **answer accuracy** - a low top-K can cap the ceiling on generation quality no matter how good the prompt is.
- When adding a re-ranker, retrieve a larger initial candidate pool (e.g., top 50-100 via vector search) and re-rank down to a smaller final set (e.g., top 5-10) for the generation prompt.

## Hybrid Search Setup

Combine dense (embedding) and sparse (BM25/keyword) retrieval:

1. Run both searches independently against the same corpus.
2. Merge results - common approaches:
   - **Reciprocal Rank Fusion (RRF)**: score = Σ 1 / (k + rank), summed across both result lists (k is a small constant, often 60).
   - **Weighted score combination**: normalize both score sets and combine with a tunable weight (e.g., 0.5 dense + 0.5 sparse), adjustable per domain.
3. De-duplicate before passing to the (optional) re-ranking stage.

Hybrid search is especially valuable when your corpus contains:
- Exact identifiers (case numbers, SKUs, ticket IDs, error codes)
- Domain jargon or acronyms not well-represented in general embedding training data
- Proper nouns (people, company names, product names)

## Filtering with Metadata

Apply metadata filters **before or alongside** vector search, not purely as post-processing:

- Access control filters should be applied at the database query level to avoid ever pulling unauthorized content into the model's context.
- Recency filters (e.g., "only documents from the last 12 months") help avoid outdated information winning purely on semantic similarity.
- Category/type filters (document type, department, jurisdiction) narrow the search space and improve both speed and precision.

## Query Transformation Techniques

- **Query rewriting**: resolve pronouns and add context from conversation history before embedding the query (e.g., "what about the second one" -> "what is the termination clause in the Acme MSA").
- **Query expansion**: generate 2-3 paraphrased versions of the query and retrieve for each, merging results - helps when the user's phrasing doesn't match the corpus's vocabulary.
- **HyDE (Hypothetical Document Embeddings)**: generate a hypothetical answer to the query first, then embed that hypothetical answer for retrieval - can improve recall for underspecified queries, at the cost of an extra generation call.

## Evaluating Retrieval

Build a small evaluation set of (query, expected source chunk/document) pairs. Track:

- **Recall@K** - did the correct chunk appear in the top K results?
- **MRR (Mean Reciprocal Rank)** - how highly was the correct chunk ranked?
- **Precision@K** - what fraction of the top K results were actually relevant?

Re-run this evaluation whenever you change chunking, embedding models, or ranking logic - retrieval regressions are easy to introduce silently.

## Common Pitfalls

- Relying solely on dense retrieval for corpora full of exact-match identifiers.
- Setting top-K too low to save cost, capping answer quality regardless of prompt quality.
- Not re-evaluating retrieval after a chunking or embedding model change.
- Applying metadata filters only in the prompt instead of at the database query level, leaking unauthorized or irrelevant content into context.
