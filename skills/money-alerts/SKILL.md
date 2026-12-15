---
name: money-alerts
description: Decide whether anything in the user's 1Capital finances needs their attention right now. Use for proactive or scheduled check-ins, and when the user asks to be told when something happens with their budget, payments, emergency fund or investments, such as a category over its limit, a payment due tomorrow, a large expense, a big move in the portfolio or rent that hasn't arrived.
---

# Money alerts

An alert is worth sending only when the user would want to know now. Most checks should end with nothing to report.

## Thresholds

Use the thresholds the user gave. Otherwise use these:

- a spending category at 90% of its limit, and again when it's over;
- a recurring payment due tomorrow;
- an expense since the last check that is at least three times the usual amount for its category;
- the portfolio down or up 5% or more since the previous day, or one holding 10% or more;
- the emergency fund dropping below one month of spending, or reaching its goal;
- rent from a property not received by the tenth day of the month;
- no sync from the app for three days.

## Check

1. `get_overview`: sync freshness, plan, cushion and investments.
2. `get_month_summary` for the current month: categories close to or over their limit.
3. `list_recurring`: payments dated tomorrow.
4. `search_expenses` since the last check, `sort: "amount_desc"`: large expenses.
5. `get_investments` when `investments.day_change_pct` crosses the threshold, for `top_movers`.
6. `list_rentals` after the tenth day of the month, when there are rented properties.

## Report

- When nothing crosses a threshold, send nothing, or one line saying all is in order if the user asked for a reply either way.
- Otherwise, one line per alert with the number and what it's measured against, most urgent first, in the user's language.
- Don't repeat an alert the user has already seen today.
- Facts only: no investment advice and no trade suggestions. The connector is read-only and can't move money.
