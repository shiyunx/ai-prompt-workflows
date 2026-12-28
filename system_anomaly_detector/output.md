Thursday 17 Dec needs attention first: 118 errors against a baseline of 40. The release date in your notes also needs checking, because 13 Dec 2026 is a Sunday, not a Thursday.

### Comparison Period

14–20 Dec against the same weekdays in 7–13 Dec, assuming 2026.

A day is flagged if it differs from baseline by more than 30%.

| Time | Metric | Expected | Actual | Severity | Remarks |
|---|---|---:|---:|---|---|
| Thu 17 Dec | Errors | 40 (range 28–52) | 118 | High | +78 (+195%). Possible reasons: a release or configuration change, a failing dependency, a traffic surge, or repeated retries or duplicate logging. |
| Sun 20 Dec | Errors | 10 (range 7–13) | 19 | Low | +9 (+90%). The numbers are small, so this could be normal variation. Possible reasons: a scheduled job, or an issue carried over from earlier in the week. |

Rows are ranked by likely impact. Severity is my judgement from the size of the increase, since your notes don't define levels.

### Within Range

Mon (+5%), Tue (+8%), Wed (−7%), Fri (+19%) and Sat (−8%).

### Week Total

314 errors against 219 (+43%).

Without Thursday, it is 196 against 179 (+9%).

### Reliability

There is only one earlier value for each weekday, so this can't show what normal variation looks like. Treat both flags as provisional.