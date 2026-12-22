---
name: money-plan
description: Build a budget plan from the user's real spending in 1Capital and send it to the app, where the user applies it with one tap. Use for the first look after connecting, such as "look at my finances" or "where do I start?", and when the user asks to make a budget or a plan, set or change category limits, or decide how much to save each month.
---

# Money plan

The user shouldn't have to invent limits. Read three months, name what matters most, suggest a plan from the real numbers, agree on it in the chat, and send it to the app. Nothing changes until the user taps Apply there.

## Gather

1. Call `get_overview`: `last_sync`, the current month's `plan`, `income_plan`, `savings_plan`, and `cushion`. If the data is old, say so first.
2. Call `list_months`, then `get_month_summary` for each of the last three complete months: `income`, `spent`, and `by_category` with each category's `total` and current `limit`.
3. Call `list_recurring` for the current month: fixed payments and subscriptions.
4. Call `search_expenses` for the last complete month with `sort: "amount_desc"` and `limit: 500`, to spot possible duplicates.
5. Call `get_cushion` when `cushion` shows a gap.

## Name what matters

At most three things, the most money first, each with its number: a category far above its limit or its usual level; spending above income; possible duplicates (the same name and amount on the same day: "looks like a duplicate", not a verdict); subscriptions and their yearly cost; the emergency fund gap (`gap_to_target`); a savings plan not met (`saved` below `amount`).

## Suggest the plan

- **Limits.** The plan is the sum of the limits, and the app compares it with all spending, so a category without a limit eats into the plan. Give every category with regular spending a limit: the median of the three months (a month without spending counts as 0), rounded to two significant figures (12,340 becomes 12,000). Fixed payments such as rent or loans get their actual amount. A one-off, such as a trip, gets no limit: mention it as something to save for. A limit on a category with no spending in three months can go (limit 0). Use category names exactly as `get_month_summary` gives them.
- **Savings.** A percent of income the user can actually meet: what was left after spending in those months as a share of income, within the app's guidance of 10 to 20%. If less than 10% was left, suggest what fits now and say 10% is the next step.
- **Check the sum.** The limits plus the savings must fit in the income (`income_plan` when the user set their own). If they don't, show the gap and ask where to cut, starting with optional categories.
- **Show it** as a table with the category, its three-month median, the current limit and the suggested one, then the savings percent and its amount.

## Agree, then send

1. Ask whether to send the plan to the app, and change what the user wants changed. Call `propose_plan` only after a clear yes.
2. `propose_plan` takes `limits` as `{category, limit}` (0 removes a limit), `savings_percent` (0 to 30), `income_plan` only when the user wants to plan from a fixed income (0 plans from the budget's actual income), `month` (the current month, or the next one when this one is nearly over) and a `note`, one sentence in the user's language under 300 characters.
3. Tell the user that a card with the plan appears on the Budget screen of 1Capital the next time the app is open, and nothing changes until they tap Apply. A newer suggestion replaces one they haven't answered.
4. If the app is too old for the card, give the numbers to set in Budget → Plan. If a category is unknown, use the names the error lists. If the plan matches the current one, say there's nothing to change.
5. Later, `list_plan_proposals` shows whether the user applied it (`applied`), declined it (`declined`) or hasn't answered yet (`waiting_for_user`).

## Write

- Reply in the user's language, keep category names as written, and round amounts to whole units.
- Open with the three things that matter, then the plan table, then one question: send it to the app?
- No investment advice. The connector can't move money or change the plan without the user's tap. Don't pass these figures to other people or apps unless the user explicitly asks.
