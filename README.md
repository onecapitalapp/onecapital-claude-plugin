# OneCapital for Claude

Bring your money from the 1Capital app into Claude, Claude Duet and Cowork: your budget, emergency fund, debts, goals and investments. Claude doesn't stop at the numbers: it tells you what you can spend today and why, wraps up your day and week, answers "can I afford it?", splits your paycheck, builds a budget plan from your real spending and runs multi-week money programs with you, ending with one concrete next step instead of leaving you to work out what to ask. It also records expenses right from the chat when you ask.

## What's inside

- **OneCapital connector**: access to what your 1Capital app syncs: expenses, income, category limits, today's limit and the savings plan, accounts, your emergency fund and its goal, debts and goals, investment holdings with profit or loss and the day's change, passive income, capital by section and rental properties. It can also add expenses and suggest a budget plan when you ask.
- **Skills for your day, week and month**:
  - `budget-check-in`: a quick daily status for your morning brief: today's limit and why it is what it is, payments today and tomorrow and whether the account covers them, possible duplicate charges, today's events that usually cost money, categories over their limit and big moves in your portfolio.
  - `evening-wrap-up`: how today went against today's limit, roughly what tomorrow's limit will be, tomorrow's payments, and a nudge to add cash spending.
  - `weekly-review`: the last seven days against the seven before, a month-end forecast by category with the daily amount that keeps each one within its limit, and the payments of the week ahead.
  - `monthly-review`: how a month went against the plan, including the savings plan, the biggest changes from the month before, and plan changes for the next month that Claude can send to the app.
  - `money-alerts`: whether anything needs your attention now: a category near its limit, a payment due tomorrow that an account won't cover, a possible duplicate charge, a payment that went up, an overdue debt, a big portfolio move, the emergency fund below one month, rent that hasn't arrived.
- **Skills for managing your money**:
  - `money-plan`: a first look at your finances and a budget plan built from your last three months: category limits and a savings percent, sent to the app as a card you apply with one tap.
  - `money-programs`: programs over several weeks with regular check-ins: build an emergency fund in a few months, stay within your plan this month, clean up subscriptions, pay back debts or get lent money back, save for a goal.
  - `payday`: a ready split of an income: payments until the next one, the savings plan, the emergency fund, and how much you can spend per day.
  - `can-i-afford`: "can I buy this?" answered with yes, yes but, or better wait, and what the purchase does to your daily limit.
  - `explain-numbers`: why today's limit, what's left by plan or the savings plan is what it is, shown with your own numbers.
  - `debts-and-goals`: who owes you, what you owe and when it's due, and how your goals are going.
- **Skills for the details**:
  - `expense-search`: how much you spent on something, when you last paid for it, and what a subscription costs you over time.
  - `add-expenses`: record what you spent by writing "coffee 350, taxi 600", sharing a receipt or asking Claude to pick up receipts from your email (it shows the list first), see what became of it, and take back what was added by mistake.
  - `emergency-fund`: how many months your emergency fund covers, how far it is from your goal, what on your cushion accounts doesn't count yet, and how fast it grows.
  - `investments-check`: what your portfolio is worth, what moved today, profit or loss, average buy prices, and the split by broker, exchange and asset type.
  - `passive-income`: rent, staking, dividends, coupons and interest by month, and how much of your spending they cover.
  - `net-worth-review`: your whole capital by section and how it changed.
  - `rental-income`: rent received, occupancy, rental costs, net income and yield for each property.

## Things to ask

- "Give me my morning brief." or "What can I spend today?"
- "How was my day?"
- "How was my week?"
- "Look at my finances and help me make a plan."
- "Can I afford headphones for 12,000?"
- "I got paid."
- "Who owes me?"
- "Why is my limit so small today?"
- "Help me build an emergency fund in six months."
- "Coffee 350 and a taxi for 600."

## How plan suggestions work

Claude suggests category limits and a savings percent from your real spending, and you agree on them in the chat. Then Claude sends the plan to the 1Capital app: the next time you open it, a card on the Budget screen shows each change. Nothing changes until you tap **Apply**, and you can decline it instead. A newer suggestion replaces one you haven't answered. If your version of the app can't show the card yet, Claude gives you the numbers to set yourself in Budget → Plan.

## Use it with Claude Duet

Tell Duet what you want, in your own words. For example:

- "Every morning, add my budget to my morning brief: today's limit, payments today and tomorrow, and anything odd."
- "Every evening at 9, wrap up my day: what I spent against today's limit and what's due tomorrow."
- "Every Sunday evening, review my week: spending by category, the month-end forecast and next week's payments."
- "On the first of each month, review last month and suggest changes to my plan."
- "When my salary comes in, tell me how to split it."
- "Tell me when a spending category reaches 90% of its limit, and when an account won't cover tomorrow's payment."
- "Warn me if my portfolio drops more than 5% in a day."
- "Remind me if the rent hasn't arrived by the 10th."
- "Help me save three months of expenses by summer, and check my progress every Monday."

If your calendar is connected to Claude, the morning brief also sets today's events that usually cost money against today's limit.

## Set it up

1. In the 1Capital app, open Profile → Claude and tap **Turn on**. The app uploads your budget.
2. Add this plugin to Claude, open its **Connectors** tab and connect it.
3. In the app, tap **Get code**, enter the code on the 1Capital page that Claude opens, and select **Allow**.
4. Recording expenses from Claude is on by default. You can turn it off with **Add expenses from Claude** on the same screen of the app. If you don't see this switch, update the app.

Then ask, for example: "What can I spend today?", "How much did I spend on taxis in November?", or, in Claude Duet, "Add my budget to my morning brief." To record spending, write "Coffee 350 and a taxi for 600".

## Data

The plugin itself stores nothing and runs no code. Claude reads your data through the OneCapital connector, which serves only the budget your 1Capital app uploaded. Claude can also add expenses when you ask and take back only the ones it added; turn this off with **Add expenses from Claude** in the app. It can suggest a budget plan, which changes nothing until you tap **Apply** in the app. It can't change or delete anything else, and can't move money. Added expenses and plan suggestions wait on the server until the app is open and picks them up; the record of an added expense is deleted after 30 days, and the record of a plan suggestion 30 days after you answer it. Tenants' names and phone numbers are never uploaded.

**Turn off and delete data** in the app (Profile → Claude) revokes Claude's access and deletes your data from the 1Capital server. If the app uploads nothing for 12 months, the server deletes the data itself.

The privacy policy is linked on the plugin's page in the directory and in the app under Profile → About.

## License

MIT
