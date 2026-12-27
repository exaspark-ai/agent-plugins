# Commands of exaspark-analytics-ops

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `support report`, `deployments list`, `deployments show`, `deployments rollback`, `deployments safety`, `db metrics`, `db logs`, `analytics overview`, `analytics days`, `analytics visitors`, `analytics journeys`, `analytics payments`, `analytics edge`, `analytics runtime`, `analytics ai-usage`, `health`, `ops list`, `ops get`, `ops wait`, `ops cancel`, `ops retry`.

## `exaspark support report`

Report a problem to ExaSpark support. MCP tool: `support_ticket_create`.

- `--title <title>`: The problem in one line
- `--details <text-or-file>`: What happened, as text, a file or - for standard input
- `--category bug|billing|feature|other`: What it is about
- `--screenshot <file>`: A PNG or JPEG that shows it, up to 2 MB

## `exaspark deployments list`

List previews and publishes. MCP tool: `deployments_list`.

- `--env preview|production`: Only previews or only publishes
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark deployments show <deploymentId>`

Show one deployment. MCP tool: `deployment_get`.

## `exaspark deployments rollback <deploymentId>`

Publish the version of an earlier deployment again. MCP tool: `deployment_rollback`.

This brings the code back. Database migrations that ran since then stay.

## `exaspark deployments safety`

Show whether the live site was taken offline for its content, and how an appeal stands. MCP tool: `content_safety_get`.

## `exaspark db metrics`

Show the database's size, connections and load. MCP tool: `db_metrics_get`.

- `--hours <n>`: How many hours back (default: 24)
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark db logs`

Read what happened in the backend: sign-ins, function deployments, and slow or failed database work. MCP tool: `logs_read`.

- `--service auth|edge_function|postgres`: Whose logs (default: edge_function)
- `--since <30m|6h|1d>`: How far back, up to a day; a plain number is minutes (default: 15m)
- `--limit <n>`: How many lines, up to 50
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark analytics overview`

The live site at a glance: its release, addresses, launch checklist, traffic and errors. MCP tool: `analytics_overview_get`.

- `--days <n>`: How many days back, up to 366 (default: 7)

## `exaspark analytics days`

Traffic and visits day by day, with the pages, sources and funnel behind them. MCP tool: `analytics_days_get`.

- `--days <n>`: How many days back, up to 366 (default: 7)
- `--step </path>`: A page of the funnel, in order, such as /pricing (repeatable)

## `exaspark analytics visitors`

How many people visit, where from and which pages they see, next to the period before. MCP tool: `analytics_visitors_get`.

- `--days <n>`: How many days back, up to 90 (default: 7)

## `exaspark analytics journeys`

The ways people take through the site, where they stop, and how many come back. MCP tool: `analytics_journeys_get`.

- `--days <n>`: How many days back, up to 90 (default: 7)
- `--step </path>`: A page of the funnel, in order, such as /pricing (repeatable)

## `exaspark analytics payments`

Revenue day by day, and what sells. MCP tool: `analytics_payments_get`.

- `--days <n>`: How many days back, up to 366 (default: 7)
- `--mode test|live`: Test or live payments (default: live)

## `exaspark analytics edge`

The live site's requests, data sent, errors and speed. MCP tool: `analytics_edge_get`.

- `--days <n>`: How many days back, up to 14 (default: 7)

## `exaspark analytics runtime`

The live server's load, memory, starts and errors. MCP tool: `analytics_runtime_get`.

- `--days <n>`: How many days back, up to 14 (default: 7)

## `exaspark analytics ai-usage`

Credits the app's own AI features used, day by day. MCP tool: `analytics_ai_usage_get`.

- `--days <n>`: How many days back, up to 366 (default: 7)

## `exaspark health`

Show the problems found on the live site and how each day went. MCP tool: `health_get`.

- `--days <n>`: How many days back, up to 366 (default: 7)
- `--kind <kind>`: Only this kind, such as server-errors, broken-links or slow-page (repeatable)
- `--search <text>`: Part of a page path or web address
- `--limit <n>`: How many, up to 50 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark ops list`

List the project's builds, deployments and other background work. MCP tool: `operations_list`.

- `--kind <kind>`: Only this kind
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark ops get <operationId>`

Show one operation.

## `exaspark ops wait <operationId>`

Wait for an operation to finish. MCP tool: `operation_wait`.

## `exaspark ops cancel <operationId>`

Stop an image or video that is still being made. MCP tool: `operation_cancel`.

For an Android build use `exaspark android cancel`, and for a delegated task `exaspark delegate cancel`.

## `exaspark ops retry <operationId>`

Try a failed or cancelled image or video again. MCP tool: `operation_retry`.

Like the first try, it can use credits.
