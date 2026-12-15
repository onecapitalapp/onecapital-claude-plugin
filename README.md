# OneCapital for Claude

Bring your money from the 1Capital app into Claude, Claude Duet and Cowork: your budget, emergency fund and investments. Claude can add them to your morning brief, tell you when something needs attention, review a finished month, find specific expenses, and report on your emergency fund, portfolio, passive income, net worth and the property you rent out.

## What's inside

- **OneCapital connector**: read-only access to what your 1Capital app syncs: expenses, income, category limits, accounts, your emergency fund and its goal, investment holdings with profit or loss and the day's change, passive income, capital by section and rental properties.
- **Skills**:
  - `budget-check-in`: a short status for a morning brief or a "how am I doing" question: pace against last month, what is left of the plan, payments due in the next three days, categories over their limit, and big moves in your portfolio.
  - `money-alerts`: whether anything needs your attention now: a category near its limit, a payment due tomorrow, a large expense, a big portfolio move, the emergency fund below one month, rent that hasn't arrived.
  - `monthly-review`: how a month went: income against spending, essential and optional spending, limits, the biggest changes from the month before, and the month's change in your emergency fund and investments.
  - `expense-search`: how much you spent on something, when you last paid for it, and what a subscription costs you over time.
  - `emergency-fund`: how many months your emergency fund covers, how far it is from your goal, what on your cushion accounts doesn't count yet, and how fast it grows.
  - `investments-check`: what your portfolio is worth, what moved today, profit or loss, average buy prices, and the split by broker, exchange and asset type.
  - `passive-income`: rent, staking, dividends, coupons and interest by month, and how much of your spending they cover.
  - `net-worth-review`: your whole capital by section and how it changed.
  - `rental-income`: rent received, occupancy, rental costs, net income and yield for each property.

## Use it with Claude Duet

Tell Duet what you want, in your own words. For example:

- "Add my budget and investments to my morning brief."
- "Tell me when a spending category reaches 90% of its limit, and the day before a recurring payment."
- "Warn me if my portfolio drops more than 5% in a day."
- "Every Sunday evening, summarize my week: spending by category, my emergency fund and my portfolio."
- "On the first of each month, review last month and my net worth."
- "Remind me if the rent hasn't arrived by the 10th."
- "Tell me when my emergency fund reaches its goal."

## Set it up

1. In the 1Capital app, open Profile → Claude and tap **Turn on**. The app uploads your budget.
2. Add this plugin to Claude, open its **Connectors** tab and connect it.
3. In the app, tap **Get code**, enter the code on the 1Capital page that Claude opens, and select **Allow**.

Then ask, for example: "How is my budget this month?", "How much did I spend on taxis in November?", or, in Claude Duet, "Add my budget to my morning brief."

### Install from this repository

- **claude.ai, Claude Duet and Cowork**: in Customize → Plugins, select **Add > Add marketplace**, enter `https://github.com/onecapitalapp/onecapital-claude-plugin`, and add **OneCapital**.
- **Claude Code**:

```
/plugin install onecapital --marketplace onecapitalapp/onecapital-claude-plugin
```

## Data

The plugin itself stores nothing and runs no code. Claude reads your data through the OneCapital connector at `onecapital-mcp.danil-volosatov.workers.dev`, which serves only the budget your 1Capital app uploaded. Access is read-only: Claude can't add, change or delete anything, and can't move money. Tenants' names and phone numbers are never uploaded.

**Turn off and delete data** in the app (Profile → Claude) revokes Claude's access and deletes your data from the 1Capital server. If the app uploads nothing for 12 months, the server deletes the data itself.

Privacy policy: https://sites.google.com/view/1capital-privacy

## License

MIT
