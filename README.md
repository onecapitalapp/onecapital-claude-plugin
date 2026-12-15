# OneCapital for Claude

Bring your budget from the 1Capital app into Claude, Claude Duet and Cowork. Claude can tell you how your month is going, add your budget to your morning brief, review a finished month, find specific expenses, and report on your emergency fund and the property you rent out.

## What's inside

- **OneCapital connector**: read-only access to the budget your 1Capital app syncs: expenses, income, category limits, accounts, your emergency fund and rental properties.
- **Skills**:
  - `budget-check-in`: a short status for a morning brief or a "how am I doing" question: pace against last month, what is left of the plan, payments due in the next three days, categories over their limit.
  - `monthly-review`: how a month went: income against spending, essential and optional spending, limits, and the biggest changes from the month before.
  - `expense-search`: how much you spent on something, when you last paid for it, and what a subscription costs you over time.
  - `emergency-fund`: how many months your emergency fund covers and what is missing to reach the goal.
  - `rental-income`: rent received, occupancy, rental costs, net income and yield for each property.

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
