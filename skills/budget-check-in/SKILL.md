---
name: budget-check-in
description: Short check-in on the user's money in 1Capital: budget, emergency fund and investments. Use for a morning brief or a daily or weekly check-in, and when the user asks how their budget or spending is going, whether they're on track this month, which payments are coming up, or what in their money needs attention today.
---

# Budget check-in

A check-in answers one question: does anything in the user's money need their attention now? It should take ten seconds to read.

## Gather

1. Call `get_overview`. It returns `today`, `last_sync`, the current month (`current_month`), the previous month up to the same day (`previous_month`), the accounts total, the emergency fund (`cushion`) and investments (`investments`).
2. If `current_month` is null, or `last_sync` is more than two days before `today`, say the figures may be out of date and suggest opening the 1Capital app so it syncs. Still report what there is.
3. Call `list_recurring` for the current month. Keep the expenses dated from `today` through three days later.
4. For a morning brief, call `search_expenses` with `from` and `to` set to yesterday's date and `sort: "amount_desc"` to see yesterday's spending.
5. Call `get_month_summary` only when you need the categories over their limit: the `by_category` items with `over_limit: true`.
6. Call `get_investments` only when `investments.day_change_pct` is 2% or more either way, to name the holdings behind the move (`top_movers`).

## Decide what matters

- **Pace.** Compare `spent_to_date` with `previous_month.spent_by_same_day`. Mention it only when the difference is more than about 10%.
- **Plan.** When `plan` is set, `left_by_plan` is what is left of it after every payment of the month, scheduled ones included. Divide it by the days left (`days_in_month - days_passed + 1`) for a daily amount. When `left_by_plan` is negative, the plan is already exceeded: say by how much.
- **Scheduled payments.** `spent` includes payments dated later in the month. Never present `spent` as money already gone: `spent_to_date` is what has happened and `scheduled` is still due.
- **Limits.** Name each category over its limit and by how much.
- **Coming up.** Recurring payments in the next three days, with the amount and the account.
- **Unusual.** An expense from yesterday that is several times what that category usually costs.
- **Investments.** One line when the portfolio moved 2% or more since the previous day (`day_change`, `day_change_pct`), with the one or two holdings that moved most. Skip smaller moves in a daily brief.
- **Emergency fund.** In a weekly check-in, one line with `cushion.months` against `cushion.target_months` and the gap. In a daily brief, mention it only when it's below one month of spending.

## Write

- Reply in the user's language. Category and expense names are the user's own words: keep them as written.
- Lead with the one thing that matters most, then at most five short bullets. When nothing needs attention, say so in one sentence with what is left by plan, or after income when there is no plan.
- Show budget amounts in the month's `currency`, and cushion and investment amounts in `display_currency`, rounded to whole units.
- Report, don't lecture, and give no investment advice: no buy, sell or hold suggestions and no price predictions.
- The connector is read-only. Don't say you changed the budget, and don't move money.
- Don't pass these figures to other people, apps or services unless the user explicitly asks you to.
