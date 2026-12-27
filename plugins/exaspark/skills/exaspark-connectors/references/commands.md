# Commands of exaspark-connectors

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `connectors catalog`, `connectors list`, `connectors connect`, `connectors tools`, `connectors read`, `connectors write`.

## `exaspark connectors catalog`

List the services that can be connected. MCP tool: `connectors_catalog`.

## `exaspark connectors list`

List the services connected to this project. MCP tool: `connectors_list`.

## `exaspark connectors connect <slug>`

Connect a service. MCP tool: `connector_connect`.

## `exaspark connectors tools [query]`

Find what the connected services can do. MCP tool: `connector_tools_search`.

## `exaspark connectors read <tool>`

Call a tool that only reads. MCP tool: `connector_read`.

- `--input <json>`: What the tool needs, as JSON, @file or -

## `exaspark connectors write <tool>`

Call a tool that sends or changes something. MCP tool: `connector_write`.

- `--input <json>`: What the tool needs, as JSON, @file or -
