| Rule | Rows failed | Sample row IDs |
|---|---|---|
| Required values present (all columns) | 0 | None |
| `user_id` is a whole number | 0 | None |
| `user_id` is unique | 2 | 3, 4 |
| `email` format `name@domain.tld` | 1 | 2 |
| `created_date` format `YYYY-MM-DD` | 1 | 5 |
| `account_status` is an allowed value | 1 | 6 |

**Fail**
