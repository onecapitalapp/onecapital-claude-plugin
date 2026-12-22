---
name: monthly-review
description: Review a month of the user's 1Capital budget and suggest plan changes for the next one. Use when the user asks how a month went, wants a monthly report or summary, asks where their money went, compares two months, asks which categories went over their limits, or how the month went against the plan.
---

# Monthly review

## Pick the months

1. Use the month the user names. If they don't name one, review the last complete month; review the current month only when they ask about "this month".
2. Call `list_months` to check that the month has data and to find the month before it for comparison.

## Gather

1. Call `get_month_summary` for the month and for the month before.
2. For a longer trend, call `spending_breakdown` with `group_by: "month"` over the last six months; add `category` for one category's usual level.
3. Call `list_plan_proposals` to see whether a plan suggested earlier was applied.

## What to cover

- **Result.** Income, spending and what is left (`income - spent`), with the savings rate.
- **Plan and fact.** When the month had a plan: spending against `plan`; income against `income_plan` when `income_plan_is_custom` is true; the savings plan, `saved` against `amount` (`percent` of the income plan). `saved` is how much the emergency fund grew that month.
- **Essential and optional.** `essential_split`: essential spending (rent, utilities, loans), optional spending (cafes, shopping, entertainment), and spending with the flag unset.
- **Limits.** Categories with `over_limit: true`, with the limit and the overspend.
- **Changes.** The three categories that changed most from the month before, in money. Skip categories below 2% of the month's spending.
- **Largest expenses.** The top three from `largest_expenses`.
- **Recurring.** `total` and `count` in `recurring`, and whether they grew.
- **Rental properties.** When `rentals` is present, the month's rent, rental costs and net income.
- **Emergency fund and investments.** In two lines at most: the month's change in the emergency fund (`get_cushion`, `history`) and in investments (`get_investments`, `history`), and the month's passive income (`get_passive_income`). Skip what the user doesn't keep in 1Capital.

## Watch for

- In the current month, `spent` includes payments scheduled later in the month. Call it "so far", use `spent_to_date` for what has happened and `scheduled` for what is still due.
- Every month has its own `currency`. When two months differ, don't subtract their amounts: compare percentages, or say the budget currency changed.
- In the current month, `daily_average` counts only the days that have passed.

## Adjust the plan

Suggest at most three changes for the coming month, each with a number: a limit at its usual level for a category that keeps going over, or where to cut instead; a lower limit where spending stays far below it; a limit for a category with regular spending and none (the plan is the sum of the limits, so spending without one eats into it); a savings percent that fits what was actually saved. When the user agrees, send the changes with `propose_plan` (the current month, a one-sentence `note`) and say that a card appears on the Budget screen of 1Capital, where nothing changes until they tap Apply. If the app is too old for it, give the numbers to set in Budget → Plan. For a plan from scratch, use money-plan.

## Write

- Reply in the user's language and keep category names as the user wrote them.
- Open with a two-sentence verdict, then short sections. Use a table only to compare categories between months.
- When a number looks surprising, explain it in plain words with the user's data.
- End with the plan changes as one offer, such as "Raise Groceries to 40,000 and lower Cafes to 8,000: send it to the app?". No generic advice and no investment advice.
