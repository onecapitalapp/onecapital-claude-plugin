---
name: monthly-review
description: Review a month of the user's 1Capital budget. Use when the user asks how a month went, wants a monthly report or summary, asks where their money went, compares two months, or asks which categories went over their limits.
---

# Monthly review

## Pick the months

1. Use the month the user names. If they don't name one, review the last complete month; review the current month only when they ask about "this month".
2. Call `list_months` to check that the month has data and to find the month before it for comparison.

## Gather

1. Call `get_month_summary` for the month and for the month before.
2. For a longer trend, call `spending_breakdown` with `group_by: "month"` over the last six months.

## What to cover

- **Result.** Income, spending and what is left (`income - spent`), with the savings rate. When `plan` is set, spending against the plan.
- **Essential and optional.** `essential_split`: essential spending (rent, utilities, loans), optional spending (cafes, shopping, entertainment), and spending with the flag unset.
- **Limits.** Categories with `over_limit: true`, with the limit and the overspend.
- **Changes.** The three categories that changed most from the month before, in money. Skip categories below 2% of the month's spending.
- **Largest expenses.** The top three from `largest_expenses`.
- **Recurring.** `recurring.total` and `recurring.count`, and whether they grew.
- **Rental properties.** When `rentals` is present, the month's rent, rental costs and net income.
- **Emergency fund and investments.** In two lines at most: the month's change in the emergency fund (`get_cushion`, `history`) and in investments (`get_investments`, `history`), and the month's passive income (`get_passive_income`). Skip what the user doesn't keep in 1Capital.

## Watch for

- In the current month, `spent` includes payments scheduled later in the month. Call it "so far", use `spent_to_date` for what has happened and `scheduled` for what is still due.
- Every month has its own `currency`. When two months differ, don't subtract their amounts: compare percentages, or say the budget currency changed.
- In the current month, `daily_average` counts only the days that have passed.

## Write

- Reply in the user's language and keep category names as the user wrote them.
- Open with a two-sentence verdict, then short sections. Use a table only to compare categories between months.
- End with at most two observations that follow from the numbers. No generic advice and no investment advice.
