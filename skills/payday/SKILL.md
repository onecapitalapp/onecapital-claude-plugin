---
name: payday
description: Split an income that just arrived into a ready plan with amounts, from the user's 1Capital budget. Use when the user says they got paid or an income came in, or asks how to divide it, how much to set aside, or how much they can spend each day until the next payday.
---

# Payday

Give a ready split with amounts, not questions. The user moves the money in their bank; the connector never moves money.

## Gather

1. Call `get_overview`: `today`, `last_sync`, `today_limit`, `current_month` with `savings_plan`, and `cushion`.
2. The income: the amount the user named, or the latest entry dated up to `today` in `incomes` from `get_month_summary`. If the app hasn't synced it yet, ask for the amount.
3. The next income: the next date after `today` in `incomes` from `list_recurring`. If none is left this month, assume the same day next month as this month's and say it's an estimate.
4. Payments until then: `list_recurring` expenses dated after `today` and before the next income. When that crosses into next month, use next month's `list_recurring` if it has data, otherwise this month's payments on the same days.

## Split

In this order, each with its amount:

1. **Obligatory payments** until the next income: the total, and the two or three largest with their dates.
2. **Savings plan**: in `savings_plan`, `amount - saved`, when it's above zero. `saved` is how much the emergency fund grew this month, so the app counts this as done once the money is on the emergency fund accounts.
3. **Emergency fund**: when `gap_to_target` in `cushion` is above zero, say how much of the gap the savings close and what remains to the goal; with an agreed program (money-programs), use its step per income. Don't count the same money twice.
4. **Free to spend**: the income minus the lines above, divided by the days until the next income, as an amount per day. Compare it with today's limit (`limit` in `today_limit`): if it's lower, say the plan is tight for this pay period; if it's higher, the plan's daily limit still applies and the difference is a buffer.

When the income doesn't cover the first two lines, say so plainly and show what's missing.

## Write

- Lead with the split as a short list with amounts, then the daily amount until the next income and its date.
- Say that the user moves the money themselves.
- End with one next step with a number, such as "Move 22,500 to the emergency fund today", and offer to remind the user or to check the split on the next payday.
- Reply in the user's language, keep names as written, and round to whole units.
- No investment advice: don't suggest products, banks or where to invest. Don't pass these figures to other people or apps unless the user explicitly asks.
