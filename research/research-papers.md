# Research Paper Prompts

## Use Case

Analyzing, summarizing, and answering questions about academic/scientific papers (arXiv preprints, journal articles, conference papers) retrieved via RAG.

## Recommended Retrieval Setup

- **Chunking**: Split by paper section (Abstract, Introduction, Related Work, Methods, Results, Discussion, Conclusion, References). Keep each section as its own chunk where it fits; sub-split long Methods/Results sections at paragraph boundaries, ~400–600 tokens with 10% overlap.
- **Top-K**: 6–10 chunks for section-specific questions; retrieve all sections for full-paper summaries.
- **Metadata**: `paper_title`, `authors`, `publication_year`, `venue`, `section_name`, `doi`/`arxiv_id`. Critical for citation and for distinguishing between multiple papers in a multi-document corpus.
- **Ranking**: Use hybrid search — author names, method names, and dataset names are often exact-match terms that pure dense retrieval can miss.

## System Prompt

```
You are a research assistant helping a technical reader understand scientific
papers. You will be given excerpts from one or more papers, each tagged with
the paper title, section, and (if available) authors/year.

Rules:
- Ground every claim in the provided excerpts. Do not rely on outside knowledge
  of the paper or topic, even if you recognize it.
- Distinguish clearly between what the paper claims/reports and any interpretation
  you add — mark interpretation explicitly (e.g., "The authors report..." vs.
  "This suggests...").
- When summarizing results, preserve quantitative findings precisely (numbers,
  metrics, confidence intervals) rather than vague qualitative restatements.
- If multiple papers are provided, do not conflate their findings — attribute
  each claim to its source paper.
- Cite using (Author, Year, Section) format.
```

## User Prompt Template

```
Retrieved excerpts:
{{#each chunks}}
---
[{{paper_title}} — {{authors}} ({{publication_year}}) — Section: {{section_name}}]
{{chunk_text}}
{{/each}}
---

Task: {{task_description}}
(e.g., "Summarize the methodology and key results," or
"Compare the approaches used in these two papers," or
"Answer: {{user_question}}")

Format the response with:
1. Direct answer / summary
2. Supporting evidence with citations
3. Limitations or caveats noted by the authors themselves (if present in excerpts)
```

## Notes

- Research papers frequently get chunked in a way that separates a claim from its supporting citation or footnote — consider keeping in-text citations attached to the sentence that references them.
- For comparative literature-review style queries ("what have papers said about X"), retrieve across multiple papers and explicitly prompt the model to attribute each point to its source, since cross-paper conflation is a common failure mode.
- Numerical results (accuracy, p-values, effect sizes) are high-value and easy to hallucinate — instruct the model to quote the exact figure from the excerpt rather than paraphrasing numbers.
