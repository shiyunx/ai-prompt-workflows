---
name: support-ticket-classifier
description: Classify and prioritise support tickets or enquiry emails. Use when given one or more new tickets to sort, route or rank.
---

**Goal**

Sort tickets by type and priority, giving urgent issues a higher priority.

**Workflow**

1. Check inputs
- Ticket text (subject, body, date received)
- Category list and owning team
- Priority rules

2. Do the work
- Read the whole ticket, including quoted replies.
- Pick one category. If two fit, name both and say why.
- Set priority from impact (how many users) and urgency (deadline, workaround).
- List any information missing for investigation.
- Suggest the owning team and next action.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Table: Ticket ID | Category | Priority | Reason | Missing info | Route to
```

**Remarks**
- Do not guess a root cause.
- Mark suspected security or personal data issues for a person to review at once.
- If the priority rules do not cover a case, write 'Needs review'.

**Example request**

"Sort and prioritise these 10 tickets using the attached priority rules."
