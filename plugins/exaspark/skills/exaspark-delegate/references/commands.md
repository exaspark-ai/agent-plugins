# Commands of exaspark-delegate

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `delegate`, `delegate status`, `delegate watch`, `delegate cancel`, `delegate threads`, `delegate messages`.

## `exaspark delegate <prompt>`

Give a task to the project's own ExaSpark Agent. MCP tool: `delegate_start`.

- `--thread <threadId>`: Continue this conversation
- `--wait`: Wait for the reply

The Agent works on the project in the cloud and uses credits. The prompt can also be @file or -.

## `exaspark delegate status <runId>`

Show how a run is going. MCP tool: `delegate_status`.

## `exaspark delegate watch <runId>`

Follow a run until it is done and print the reply.

## `exaspark delegate cancel <runId>`

Stop a run. MCP tool: `delegate_cancel`.

## `exaspark delegate threads`

List the project's conversations with its Agent. MCP tool: `threads_list`.

- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark delegate messages <threadId>`

Read a conversation, newest first. MCP tool: `thread_messages_list`.

- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended
