# Commands of exaspark-design-canvas

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `design read`, `design export`, `docs list`, `docs read`, `docs write`, `docs delete`, `docs share`.

## `exaspark design read`

Read the project's design canvas and its boards. MCP tool: `design_read`.

- `--board <id>`: This board's HTML
- `--artifact <id>`: In this version (default: the latest)

To change a board, edit its file under design/ and push.

## `exaspark design export`

Save a design board as a picture, PDF or web page. MCP tool: `design_export`.

- `--format png|jpeg|pdf|html|zip`: png (default), jpeg, pdf, html, or zip for the whole canvas
- `--board <id>`: The board; every format but zip needs one
- `--scale <n>`: Sharpness of a picture, 1 to 3 (default: 1)
- `--artifact <id>`: The version to export from (default: the newest)
- `--out <path>`: Where to save it (default: this folder)
- `--overwrite`: Replace the file when it exists

## `exaspark docs list`

List the project's documents. MCP tool: `documents_list`.

- `--kind document|knowledge|identity`: Only this kind
- `--prefix <path>`: Only paths that start with this

## `exaspark docs read <path>`

Print a document. MCP tool: `document_read`.

- `--out <file>`: Save it to a file
- `--overwrite`: Replace the file when it exists

## `exaspark docs write <path>`

Create or replace a document. MCP tool: `document_write`.

- `--from <file>`: Its text; - reads standard input
- `--expected-version <n>`: Refuse when somebody saved since this version

## `exaspark docs delete <path>`

Delete a document. MCP tool: `document_delete`.

## `exaspark docs share <path>`

Get a link that shows a document to anyone who has it. MCP tool: `document_share`.

- `--mode live|pinned`: Follow later edits (live, default) or keep this version (pinned)
- `--expires <time>`: When the link ends, such as 2027-01-31T00:00:00Z (default: never)
- `--new-link`: Make a new link and end the old one
- `--refresh`: Have a pinned link show what the document says now
- `--project-name on|off`: Whether the page names the project
