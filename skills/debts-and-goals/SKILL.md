---
name: debts-and-goals
description: Report on money the user lent or borrowed and on what they save for, from 1Capital. Use when the user asks who owes them, what they owe and when it's due, which debts are overdue, or how their goals or "Dreams" are going and how much to set aside for them.
---

# Debts and goals

## Gather

1. Call `list_debts`. `owed_to_me` is money the user lent, `i_owe` money they borrowed, and `tenant_deposits` deposits they hold and will return. Each has `count`, `total_display` in `display_currency`, and `items` sorted by `due`, with `name`, `amount` and `currency`, `since`, `due`, and `overdue_days` or `due_in_days`.
2. Call `list_goals`: each goal's `target`, `saved`, `left`, `progress_pct` and `done` in the goal's `currency`, and with a target date, `due`, `months_left` and `per_month_needed`.
3. Call `get_overview` for `savings_plan` when you compare goals with what the user sets aside.
4. If a tool says the app hasn't synced debts or goals yet, say they appear after the user updates and opens 1Capital. Loans and credit cards are accounts, not debts (`list_accounts`).

## Decide what matters

- Overdue first (`overdue_days`), then due within seven days (`due_in_days`), then the rest by date, both ways: money to get back and money to pay.
- Debts without a due date: mention the oldest by `since`.
- Tenant deposits only when the user asks about them or one is due.
- Goals: saved against the target, and with a date, whether `per_month_needed` fits. Add up `per_month_needed` across goals and compare it with `amount` in `savings_plan` when the currencies match.
- A goal that is `done` gets one line.

## Write

- Lead with the answer: the totals each way, then what's overdue or due soon, at most five lines. Then one line per goal.
- End with one next step with a number, such as "Remind Alex about the 5,000, which is 12 days overdue" or "Set aside 8,000 this month for Vacation to stay on schedule". Offer to draft a reminder for the user to send themselves, or to remind the user.
- Names of people and goals are the user's words: keep them as written. Reply in the user's language and round to whole units.
- Never contact anyone, and don't pass these figures to other people or apps unless the user explicitly asks. The connector can't move money or change debts and goals; they are edited in the app.
