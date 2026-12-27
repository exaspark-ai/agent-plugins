# Commands of exaspark-payments

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `payments status`, `payments connect`, `payments disconnect`, `payments products list`, `payments products create`, `payments products update`, `payments prices create`, `payments prices update`, `payments prices import`, `payments checkout-test`, `payments transactions`, `payments subscriptions`.

## `exaspark payments status`

Show whether test and live payments are connected. MCP tool: `payments_get`.

## `exaspark payments connect`

Turn on payments: test at once, live through your Stripe account. MCP tools: `payments_test_connect` (`--mode test`), `payments_live_connect` (`--mode live`).

- `--mode test|live`: Test or live payments (default: test)
- `--country <cc>`: With test: the country of the business, such as US (default: US)

## `exaspark payments disconnect`

Turn payments off. MCP tool: `payments_disconnect`.

- `--mode test|live`: Which connection

## `exaspark payments products list`

List products and prices. MCP tool: `products_list`.

- `--mode test|live`: Test or live payments (default: test)

## `exaspark payments products create`

Create a product, with its first price if you give one. MCP tool: `product_create`.

- `--name <name>`: What customers see
- `--description <text>`: One or two lines about it
- `--amount <minor>`: In the smallest unit: 1900 is $19.00
- `--currency <code>`: Such as usd
- `--interval day|week|month|year`: Charge again every day, week, month or year
- `--interval-count <n>`: Every n intervals
- `--trial-days <n>`: Free days before the first charge
- `--entitlement <key>`: What it unlocks in the app, such as pro
- `--mode test|live`: Test or live payments (default: test)

## `exaspark payments products update <productId>`

Put a product on or off sale. MCP tool: `product_update`.

- `--active on|off`: Whether it can be bought
- `--mode test|live`: Test or live payments (default: test)

## `exaspark payments prices create`

Add a price to a product. MCP tool: `price_create`.

- `--product <productId>`: The product
- `--amount <minor>`: In the smallest unit: 1900 is $19.00
- `--currency <code>`: Such as usd
- `--interval day|week|month|year`: Charge again every day, week, month or year
- `--interval-count <n>`: Every n intervals
- `--trial-days <n>`: Free days before the first charge
- `--entitlement <key>`: What it unlocks in the app, such as pro
- `--mode test|live`: Test or live payments (default: test)

An amount never changes. For a new amount create a new price, then turn the old one off.

## `exaspark payments prices update <priceId>`

Turn a price on or off, or change its free trial. MCP tool: `price_update`.

- `--active on|off`: Whether it can be bought
- `--trial-days <n>`: Free days before the first charge; 0 removes the trial
- `--mode test|live`: Test or live payments (default: test)

## `exaspark payments prices import <stripePriceId>`

Use a price that already exists in your Stripe account. MCP tool: `price_import`.

- `--entitlement <key>`: What it unlocks in the app
- `--mode test|live`: Test or live payments (default: test)

## `exaspark payments checkout-test`

Open a test checkout for a price. MCP tool: `test_checkout_create`.

- `--price <priceId>`: The test price
- `--success-path </path>`: Page after paying
- `--cancel-path </path>`: Page after giving up

## `exaspark payments transactions`

List payments and refunds. MCP tool: `transactions_list`.

- `--mode test|live`: Test or live payments (default: test)
- `--status <status>`: Only this Stripe status, such as succeeded
- `--type payment|refund`: Only payments or only refunds
- `--customer <text>`: Part of a customer's name or email address
- `--since <time>`: From this time, such as 2026-12-01T00:00:00Z
- `--until <time>`: Up to this time
- `--product <productId>`: Only this product
- `--currency <code>`: Only this currency, such as usd
- `--sort newest|oldest|largest|smallest`: Order (default: newest)
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark payments subscriptions`

List subscriptions. MCP tool: `subscriptions_list`.

- `--mode test|live`: Test or live payments (default: test)
- `--status <status>`: Only this Stripe status, such as active
- `--customer <text>`: Part of a customer's name or email address
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended
