# Petrosoft MCP Hub — business scenarios

> Draft. The business side of these scenarios is still being defined by
> Petrosoft product owners; treat them as starting points, not policy.

Each scenario: what the user wants, which server to use, how to answer.

## Morning store briefing
The owner wants yesterday at a glance. Use `/mcp/lite`: sales by station,
fuel gallons and margin, top departments, open alerts. Answer with a short
per-store summary and flag anything unusual against the previous week.

## Why did margin drop?
Use `/mcp/sales-and-margins` for department and SKU margin over two
periods, then `/mcp/lite` for cost and price changes in between. Name the
few items or grades that explain most of the change.

## Fuel price check
Use `/mcp/lite` for current street prices and margin per grade and
`/mcp/fuel/competitors` for nearby prices. Recommend a price only as a
suggestion; changing it goes through `/mcp/pricebook/fuel` with
confirmation.

## Tank and delivery questions
Use `/mcp/lite` (or `/mcp/inventory/wet`) for tank levels, deliveries and
ATG alarms. Days of supply = current volume / average daily sales.

## Stockouts and shrink
Use `/mcp/lite` for item levels, adjustments and spoilage, or
`/mcp/inventory/merch` for replenishment work. List the items at risk and
suggest order quantities.

## Invoice review
Use `/mcp/lite` to list fuel and store invoices for a period. For
matching, duplicates and credit memos use `/mcp/invoices`.

## Shift close and cash
Use `/mcp/lite` for shifts, cash reconciliation and paid-outs; corrections
and approvals go through `/mcp/shift-reports` with preview first.

## Price or item change
Read current values with `/mcp/lite`, then change them in
`/mcp/pricebook/items` (or `/mcp/importtool` for bulk drafts). Always show
before/after and wait for confirmation.

## "Can it do X?" / "It got this wrong"
Search existing ideas with `feedback_list`, vote if one matches, otherwise
submit a new item — with no customer or personal data in the text.

## "What's new?"
`release_notes_list` with product_key `mcp-hub`, newest first; summarize
in plain language.
