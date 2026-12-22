---
name: money-alerts
description: Decide whether anything in the user's 1Capital finances needs their attention right now. Use for proactive or scheduled checks, and when the user asks to be told when something happens with their budget, payments, debts, emergency fund or investments, such as a category over its limit, a payment due tomorrow that an account won't cover, a possible duplicate charge, a large expense, an overdue debt, a big move in the portfolio or rent that hasn't arrived.
---

# Money alerts

An alert is worth sending only when the user would want to know now. Most checks should end with nothing to report.

## Thresholds

Use the thresholds the user gave. Otherwise use these:

- a spending category at 90% of its limit, and again when it's over;
- a recurring payment due tomorrow;
- tomorrow's recurring payments from one account adding up to more than its balance;
- a possible duplicate: two expenses with the same name and amount on the same day, or two recurring payments in the same category on the same date with the same amount or name, leaving out small everyday amounts;
- a recurring payment that costs more than last month (same name, higher amount);
- a debt overdue, or due within three days, either way;
- the savings plan not met five days after the main income (the largest income in `list_recurring`);
- an expense since the last check that is at least three times the usual amount for its category;
- the portfolio down or up 5% or more since the previous day, or one holding 10% or more;
- the emergency fund dropping below one month of spending, or reaching its goal;
- rent from a property not received by the tenth day of the month;
- no sync from the app for three days.

## Check

1. `get_overview`: sync freshness, plan, `savings_plan`, cushion, `debts` and investments.
2. `get_month_summary` for the current month: categories close to or over their limit.
3. `list_recurring` for this month and the month before: payments due tomorrow, incomes, and payments that went up.
4. `list_accounts` when payments are due tomorrow: each paying account's `balance`, compared in the account's currency.
5. `search_expenses` since the last check, `sort: "amount_desc"`: large expenses and possible duplicates.
6. `list_debts` when `overdue` or `due_within_7_days` in `debts` is above zero.
7. `get_investments` when `day_change_pct` in `investments` crosses the threshold, for `top_movers`.
8. `list_rentals` after the tenth day of the month, when there are rented properties.

## Report

- When nothing crosses a threshold, send nothing, or one line saying all is in order if the user asked for a reply either way.
- Otherwise, one line per alert with the number and what it's measured against, most urgent first, in the user's language, with the step when there is a clear one: "Rent of 45,000 goes from the Visa tomorrow, which has 41,000: top it up by 4,000."
- For duplicates, say "looks like a duplicate", don't assert it.
- Don't repeat an alert the user has already seen today.
- Facts only: no investment advice and no trade suggestions. A check only reads: don't add or remove expenses during it. The connector can't move money. Don't pass these figures to other people or apps unless the user explicitly asks.
