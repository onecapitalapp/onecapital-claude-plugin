---
name: evening-wrap-up
description: End-of-day wrap-up of the user's spending in 1Capital, covering today against today's limit, tomorrow's limit and payments, and spending not recorded yet. Use for a scheduled evening check-in, and when the user asks how their day went with money, what they spent today, or what tomorrow looks like.
---

# Evening wrap-up

Three to five lines: how today went against today's limit, what tomorrow brings, and anything to do tonight.

## Gather

1. Call `get_overview`: `today`, `last_sync`, `today_limit`, `current_month` (`left_by_plan`, `left_after_income`, `days_passed`, `days_in_month`) and `pending_expenses`.
2. Call `search_expenses` with `from` and `to` set to `today` and `sort: "amount_desc"`: today's spending.
3. Call `list_recurring` for the current month, or for the next month on the last day of the month: payments dated tomorrow.
4. When something is due tomorrow, call `list_accounts` for the balance of each account the payments come from.

## Work it out

- **Today**: in `today_limit`, `spent` against `limit`, and `over_by` when it's above zero. When `today_limit` is null, use the total of today's expenses against `left_by_plan / (days_in_month - days_passed + 1)`, as an estimate.
- **Tomorrow's limit, roughly**: what is left, `left_by_plan` (without a plan, `limit` in `today_limit` times the days left including today), divided by the days left after today, `days_in_month - days_passed`. On the last day of the month, say that tomorrow the new month's plan starts.
- **Due tomorrow**: each payment with its amount. Add up the ones paid from the same account and compare them with its `balance` in the account's currency; skip the check when the currencies differ. Say when the balance falls short and by how much.
- **Nothing recorded**: if `last_sync` is from today and there are no expenses today, ask gently whether there was cash spending and offer to add it (add-expenses). If the app hasn't synced today, say today's spending isn't visible yet: Claude sees only what the app uploaded the last time it was open.
- **Surprises**: when tomorrow's limit is much lower than today's, say why in one phrase from the data, such as "because of the 8,000 dinner tonight".

## Write

- Three to five short lines, most important first: "Today 2,300 of 2,000, so 300 over. Tomorrow about 1,900. Rent of 45,000 goes from the Visa tomorrow and it has 41,000: top it up by 4,000 tonight."
- End with one next step with a number, or say all is fine when nothing needs doing, rather than an open "anything else?".
- Reply in the user's language, keep expense names as written, and round to whole units.
- An evening check-in only reads: add expenses only when the user replies with them. The connector can't move money. Don't pass these figures to other people or apps unless the user explicitly asks.
