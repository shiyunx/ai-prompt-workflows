---
name: workflow-compliance
description: Classify manual checklist items as automated controls or human checks. Use this when transitioning a manual checklist into a platform-based workflow.
---

**Goal**

Determine which checks can be enforced by the platform and which should remain manual.

**Workflow**

1. Check inputs
- Checklist with: id, use_case, checklist_item, clear_rule, judgement_needed, risk

2. Do the work
Apply in this order:
1. judgement_needed = yes: Keep human. The platform may only assist.
2. clear_rule = no: Define rule first.
3. risk = high: Automate: block.
4. Otherwise: Automate: warn.
Every automated control starts in shadow mode, running beside the manual check.

3. Check before replying
- Confirm every ID appears exactly once and the counts add up.

**Output template**

```text
| Decision | Count |
| ID | Checklist item | Decision | Platform feature | Reason |
Needs owner sign-off: every Automate: block item
```

**Remarks**

- Do not change any system or control.
- A suggested feature is a proposal, not proof the platform supports it.

**Example request**

"Follow skill.md. Sort checklist.csv."
