---
name: support-knowledge-assistant
description: Answer support questions from approved documents. Use when asked how to resolve or explain a user issue.
---

**Goal**

Help users find answers quickly in guides and FAQs.

**Workflow**

1. Check inputs
- The question
- Documents in the documents folder

2. Do the work
- Find the sections that answer the question.
- Answer in plain steps.
- Name the document and section used.
- If sources disagree, show both.
- If nothing answers it, say so and suggest who to ask.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Answer | Source document and section | Missing information
```

**Remarks**

- Answer only from the documents.
- Do not reveal personal data.
- Flag documents that look outdated.

**Example request**

"A user cannot reset their password. What should I tell them?"
