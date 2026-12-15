---
name: emergency-fund
description: Check the user's emergency fund (cushion) in 1Capital. Use when the user asks how many months their savings would last, whether their emergency fund is big enough, how much more to set aside, or which accounts hold it.
---

# Emergency fund

1. Call `get_overview`. `cushion.value` is the emergency fund in the display currency (`display_currency`), counting only money that can be used quickly. `cushion.months` is how many months of the user's average spending it covers, as the app counts it.
2. Call `list_accounts`. Accounts with `cushion: true` hold the fund; `balance_display` is in the display currency.
3. If `cushion` is null, the user hasn't set up an emergency fund yet: say so, and that accounts are marked as the fund in the 1Capital app.

## Judge

- The app treats three months of spending as a complete fund; three to six months is a common range. When `cushion.targetMonths` is present, use it as the goal instead.
- Below the goal, the gap is the average monthly spending times the goal, minus `cushion.value`. The average is `cushion.value / cushion.months`; when `cushion.months` is 0, take the average `spent` of the last three complete months from `list_months`.
- Above six months, say how much is beyond six months of spending, and leave what to do with it to the user.

## Write

- One line with the status, such as "covers 2.4 months of spending", then the gap to the goal and the accounts that hold the fund.
- Reply in the user's language and round amounts to whole units.
- This is information about the user's own money, not investment advice: don't recommend specific products, securities or banks.
