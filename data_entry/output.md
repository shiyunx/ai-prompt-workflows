### CSV rows

```csv
name,email,session_date
user1,user1@mail.com,2027-01-01
user2,,
```

### Flags

| Record | Field | Issue |
|---|---|---|
| 2 (user2) | email | Missing from the form. |
| 2 (user2) | session_date | Source says "next Friday", but the form has no submission date, so I left it blank. Please confirm the exact date with user2. If it was sent today (Wed 23 Dec 2026), it could mean 25 Dec 2026 or 1 Jan 2027. |

### Records in / out: 2 / 2

Rows 1 and 2 correspond to Form 1 and Form 2 in the source file for cross-checking.