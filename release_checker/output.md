| Check | Status | Verification | Assignee |
|---|---|---|---|
| CR-101 Login timeout fix | Passed, with D-8 (Low) open | UAT: Pass 5/5 | Not stated |
| CR-102 Export report | Failed | UAT: Fail 3/4; D-7 (High) open | Not stated |
| CR-103 Email template | Untested | UAT: Not tested | Not stated |
| Critical defects | None listed | Open defects list | Not stated |
| High defects | 1 open: D-7 (CR-102) | Open defects list | Not stated |
| Low defects | 1 open: D-8 (CR-101) | Open defects list | Not stated |
| Rollback plan | Reported ready | Status line only; plan and any rollback test not provided | Not stated |
| User announcement | Drafted, not sent | Status line only; draft not provided | Not stated |
| Support handover | Missing | Release notes | Not stated |
| Release checklist | Not verified | No checklist items found in the attachments | Not stated |

### Readiness checklist

- No meeting notes were included. CR-103 and the test results come from change list.

| Task | Dependency | Risk | Owner | Due date | Status | Mitigation |
|---|---|---|---|---|---|---|
| Fix D-7 (High) and retest CR-102 | Fix available | Export report fails for users | Unassigned | Not stated | Open; UAT failed | Fix before release, or remove CR-102 if it can be separated |
| Test CR-103 | Test cases and tester | Email template fault reaches users | Unassigned | Not stated | Not tested | Test before release, or defer it |
| Decide on D-8 (Low, CR-101) | Impact assessment | Login problem remains after release | Unassigned | Not stated | Open | Fix, or record acceptance of the defect |
| Verify rollback plan | Plan document | Recovery fails | Unassigned | Not stated | Reported ready; not verified | Review and test the steps |
| Send user announcement | Release decision, scope and date | Users are unprepared | Unassigned | Not stated | Drafted, not sent | Approve, then send before release |
| Complete support handover | Final scope and known defects | Support can't answer queries | Unassigned | Not stated | Missing | Prepare notes and brief the support team |

### Release announcement

- Draft email (release pending approval)

```text
Subject: Upcoming system update

Hello,

We are preparing an update to [system name].

What changes: We are fixing a problem where signing in could time out.

Who is affected: [user group]

When: [date and time]

What you need to do: [action, or "Nothing" once confirmed]

Need help? Contact [support contact].

Thank you for your patience.
```