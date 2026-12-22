---
name: money-programs
description: Run a money program with the user over several weeks, with a target, a step per income or per week, and regular check-ins measured from their 1Capital data. Use when the user wants to reach a target over time rather than get a one-off answer, such as building an emergency fund in N months, staying within the plan until the end of the month, cleaning up subscriptions, paying back debts or getting lent money back, or saving for a goal by a date, and for the check-ins of such a program.
---

# Money programs

A program turns a target into a step the user can follow, then checks it against the data at every check-in. The user moves the money; the connector never does, and the next check-in sees the result.

## Set it up

Agree on the target, the deadline and the step, with numbers from the data:

- **Emergency fund in N months.** `get_cushion`: `gap_to_target`, or for another number of months, those months times `monthly_expenses` minus `value`. The step is the gap divided by N per month, split by the incomes in a month (`list_recurring`, `incomes`) and per week (divided by 4.3). If that's more than the user usually has left after spending (`income - spent` in `list_months`, last three months), say so and suggest a longer N, or the 3-month goal first.
- **Stay within the plan this month.** `get_overview`: `left_by_plan` divided by the days left is the daily amount. `get_month_summary`: for each category with a limit, `limit - total` divided by the days left. Name the one or two categories most at risk.
- **Clean up subscriptions.** `list_recurring` for this month and `search_expenses` with `recurring: true` over three months: each subscription with its monthly and yearly cost (times 12), the ones that went up, and the ones that look duplicated. The user cancels them with the provider and removes them in the app. The target is the yearly amount saved.
- **Pay back or get back debts.** `list_debts`: for `i_owe`, by `due`, what to set aside per income to pay each on time; for `owed_to_me`, overdue first, a date to ask by. Offer to draft a short reminder that the user sends themselves.
- **A goal by a date.** `list_goals`: `left`, `months_left` and `per_month_needed`.

Show what the step leaves for spending per day, so the user can judge whether it's realistic.

## Check-ins

- Suggest a rhythm: after each income and once a week, or every morning for staying within the plan. If you can create scheduled tasks or add to the user's morning brief, offer to set them up; otherwise, tell the user what to ask and when.
- Write the program's numbers into the check-in's instructions (target, start date, starting value, step, deadline), so each check-in can measure progress without the original chat.
- At each check-in, measure from the data, not from memory: where the number is now, where it should be by today on a straight line from the start to the target, how far ahead or behind, and the step for the coming week.
- When the program is behind at two check-ins in a row, offer to change the step or the deadline.
- When the target is reached or the user stops, say what was achieved in numbers and end the check-ins.

## Write

- Reply in the user's language, keep names as the user wrote them, and round to whole units.
- A check-in is two or three lines: progress, ahead or behind, and one next step with a number.
- No investment advice: don't suggest where to keep or invest the money. The connector can't move money, and Claude doesn't cancel subscriptions or contact anyone. Don't pass these figures to other people or apps unless the user explicitly asks.
