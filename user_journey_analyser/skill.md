---
name: user-journey-analyser
description: Identify pain points in a digital app journey and suggest improvements. Use for journey mapping or experience reviews.
---

**Goal**

Understand user pain points and design a user-friendly digital app.

**Workflow**

1. Check inputs
- Target user and scenario
- Journey steps, with user goal
- Ease ratings (1 to 5) and user comments by step

2. Do the work
- Map goals and pain points by step.
- Average the ease ratings for each step and overall.
- Give a result: Friendly (4.0 or above), Needs improvement (3.0 to 3.9), Not friendly (below 3.0).
- Propose design ideas, including accessibility.
- Describe the redesigned journey, screen by screen.
- Rank the changes and plan user tests.

3. Check before replying
- Every result matches its average rating.
- Every pain point traces back to a comment.

**Output template**

```text
User and scenario
Overall result
Step | User goal | Ease rating | Result | Pain points | Design idea
Redesigned journey
Priorities
User tests
Limits
```

**Remarks**

- Treat design ideas as proposals until tested.
- Use anonymised data.

**Example request**

"Find commuter pain points and design a friendlier transport app journey."
