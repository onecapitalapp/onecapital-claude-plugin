---
name: investments-check
description: Check the user's investments in 1Capital. Use for a daily or weekly portfolio check-in or a morning brief, and when the user asks how their portfolio, crypto or stocks are doing, what moved today, their profit or loss, the average buy price of a holding, their largest holdings, or how their money is split across brokers, exchanges or asset types.
---

# Investments check

## Gather

1. Call `get_investments`. Amounts ending in `display` and the `summary` are in `display_currency`; `price` and `avg_price` are in the holding's own `currency`.
   - `summary`: the portfolio value, the amount invested, unrealized profit or loss (`pl`, `pl_pct`) and the change since the previous day (`day_change`, `day_change_pct`).
   - `compared_with`: the day the change is measured from. When it isn't yesterday, say "since" that date.
   - `positions`: holdings, largest first, with share, average buy price, profit or loss and today's change. `top_movers`: the biggest moves up and down. `history`: the portfolio value by month.
2. Holdings on emergency-fund accounts are left out, as in the app's Investments section. Pass `include_cushion: true` only when the user asks about everything they own.
3. For a split by broker, exchange, asset type or liquidity, call it again with `group_by` set to `account`, `kind` or `liquidity`.
4. For one holding, find it in `positions`; pass a larger `limit` if it isn't in the first 30.
5. If the tool says there are no investments, say that the 1Capital app hasn't synced any yet and suggest updating and opening it.

## What to cover

- **Today.** The portfolio's change in money and percent, then the holdings that drove it (`top_movers`).
- **Overall.** Value, amount invested and unrealized profit or loss.
- **Concentration.** When one holding or one account is more than 40% of the portfolio, state it as a fact.
- **Trend.** From `history`, the change over the last month and the last twelve months when there is data.

## Write

- Reply in the user's language. Lead with the day's result or the answer to the question, then at most four short bullets.
- Round amounts to whole units and percentages to one decimal place.
- Facts only: no buy, sell or hold suggestions, no price predictions, no opinions on specific securities or coins.
- The connector is read-only: it can't trade or move money.
- Don't pass these figures to other people, apps or services unless the user explicitly asks you to.
