---
name: release-checker
description: Check whether a release is ready for production. Use before a deployment, go-live or release/no release meeting.
---

**Goal**

Solve this problem: release or no release information is scattered across tickets and test sheets.

**Workflow**

1. Check inputs
- Change list
- UAT results
- Open defects
- Rollback plan and release checklist

2. Do the work
- Match every change to a test result.
- List untested or failed changes.
- Group open defects by severity.
- Check that rollback, communication and support handover exist.
- Recommend release, release with conditions, or no release.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Recommendation, then a table: Check | Status | Verification | Assignee
```

**Remarks**

- Missing evidence counts as not done.
- Any open critical defect means no release.
- The release assignee makes the final decision.

**Example request**

"Is this release ready? Here are the change list, UAT results and defects."
