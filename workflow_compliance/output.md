### Decision Summary

| Decision | Count |
|---|---:|
| Keep human | 3 |
| Define rule first | 1 |
| Automate: block | 5 |
| Automate: warn | 3 |
| **Total** | **12** |

### Checklist and Automation Decisions

| ID | Checklist item | Decision | Platform feature | Reason |
|---|---|---|---|---|
| C01 | Every email has one priority | Automate: warn | Would need a check that flags emails with no priority or more than one. | Clear rule, medium risk |
| C02 | No Urgent email was rated lower | Automate: block | Would need a trusted reference for which emails are Urgent, and a hold on any rated lower. | Clear rule, high risk |
| C03 | Reason matches what the email says | Keep human | May assist by showing the reason beside the email text. | Needs judgement |
| C04 | Reply uses the approved template | Automate: warn | Would need a comparison of each reply with the current approved template. | Clear rule, medium risk |
| C05 | Reply is approved before sending | Automate: block | Would need an approval record that is required before sending, and renewed if the reply is edited. | Clear rule, high risk |
| C06 | Extra questions are answered | Keep human | May assist by highlighting questions in the incoming email. | Needs judgement |
| C07 | Row count matches the approved list | Automate: block | Would need a count comparison that stops processing on a mismatch. | Clear rule, high risk |
| C08 | No repeated user ID | Automate: warn | Would need a duplicate check on the user ID column. | Clear rule, medium risk |
| C09 | Admin accounts have manager approval | Automate: block | Would need admin accounts linked to manager approval records, with a hold where none exists. | Clear rule, high risk |
| C10 | Access is still needed | Keep human | May assist by showing last login, role and approval date. | Needs judgement, which applies before the high-risk rule |
| C11 | No ID numbers in AI input | Automate: block | Would need ID number detection that runs before input reaches the AI. | Clear rule, high risk |
| C12 | Data looks appropriate to share | Define rule first | None until the rule says which data may be shared, with whom and for what purpose. | No clear rule |

### Needs Owner Sign-off

C02, C05, C07, C09, C11