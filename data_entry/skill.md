---
name: data-entry
description: Convert unstructured information into table rows and highlight unclear entries. Use for data entry from emails or notes.
---

**Goal**

Manual form re-entry is time-consuming and prone to errors.

**Workflow**

1. Check inputs
- Source text
- Field list

2. Do the work

- Extract only the listed fields.
- Leave missing fields blank.
- Flag unclear values.
- Count records in and out.

3. Check before replying

- Confirm every figure and item traces back to the inputs.

**Output template**

```text
CSV rows
Flags: record, field, issue
Records in / out
```

**Remarks**

- Do not invent values.
- Keep the source for checking.

**Example request**

"Enter forms.md into the fields in fields.md."
