### 1. Current Time

- Per case: 5 + 3 + 4 + 3 + 5 = 20 minutes
- Per month: 20 × 120 = 2,400 minutes = 40 hours

### 2 and 3. Steps and Tools

All new times are estimates, assuming the request arrives through the form.

| Step | Current Process | Proposed Process | Method | Automation Tools |
|---|---|---|---|---|
| 1. Read email and log ticket | Manual typing (5 min) | Requester submits a form, which creates the record. Staff read and confirm it (est. 2 min) | Assist: a person still needs to understand the request | Forms, Excel |
| 2. Choose category | Manual (3 min) | Requester picks from a dropdown. Staff confirm or correct it (est. 1 min) | Assist: a person must check the category | Forms choice question, Excel dropdown |
| 3. Copy details into tracker | Copy and paste (4 min) | Responses flow into the workbook (est. 0 min) | Automate: it's repetitive copying | Forms linked to Excel |
| 4. Send acknowledgement | Typed reply (3 min) | Form sends a receipt, or staff send a saved template (est. 0.5 min) | Automate: the wording is standard | Forms email receipt, Outlook template or Quick Step |
| 5. Check overdue follow-ups | Scrolling (5 min) | Excel flags overdue rows. Staff filter and follow up (est. 1 min) | Automate the flag; keep the follow-up manual | Excel formulas, conditional formatting |

### 4. New Workflow

1. The requester submits the form. Anyone who emails instead gets a template reply with the form link.
2. The response appears in the Excel tracker.
3. Staff read it, confirm the category and set the status to Open.
4. The requester receives an acknowledgement.
5. Excel calculates the due date from the category.
6. Staff filter for overdue cases daily, follow up and close finished ones.

Add `Confirmed category`, `Status`, `Due date` and `Overdue` columns.

An example flag formula:

```excel
=IF(AND([@Status]<>"Closed", TODAY()>[@[Due date]]), "OVERDUE", "")
```

### 5. Estimated Time and Saving

- New time per case: 2 + 1 + 0 + 0.5 + 1 = 4.5 minutes
- New time per month: 4.5 × 120 = 540 minutes = 9 hours
- Saving: 40 − 9 = 31 hours a month (77.5%)

Some people will probably keep emailing. For those cases, staff enter the details into the form themselves and send the template: 5 + 1 + 4 + 1 + 1 = 12 minutes (estimate).

| Share using the form | Est. monthly time | Est. saving |
|---|---|---|
| 100% | 9 h | 31 h |
| 50% | 16.5 h | 23.5 h |
| 0% | 24 h | 16 h |

### 6. Risks, Fallbacks and Measures

| Risk | Fallback |
|---|---|
| Requesters keep emailing | Staff enter the case and send the template |
| Form or sync fails | Log in a separate backup sheet, then reconcile |
| Wrong category chosen | Staff correct it before the due date is relied on |
| Formulas don't fill into new rows | Test first; if needed, calculate on a separate sheet |
| Overdue cases missed because nobody opens the file | Assign an owner and a daily Outlook reminder |

### How to Measure

Time about 20 cases before and after, then track monthly:

- Percentage submitted by form
- Average minutes per case
- Number of category corrections
- Number of overdue cases
- Total staff hours