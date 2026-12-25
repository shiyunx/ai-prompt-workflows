## Incident summary: login failures, 17 Dec 2026

Dec 24, 2026 · @username

### Summary

- On 17 Dec 2026 (SGT), Helpdesk reported at 09:02 that users could not log in.
- The app service was restarted from 09:25, and Helpdesk reported logins working again at 09:32.
- The root cause is **not confirmed**. A database connection pool error was seen in the log.

### Impact

- **Who:** users trying to log in. Number of users affected: unknown **\[to check\]**.
- **What:** users could not log in. Affected system name: not provided **\[to check\]**.
- **How long:** 30 minutes from first report (09:02) to reported recovery (09:32). The actual start time is unknown, so the outage may have been longer **\[to check\]**.
- **Tickets:** 14 received. The period they cover is not stated, and the ticket count may differ from the number of users **\[to check\]**.

### Timeline

All times are SGT (UTC+8), 17 Dec 2026.

| Time | Source | Event | Status |
| --- | --- | --- | --- |
| 09:02 | Helpdesk | Reported that users cannot log in | Reported |
| 09:10 | Engineer | Log shows “database connection pool exhausted” | Observed in log |
| 09:25 | Engineer | Restarting the app service | Action taken |
| 09:32 | Helpdesk | Reported logins working again | Reported |
| 09:40 | Engineer | Asked whether last night’s batch job was involved | Suspicion |

### Cause

### Confirmed

- No root cause has been confirmed.
- Related observation: the log showed “database connection pool exhausted”. The time the error first occurred is not given.

### Suspected

- Connection pool exhaustion may have caused the login failures. The link has not been verified **\[to check\]**.
- Last night’s batch job may have contributed. It was raised as a question, with no supporting evidence provided **\[to check\]**.

### Resolution

- **Workaround applied:** restart of the app service (from 09:25). Completion time not recorded.
- **Result:** logins reported working at 09:32.
- A restart does not show that the underlying cause is fixed, so the issue may recur.

### Follow-ups

These actions are proposed from the gaps above. None were assigned in the source.

| Action | Owner |
| --- | --- |
| Find why the connection pool was exhausted | Unassigned |
| Check last night’s batch job: run times, errors and database connections held | Unassigned |
| Confirm the actual start time and that logins stayed stable after 09:32 | Unassigned |
| Confirm the affected system and number of users, using the 14 tickets | Unassigned |
| Consider an alert for high connection pool usage | Unassigned |
