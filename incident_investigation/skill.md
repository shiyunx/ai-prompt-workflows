---
name: incident-investigation
description: Turn incident chats, log extracts and notes into a timeline and summary. Use after an incident or when asked for an update or post-incident report.
---

**Goal**

Reduce the time needed to prepare incident reports from chat messages and system logs.

**Workflow**

1. Check inputs
- Chat or email thread
- Log extracts
- Affected system and users, if known

2. Do the work
- Arrange activities by timestamp and specify the time zone.
- Separate confirmed facts from suspicions.
- Describe impact: who, what, how long.
- Record the fix or workaround applied.
- List follow-up actions with an owner, or 'Unassigned'.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Sections: Summary (3 lines), Impact, Timeline, Cause (Confirmed / Suspected), Resolution, Follow-ups
```

**Remarks**

- Never state a suspected cause as confirmed.
- Remove names, emails and tokens before sharing.

**Example request**

"Write an incident summary based on chat messages and log extracts."
