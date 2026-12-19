# Trace of TC3: team_status(2, 23)

| line | code | with members = 2, hours_since_drop = 23 |
|---|---|---|
| 1 | `if members >= MIN_MEMBERS:` | 2 >= 3 is false, so "active" is not returned - correct |
| 2 | `if hours_since_drop < GRACE_HOURS:` | 23 < 0 is false, so "waiting" is not returned - WRONG |
| 3 | `return "cancelled"` | returns "cancelled" instead of "waiting" |

The constant GRACE_HOURS is 0 on line 6 of rules.py, but the special rule gives
a short team 24 hours.
