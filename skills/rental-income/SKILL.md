---
name: rental-income
description: Report on real estate the user rents out, tracked in 1Capital. Use when the user asks about rent received, occupancy or empty months, rental costs such as repairs or utilities, net rental income, or the yield of a property.
---

# Rental income

1. Call `list_rentals`. It covers the last 12 months by default; set `from` and `to` (`YYYY-MM`) for another period, and `property` (the exact name) for one property.
2. If it reports no rental properties, pass on its message about how properties appear in the app, and stop.
3. To see what the costs were, call `search_expenses` with `property` and the period, or `spending_breakdown` with `property` and `group_by: "name"`.

## What the fields mean

- `properties`: each property's value (`value_display`), current rent (`rent_display`), whether it is let now (`occupied`) and since when (`rent_since`), and `gross_yield_pct`: a year's rent against the value, before costs and taxes.
- `period_by_property`: for the period, rent received, rental costs and `net`, with `months_rented` out of `months_with_data`.
- `months`: the same figures month by month. Rent is part of the month's income and rental costs are part of its spending, as in the app's budget.

## Write

- One short block per property: let or empty, rent, costs, net for the period, and the yield.
- Point out empty months, and costs above about a fifth of the rent.
- When asked for a net yield, annualize the period's `net` and divide it by the value; call it an estimate before taxes.
- Tenants' names and phone numbers are never synced; don't ask for them.
- Reply in the user's language and keep property names as the user wrote them.
