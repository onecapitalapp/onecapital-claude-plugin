---
name: passive-income
description: Report the user's passive income in 1Capital (rent, staking, dividends, coupons and deposit interest). Use when the user asks how much passive income they get, how it changed, which sources bring the most, or how much of their spending it covers.
---

# Passive income

1. Call `get_passive_income`. It defaults to the last twelve months; pass `from` and `to` for another period. Amounts are in `display_currency`.
   - `total`, `average_per_month` and `by_source` with each source's share.
   - `months`: each month's total, `by_source` and `covers_spending_pct`, the share of that month's spending the passive income covers. It's null when the budget for that month is kept in another currency.
2. For rent by property, with rental costs and net income, call `list_rentals` and follow the rental-income skill.
3. If the tool reports no passive income, say so and that it appears when the 1Capital app has rented property, staking, dividends, coupons or deposit interest.

## What to cover

- The monthly average, and the last complete month against it.
- Sources from largest to smallest, with their shares.
- The share of spending it covers, latest month and average.
- The trend over the period: growing, flat or falling, with the numbers.

## Write

- Reply in the user's language, lead with the monthly average and the share of spending covered, and round amounts to whole units.
- No investment advice: don't suggest where to invest to earn more.
