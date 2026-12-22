---
name: net-worth-review
description: Review the user's capital (net worth) in 1Capital, across budget accounts, emergency fund, investments, real estate and debts. Use when the user asks how much they have in total, how their capital or net worth changed, how it's split, or wants a monthly or quarterly review of their whole financial picture rather than just the budget.
---

# Net worth review

## Gather

1. Call `get_net_worth`: `capital`, `sections` with their shares, and `history` of the emergency fund and investments by month. All amounts are in `display_currency`. When `computed_from_accounts` is true, the app didn't send its own totals and the figure is assembled from accounts, the fund, investments and properties: say it may differ slightly from the app.
2. Call `get_overview` for the current month's income and spending.
3. Call `get_passive_income` for the last twelve months.
4. Call `get_cushion` and `get_investments` when a section changed noticeably and you need to explain why.
5. Call `list_debts` when there is a debts section or the user asks about it: who owes whom, how much, and what is overdue or due soon.

## What to cover

- **Total.** Capital and how it's split between sections.
- **Change.** How the emergency fund and investments changed over the last month and the last twelve months, from `history`.
- **Where it came from.** For the last complete month, money left after spending (income minus spending) next to the change in the fund and investments. A rise in investments with little saving usually means prices moved: say so when the numbers show it.
- **Passive income.** The monthly average and the share of spending it covers.
- **Emergency fund.** Months covered against the goal.
- **Debts.** When there are any, what the user is owed and owes, with what is overdue.

## Write

- Reply in the user's language. Open with a two-sentence summary, then short sections; use a table only for sections and their shares.
- Round amounts to whole units. When a change looks surprising, explain it in plain words with the user's numbers.
- No investment advice: no suggestions to buy, sell or rebalance holdings. The connector can't move money.
- End with one next step with a number from the budget side, such as the emergency fund gap per month or a debt to collect, and offer to set it up as a program (money-programs) or to remind the user. Never a step about buying or selling investments.
