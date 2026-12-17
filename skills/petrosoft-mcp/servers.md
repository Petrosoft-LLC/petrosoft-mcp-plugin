# Petrosoft MCP Hub — server catalog

Address: `https://mcp.petrosoft.cloud` + path. All servers use the same
Petrosoft sign-in. "Read" = read-only; "Write" = can change data and asks
for confirmation first. Some servers are still rolling out and may not be
available on every account yet — the connection guide at
https://mcp-landing.petrosoft.cloud lists what is live.

## Start here

| Path | What it does | Choose it when |
|------|--------------|----------------|
| `/mcp/lite` | Read. One endpoint over account, stations, items, pricebook, inventory, fuel, POS, purchasing, loyalty, lottery, payroll | Any question that only reads data. Default for most users |

## Analytics and reporting

| Path | What it does | Choose it when |
|------|--------------|----------------|
| `/mcp/sales-and-margins` | Read. Revenue, tender mix, department and SKU sales, dayparts, cashier performance, refunds, voids, read-only SQL | Deep or custom sales analysis, loss prevention |
| `/mcp/reports` | Generate and schedule operational, compliance and analytical reports | A formal or recurring report is needed |

## Pricebook

| Path | What it does | Choose it when |
|------|--------------|----------------|
| `/mcp/pricebook/items` | Items, UPCs, categories, SKUs, item prices and costs | Changing items or item prices |
| `/mcp/pricebook/promo` | Promotions, discounts, eligibility | Planning or reviewing promotions |
| `/mcp/pricebook/fuel` | Fuel grade prices, price zones, rack alignment | Changing street fuel prices |
| `/mcp/pricebook/vendors` | Suppliers at global, account and station level: activation, EDI settings, account numbers | Onboarding or changing vendors |
| `/mcp/importtool` | Draft pricebook changes in the Import Tool buffer, diff, then commit | Bulk pricebook edits that need a review step |

## Inventory and fuel

| Path | What it does | Choose it when |
|------|--------------|----------------|
| `/mcp/inventory/merch` | Book vs. on-hand, replenishment, stockouts, shrink, slow movers, counts | Merchandise inventory work |
| `/mcp/inventory/wet` | Tank levels, deliveries, alarms, daily reconciliation, SIR | Fuel inventory and leak detection |
| `/mcp/fuel/competitors` | Competitor prices, price index, gap analysis, recommendations | Pricing against nearby competitors |

## Account and workforce

| Path | What it does | Choose it when |
|------|--------------|----------------|
| `/mcp/account` | Company profile, business units, sites, contacts, operating hours, tax codes | Changing account or site setup |
| `/mcp/employees` | Employee directory, roles, store managers, invites, notifications | Managing staff or messaging managers |
| `/mcp/shift-reports` | Review, approve, reschedule and audit shift batches, with preview and rollback | Closing or correcting shifts |
| `/mcp/loyalty` | Loyalty programs, enrollment, offers, TruAge signals | Loyalty program work |
| `/mcp/invoices` | Fuel and merchandise invoices: capture, three-way match, duplicates, credit memos | Accounts payable work |

## Devices and data intake

| Path | What it does | Choose it when |
|------|--------------|----------------|
| `/mcp/cdm` | Device fleet health, reboots, config, backups, alert rules | Managing store devices remotely |
| `/mcp/telemetry` | POS, DirectConnect, ATG, network and forecourt equipment status | Checking equipment state |
| `/mcp/data-in/sales` | POS journals and daily sales summaries intake | Loading or checking sales data feeds |

## About MCP Hub itself

| Path | What it does | Choose it when |
|------|--------------|----------------|
| `/mcp/feedback` | List, submit, vote and comment on feedback and ideas (signed in) | Reporting a problem or asking for a feature |
| `/mcp/feedback-guest` | Read and submit feedback without an account (no voting) | No Petrosoft account |
| `/mcp/release-notes` | Release notes by product, component, version | "What's new?" |
