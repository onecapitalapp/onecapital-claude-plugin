---
name: explain-numbers
description: Explain where a figure in the user's 1Capital budget comes from, using their own numbers. Use when the user asks why a number is what it is, such as why today's limit is so small, zero or negative, why the plan shows overspending, how "left by plan" is counted, why the savings plan shows nothing saved, or why the emergency fund covers so few months.
---

# Explain a number

The user sees a number and can't tell where it comes from. Show the calculation in two to four lines with their numbers, name what drives it, and end with one step.

## Gather

1. Call `get_overview`: `today`, `last_sync`, `today_limit`, `current_month` (`plan`, `spent`, `spent_to_date`, `scheduled`, `left_by_plan`, `income`, `left_after_income`, `savings_plan`, `days_passed`, `days_in_month`) and `cushion`.
2. Call `get_month_summary` for the month: `by_category` with `limit` and `over_limit`, and `largest_expenses`.
3. Call `list_recurring`: payments dated after `today`. They already count in `spent`.
4. For possible duplicates, call `search_expenses` for the month with `sort: "amount_desc"` and `limit: 500`.
5. For the emergency fund, call `get_cushion`.

## How the app counts

- **Today's limit with a plan** (`basis: "plan"` in `today_limit`): what is left of the plan, `plan - spent` with scheduled payments included, divided by the days left including today, `days_in_month - days_passed + 1`. In `today_limit`, `left` is what remains of it after today's one-off spending (`spent`), and `over_by` is how far today went over.
- **Today's limit without a plan** (`basis: "income"`): what is left of the month's income after spending, scheduled payments and the share kept for the savings plan, divided by the days left. A shortfall carried over from earlier months lowers it too.
- **When `today_limit` is null**, the app hasn't counted it today: use `left_by_plan` (without a plan, `left_after_income`) divided by the days left including today, and call it an estimate.
- **Left by plan**: `plan - spent`. `spent` includes payments dated later this month (`scheduled`), so rent due on the 25th is subtracted already.
- **Over the plan**: `left_by_plan` below zero, by that amount, with the categories that have `over_limit: true` and by how much.
- **Savings plan**: `percent` of the income plan gives `amount`. `saved` is how much the emergency fund grew this month, so money put into investments, or taken out of the fund, doesn't show there.
- **Emergency fund months**: `value / monthly_expenses` from `get_cushion`. Holdings that must be sold first (`not_counted`) don't count.

## Find what drives it

Name the one or two reasons with the most money behind them: large scheduled payments already counted, categories over their limit, a large one-off expense, few days left in the month, income that hasn't arrived yet (income basis), or a possible duplicate, meaning two expenses with the same name and amount on the same day. Say "looks like a duplicate", don't assert it.

## Write

- Two to four lines with the user's numbers, for example "plan 120,000 - spent and scheduled 111,500 = 8,500 left; 8,500 / 10 days = 850 a day", then the reason in plain words: "it's small because the rent of 45,000 on the 25th is already counted".
- When the plan is used up, say today's limit is 0, by how much the plan is exceeded, and that the new limit starts on the 1st. Don't show a negative daily limit, and don't promise the plan can be won back by not spending for a few days.
- If your result differs from the app's, the app's figure is the one to go by; the data is as of `last_sync`.
- End with one next step with a number, such as "Keep cafes under 300 a day until the 31st" or "If the second 'Netflix 999' on the 12th is a duplicate, delete it in the app and your limit goes up by 100 a day". Offer to do it or to remind the user.
- Reply in the user's language, keep category and expense names as written, and round to whole units.
- Expenses made in the app can be changed only in the app; Claude can take back only those it added (add-expenses). Don't pass these figures to other people or apps unless the user explicitly asks.
