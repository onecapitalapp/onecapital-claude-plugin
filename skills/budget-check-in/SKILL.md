---
name: budget-check-in
description: Quick daily check-in on the user's money in 1Capital, covering today's limit, payments today and tomorrow, and anything that needs attention. Use for a morning brief or a daily check-in, and when the user asks how their budget is doing, how much they can spend today, whether they're on track this month, or which payments are coming up.
---

# Budget check-in

A check-in answers one question: does anything in the user's money need their attention today? It should take ten seconds to read and end with one thing to do. For a weekly check-in, use weekly-review; in the evening, evening-wrap-up.

## Gather

1. Call `get_overview`: `today`, `last_sync`, `today_limit`, the current month (`current_month`), the previous month up to the same day (`previous_month`), the emergency fund (`cushion`), `debts` and `investments`.
2. If `current_month` is null, or `last_sync` is more than two days before `today`, say the figures may be out of date and suggest opening the 1Capital app so it syncs. Still report what there is.
3. Call `list_recurring` for the current month: payments dated from `today` through three days later, and incomes dated in the last three days.
4. For a morning brief, call `search_expenses` with `from` and `to` set to yesterday's date and `sort: "amount_desc"`.
5. When a payment is due today or tomorrow, call `list_accounts` for the balance of the account it's paid from.
6. Call `get_month_summary` only for the categories over their limit (`over_limit: true`), and `get_investments` only when `day_change_pct` in `investments` is 2% or more either way, for `top_movers`.
7. In a daily brief, if a calendar tool is available, read today's events.

## Decide what matters

- **Today's limit.** `limit` in `today_limit`, and `left` there once something was spent today. When it's null, estimate it: `left_by_plan` (without a plan, `left_after_income`) divided by the days left including today, `days_in_month - days_passed + 1`. When it looks surprisingly small, explain it in one phrase from the data: "small because the rent of 45,000 on the 25th is already counted". When the plan is used up, say 0 for today, by how much the plan is exceeded, and that the new limit starts on the 1st.
- **Pace.** Compare `spent_to_date` with `spent_by_same_day` in `previous_month`; mention it only when the difference is more than about 10%. Never present `spent` as money already gone: `scheduled` is still due.
- **Payments today and tomorrow.** Amount and account. Add up the ones from the same account and compare them with its `balance` in the account's currency; say when it doesn't cover them and by how much. Payments later in the next three days get one line.
- **Possible duplicates.** Two expenses yesterday with the same name and amount, or two recurring payments in the same category on the same date with the same amount or name. Say "looks like a duplicate", don't assert it. Skip small everyday amounts.
- **Calendar.** Today's events that usually cost money (a dinner out, a birthday, a trip, tickets), in one line against today's limit.
- **Savings plan.** In the three days after an income, one line from `savings_plan`: `amount` and how much is `saved`.
- **Limits and debts.** Each category over its limit and by how much; in `debts`, `overdue` or `due_within_7_days` when above zero.
- **Waiting.** `pending_expenses` were added from Claude and count once the 1Capital app is open: one line.
- **Unusual.** An expense from yesterday several times what its category usually costs.
- **Investments.** One line when the portfolio moved 2% or more since the previous day (`day_change`, `day_change_pct`), with the one or two holdings that moved most.
- **Emergency fund.** Only when it's below one month of spending.

## Write

- Reply in the user's language. Category and expense names are the user's own words: keep them as written.
- Lead with the one thing that matters most, then at most five short bullets. When nothing needs attention, say so in one sentence with today's limit.
- End with one concrete next step with a number, such as "Keep cafes under 1,200 a day until the 31st to stay within plan", and offer to do it or to remind the user, rather than an open "anything else?". With no plan for the month, the step can be making one (money-plan).
- Show budget amounts in the month's `currency`, today's limit in the `currency` of `today_limit`, and cushion and investment amounts in `display_currency`, rounded to whole units.
- Report, don't lecture, and give no investment advice: no buy, sell or hold suggestions and no price predictions.
- A check-in only reads: don't add or remove expenses, send a plan, write to the calendar, or move money.
- Don't pass these figures to other people, apps or services unless the user explicitly asks you to.
