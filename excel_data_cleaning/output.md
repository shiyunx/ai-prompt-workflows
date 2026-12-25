### Cleaned table

| Row | name | email | join_date |
|---|---|---|---|
| 1 | User1 | [user1@example.com](mailto:user1@example.com) | 2026-12-13 |
| 2 | User2 Tan | [user2@example.com](mailto:user2@example.com) | 2026-12-12 |
| 3 | User2 Song | [user2@example.com](mailto:user2@example.com) | 2026-12-12 |
| 4 | User3 Qz | *(blank)* | 2026-12-03 |

### Change log

| Row | Column | Before | After |
|---|---|---|---|
| 1 | name | `" user1 "` | `User1` |
| 1 | email | `USER1@EXAMPLE.COM` | `user1@example.com` |
| 1 | join_date | `13/12/2026` | `2026-12-13` |
| 2 | name | `"USER2 Tan "` | `User2 Tan` |
| 3 | name | `"USER2 SONG "` | `User2 Song` |
| 4 | name | `user3 QZ` | `User3 Qz` |
| 4 | join_date | `03/12/2026` | `2026-12-03` |

### Needs review

| Row | Issue | Question for you |
|---|---|---|
| 2 and 3 | Same email and join date, but different names | Are these two people sharing an address, one person recorded twice, or is one email wrong? I kept both. |
| 4 | Email is missing | What is the correct email? I left it blank. |
| 4 | Title case changed `QZ` to `Qz` | If `QZ` is initials, should it stay in capitals? |