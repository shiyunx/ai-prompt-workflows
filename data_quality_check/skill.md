---
name: data-quality-check
description: Check a dataset for quality problems before it is used. Use when given spreadsheet to validate, verify or load.
---

**Goal**

Check the data for errors before generating the report, so incorrect records can be identified early.

**Workflow**

1. Check inputs
- Data file
- Column rules (type, required, unique, allowed values)

2. Do the work
- Record the row and column counts.
- Check missing values, duplicates, formats and allowed values.
- Compare totals with the source if provided.
- List failing rows with the rule broken.
- State Pass or Fail.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Summary table: Rule | Rows failed | Sample row IDs, then Pass/Fail
```

**Remarks**

- Never change the original file.
- Do not fill in missing values without approval.
- Mask personal data in samples.

**Example request**

"Check this file against the column rules before I load it."
