---
name: daily-report
description: Compile a daily operations summary from tickets, incidents and checks. Use for the start or end of day report.
---

**Goal**

Automate daily reporting to save time and improve accuracy.

**Workflow**

1. Check inputs
- Ticket export
- Incident notes
- Data check and anomaly results
- Previous report

2. Do the work
- State the date and cut-off time.
- Count new, closed and open tickets.
- Summarise incidents and failed checks.
- Compare with the previous report.
- List actions needing attention today.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Sections: Headline, Numbers, Incidents, Risks, Actions
```

**Remarks**

- Write 'Not provided' for missing sources.
- Numbers must match the inputs.
- Keep it to one page.

**Example request**

"Prepare today's operations report."
