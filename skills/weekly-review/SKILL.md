---
name: weekly-review
description: Weekly review of the user's 1Capital budget, with the last seven days against the seven before, a month-end forecast by category and the payments of the week ahead. Use for a scheduled weekly check-in, and when the user asks how their week went, where their money went this week, or what to watch next week.
---

# Weekly review

## Gather

1. Call `get_overview`: `today`, `last_sync`, `current_month` (`plan`, `spent`, `spent_to_date`, `left_by_plan`, `days_passed`, `days_in_month`) and `cushion`. If `last_sync` is more than a day old, say the week may be incomplete.
2. Call `spending_breakdown` with `group_by: "category"` for the last seven days (six days before `today` through `today`) and for the seven days before them.
3. Call `get_month_summary` for the current month: `by_category` with `total` and `limit`.
4. Call `spending_breakdown` with `group_by: "category"` from the 1st of the month through `today`: what each category has spent so far.
5. Call `list_recurring` for the current month, and for the next one when the coming week crosses into it: the recurring payments made so far, by category, and the payments of the next seven days.

## Work it out

- **The week**: the total against the week before, in money and percent; the three biggest categories and the biggest change. Don't add up amounts in different currencies.
- **Month-end forecast** for each category with a limit: its `total` from `get_month_summary` (scheduled payments included) plus its daily pace times the days left, `days_in_month - days_passed`. The pace is the category's spending so far minus its recurring payments already made, divided by `days_passed`. Do the same for the whole month against `plan`.
- **Going over**: for each category whose forecast is above its limit, the daily amount that keeps it within, `(limit - total) / days left`, or that it is already over and by how much.
- **Next seven days**: recurring payments with dates and amounts, largest first.
- **Emergency fund**: one line, in `cushion`, `months` against `target_months`, and the gap.
- **Surprises**: when a category jumped, name the expense behind it (`search_expenses` for that category and week, `sort: "amount_desc"`).

## Write

- Open with one sentence: the week's total against the week before, and whether the month is heading over or under the plan.
- Then at most five bullets: top categories, forecasts that go over, payments ahead, the emergency fund.
- End with one next step with a number, such as "Keep cafes under 900 a day until the 31st to stay within the limit", and offer to remind the user midweek or to adjust the limits (money-plan).
- Reply in the user's language, keep category names as written, and round to whole units.
- A weekly check-in only reads: don't add expenses or send a plan unless the user asks. The connector can't move money. Don't pass these figures to other people or apps unless the user explicitly asks.
