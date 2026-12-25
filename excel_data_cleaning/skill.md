---
name: excel-data-cleaning
description: Clean a spreadsheet by written rules and log every change. Use for messy Excel files.
---

**Goal**

Standardise spacing, capitalisation and date formats, remove duplicate records, and log all changes in a cleaned copy of the spreadsheet.

**Workflow**

1. Check inputs
- Data file
- Cleaning rules

2. Do the work
- Keep the original unchanged.
- Apply the rules to a copy.
- Log every change.
- List rows needing a decision.

3. Check before replying
- Confirm every figure and item traces back to the inputs.

**Output template**

```text
Cleaned table
Change log: row, column, before, after
Needs review
```

**Remarks**

- Do not guess missing values.
- Remove only exact duplicates.

**Example request**

"Clean test_data.csv using rules.md."
