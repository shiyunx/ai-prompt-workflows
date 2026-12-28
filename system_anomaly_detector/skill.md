---
name: system-anomaly-detection
description: Identify unusual changes in system activity. Use when given a time series to review.
---

**Goal**

Identify unusual changes in the number of errors.

**Workflow**

1. Check inputs
- Metrics file with dates
- Usual range or past records

2. Do the work
- Specify the time period used for comparison.
- Compare each value with the same weekday or hour.
- Flag values outside the range.
- Note known events such as releases or holidays.
- Rank flags by likely impact.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Table: Time | Metric | Expected | Actual | Severity | Remarks
```

**Remarks**

- State possible reasons, not confirmed causes.
- State when there is not enough past data to make a reliable comparison.
- A person reviews the findings and decides whether to report an incident.

**Example request**

"Check last week's error counts for anything unusual."
