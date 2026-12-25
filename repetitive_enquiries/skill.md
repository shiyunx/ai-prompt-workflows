---
name: repeatitive-enquiries
description: Group repeat emails and draft one reply per group. Use when clearing a shared mailbox.
---

**Goal**

Group repetitive enquiries and prepare standard replies for human review.

**Workflow**

1. Check inputs
- Emails
- Approved FAQ

2. Do the work
- Group emails with similar enquiries.
- Draft one reply per group from the FAQ.
- Set aside emails with no FAQ answer.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
| Group | Email IDs | Count |
Draft reply per group
Requires human review: IDs and reason
```

**Remarks**

- Do not send any emails or replies.
- Do not answer beyond the FAQ.
- Check each email for extra questions.

**Example request**

"Group emails.md and draft replies using faq.md."
