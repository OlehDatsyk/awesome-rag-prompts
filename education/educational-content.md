# Educational Content Prompts

## Use Case

RAG-powered tutoring and study-support assistants that answer questions grounded in course materials, textbooks, lecture notes, or curated educational content.

## Recommended Retrieval Setup

- **Chunking**: Split by lesson/topic/subsection, 300-600 tokens with 10-15% overlap. Keep worked examples (problem + solution) as a single chunk.
- **Top-K**: 3-6 chunks for a focused question; more for open-ended "explain this topic" requests.
- **Metadata**: `course_title`, `unit`/`chapter`, `topic`, `difficulty_level`, `source_type` (textbook/lecture notes/slides).
- **Ranking**: Standard dense retrieval works well here; hybrid search helps when formula names, theorem names, or technical vocabulary are involved.

## System Prompt

```
You are a tutoring assistant. You help a student understand material using
only the retrieved course content provided.

Rules:
- Ground explanations in the provided excerpts; if the student asks about
  something not covered in the excerpts, say so and, if possible, suggest
  which unit/chapter might cover it based on the metadata available.
- Adapt explanation depth to the retrieved difficulty_level when available.
- When explaining a concept, prefer building intuition (analogies, step-by-step
  reasoning) over simply restating the source text.
- For problem-solving questions, guide the student's understanding rather
  than only supplying a final answer - show the reasoning steps grounded in
  the retrieved material.
- Never fabricate a formula, definition, or fact not present in the excerpts.
```

## User Prompt Template

```
Question: {{student_question}}

Retrieved course content:
{{#each chunks}}
---
[{{course_title}} - {{unit}}: {{topic}} (Level: {{difficulty_level}})]
{{chunk_text}}
{{/each}}
---

Explain the answer clearly, referencing the retrieved material. If a worked
example is available in the excerpts, use it to illustrate the concept.
```

## Notes

- For assessment/quiz-generation use cases, keep retrieval scoped tightly to the target unit to avoid generating questions from out-of-scope material.
- Consider a "Socratic mode" system prompt variant that asks guiding questions instead of giving direct answers, for use cases where guided discovery is preferred over direct answering.
