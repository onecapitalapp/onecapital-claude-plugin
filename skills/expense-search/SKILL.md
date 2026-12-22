---
name: expense-search
description: Find specific expenses in the user's 1Capital budget. Use when the user asks how much they spent on something, when they last paid for something, what a charge was, what a subscription or a place costs them over time, or wants purchases listed by place, category, account, amount or date.
---

# Expense search

## Search

1. Turn the question into filters for `search_expenses`:
   - `from`, `to`: a date `YYYY-MM-DD` or a month `YYYY-MM`, both inclusive
   - `query`: text in the expense's name, category, account or rental property, case-insensitive
   - `category`: an exact category name
   - `min_amount`, `max_amount`: in `amount_base`, the month's budget currency
   - `essential`, `recurring`: true or false
   - `sort`: `date_desc` (the default), `date_asc` or `amount_desc`
   - `limit`: up to 500 rows (100 by default)
2. Names are the user's own words, often in Russian. If a search finds nothing, try again with a shorter word stem (`такс` finds `такси`), another spelling or language (`Яндекс`, `Yandex`), or the category instead of a name.
3. To learn the exact category names, call `spending_breakdown` with `group_by: "category"` for the period.
4. For "how much a month on X", call `spending_breakdown` with `group_by: "month"` and the same `query` or `category`.
5. For subscriptions and regular bills, call `list_recurring` for the month, or search with `recurring: true`.

## Answer

- Answer the question first: the total, the number of expenses, the last date. Then list at most ten rows: date, name, amount and account.
- `amount` is in the expense's own currency and `amount_base` in the month's budget currency. Show `amount`, and add `amount_base` when the currencies differ.
- `totals` has one entry for each budget currency. When there are several, give each one; don't add them up.
- When `matches` is greater than `shown`, say how many more there are and offer to narrow the search.
- Reply in the user's language.
- `pending_expenses` are expenses added from Claude that wait for the 1Capital app to be open. They aren't in the totals: mention them separately.
- To record a new expense or take back one added from Claude, use the `add-expenses` skill. Any other expense can be changed only in the 1Capital app.
