---
name: can-i-afford
description: Decide whether the user can afford a purchase with their 1Capital budget and show what it does to the rest of the month. Use when the user asks "can I buy X for Y?", "can I afford it?", "should I wait until payday?", or how a purchase would change their daily limit.
---

# Can I afford it?

Answer first, **yes**, **yes, but** or **better wait**, then show the effect with the user's numbers.

## Gather

1. The price, from the user; ask if they didn't give one. If it's in another currency than the budget, say the conversion is approximate.
2. Call `get_overview`: `today`, `last_sync`, `today_limit` and `current_month` (`plan`, `left_by_plan`, `left_after_income`, `days_passed`, `days_in_month`).
3. Call `get_month_summary`: the category the purchase belongs to, its `limit` and `total`, and the categories with room left (`limit - total`, and `unused_limits`).
4. Call `list_recurring`: the next income in `incomes` dated after `today`, and the payments due before it.
5. For a large purchase, call `list_accounts`: the money on accounts with `cushion: false` against the price plus the payments due before the next income.

## Work it out

- **Days left**, including today: `days_in_month - days_passed + 1`.
- **After the purchase**: `left_by_plan - price` (without a plan, `left_after_income - price`), and the new daily amount, that divided by the days left, next to today's limit (`limit` in `today_limit`; when it's null, `left_by_plan` divided by the days left).
- **Category**: whether the price fits in its category's room; if not, which category has room to cover it.
- **Yes**: it fits in `left` in `today_limit` or in the category's room, and what is left by plan stays above zero.
- **Yes, but**: it fits in what is left by plan, but the daily amount drops noticeably. Give the new daily amount and where the room comes from.
- **Better wait**: what is left by plan would go below zero, or the accounts don't cover the price together with the payments due before the next income. Say until when: the next income date, or the 1st, when the new month's plan starts.
- The emergency fund is for emergencies, not purchases: never count it as money for this. Don't suggest borrowing.
- When the price is more than what is left this month, offer to save for it instead: the price divided by the months it takes gives the amount per month (money-programs).

## Write

- First line: the answer and the reason, such as "Yes, but after 12,000 for the headphones you'll have 2,000 a day until the 31st instead of 3,300."
- Then two or three lines with the numbers.
- End with one next step with a number, and offer to record the purchase when the user makes it (add-expenses) or to remind them on payday.
- Reply in the user's language, keep category names as written, and round to whole units.
- This is about the user's own budget: no investment or credit advice. The connector can't move money. Don't pass these figures to other people or apps unless the user explicitly asks.
