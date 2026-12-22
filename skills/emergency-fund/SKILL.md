---
name: emergency-fund
description: Check the user's emergency fund (cushion) in 1Capital. Use when the user asks how many months their savings would last, whether their emergency fund is big enough, how far they are from their goal, how much more to set aside, what part of it doesn't count yet, how it grew, or which accounts hold it.
---

# Emergency fund

## Gather

1. Call `get_cushion`. All amounts are in `display_currency`.
   - `value`: the emergency fund, counting only money that can be used quickly. `months`: how many months of spending it covers, as the app counts it, with `monthly_expenses` as the month.
   - `target_months`, `target_value`, `gap_to_target`, `progress_pct`: the goal the app shows and how far the user is from it. The app sets it in two steps: 3 months of spending first, then 6 once 3 are saved. The user doesn't type it in.
   - `total_on_cushion_accounts` and `not_counted`: everything on the cushion accounts, and the holdings there that don't count yet because they have to be sold first (for example crypto on a cushion account).
   - `accounts` and `holdings`: where the fund is kept. `history`: the amount by month, with the change from the month before.
2. If the tool says there is no emergency fund, the user hasn't set one up: say so, and that accounts are marked as the fund in the 1Capital app.

## Judge

- When `target_months` is null, the app hasn't sent a goal yet. Use three months of spending as a reference and say that it's a reference.
- When the goal is 6 months, mention that the first step of 3 months is already done.
- When `not_counted` isn't empty, explain that this money is already on cushion accounts but won't count until it's sold, and give the total. Name the holdings, but don't tell the user what to sell or when.
- From `history`, take the average monthly change over the last three to six months. If it's positive and there is a gap, estimate how many months it takes to reach the goal at that pace, and present it as an estimate.
- Above six months of spending, say how much is beyond six months and leave what to do with it to the user.

## Write

- One line with the status, such as "covers 2.4 months of spending out of a goal of 6", then the gap, what doesn't count yet, the trend and the accounts.
- When a figure looks surprising, explain it with the user's numbers, such as fewer months because `monthly_expenses` grew.
- When there is a gap, end with one next step with a number: the gap divided by the months the user wants to reach it in, such as "15,000 a month closes the gap of 120,000 by August". Offer to turn it into a program with check-ins (money-programs).
- Reply in the user's language and round amounts to whole units.
- This is information about the user's own money, not investment advice: don't recommend specific products, securities or banks, and don't suggest trades.
- The connector can't move money between accounts.
