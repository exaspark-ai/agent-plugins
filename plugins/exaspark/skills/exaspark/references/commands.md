# Commands of exaspark

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `auth login`, `auth status`, `auth logout`, `auth tokens list`, `auth tokens create`, `auth tokens revoke`, `account`, `capabilities`, `init`, `projects list`, `projects get`, `projects create`, `projects rename`, `projects delete`, `projects usage`, `projects link`, `projects unlink`, `apps list`, `support report`, `mcp serve`, `mcp install`, `skill install`, `doctor`, `version`.

## `exaspark auth login`

Sign in with your browser, a code on another device, or a token.

- `--device`: Approve a code in any browser, for a computer without one
- `--token <token>`: Save this access token instead (- reads it from standard input)

With --device --no-wait the command returns the link at once; run it again after approving.

## `exaspark auth status`

Show which account is signed in.

## `exaspark auth logout`

Remove the saved sign-in from this computer.

## `exaspark auth tokens list`

List your personal access tokens.

## `exaspark auth tokens create`

Create a personal access token, for CI or another agent.

- `--name <name>`: What it is for
- `--expires-in-days <days>`: How long it works (default and longest: 365)

This works when you are signed in with a personal token. Create the first one in the browser, at /agent/authorize on ExaSpark's address.

## `exaspark auth tokens revoke <tokenId>`

Stop a token from working.

## `exaspark account`

Show your plan and credits. MCP tool: `account_get`.

## `exaspark capabilities [query]`

Search what ExaSpark can do and which command does it. MCP tool: `capabilities_search`.

- `--domain <domain>`: Only one business area

## `exaspark init [dir]`

Set up a folder for an ExaSpark project.

- `--name <name>`: Project name (default: the folder's)
- `--kind website|app`: What it is: a website (default) or an Android app
- `--create`: Create the project on ExaSpark
- `--project <id>`: Link an existing project instead

## `exaspark projects list`

List your projects. MCP tool: `projects_list`.

- `--search <text>`: Only projects whose name matches
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark projects get [id]`

Show a project: its latest version, addresses, apps and what is set up. MCP tool: `project_get`.

## `exaspark projects create <name>`

Create a project. MCP tool: `project_create`.

- `--kind website|app`: What it is: a website (default) or an Android app

## `exaspark projects rename <name>`

Rename the project. MCP tool: `project_update`.

## `exaspark projects delete [id]`

Delete the project and everything in it. MCP tool: `project_delete`.

## `exaspark projects usage`

Show the credits the project used in a month. MCP tool: `usage_get`.

- `--month <YYYY-MM>`: Which month (default: this one)
- `--by category|agent`: What to break it down by

## `exaspark projects link <id>`

Link this folder to a project.

## `exaspark projects unlink`

Forget which project this folder belongs to.

## `exaspark apps list`

List the websites and apps in the project. MCP tool: `apps_list`.

## `exaspark support report`

Report a problem to ExaSpark support. MCP tool: `support_ticket_create`.

- `--title <title>`: The problem in one line
- `--details <text-or-file>`: What happened, as text, a file or - for standard input
- `--category bug|billing|feature|other`: What it is about
- `--screenshot <file>`: A PNG or JPEG that shows it, up to 2 MB

## `exaspark mcp serve`

Run an MCP server on this computer, over standard input and output.

- `--groups <list|all>`: Tool groups, separated by commas (default: core,data,ops-analytics,delegate)
- `--readonly`: Only offer tools that change nothing

Groups: core, data, payments, mobile, creative, design, connectors, ops-analytics, delegate. Besides ExaSpark's own tools it has source_push, source_pull and asset_download, which work with local files. With --readonly it has none of the three.

## `exaspark mcp install`

Add ExaSpark's tools to a coding agent.

- `--host claude|codex|antigravity|cursor`: Which coding agent
- `--groups <list|all>`: Tool groups, separated by commas (default: core,data,ops-analytics,delegate)
- `--local`: Run the server on this computer with `mcp serve`, so it can also push, pull and save files

Groups: core, data, payments, mobile, creative, design, connectors, ops-analytics, delegate. Without --local the agent connects to ExaSpark's own server and signs in by itself.

## `exaspark skill install`

Teach a coding agent how to build and run ExaSpark projects.

- `--host claude|codex|antigravity|cursor|all`: Which coding agent
- `--dir <path>`: Another skills folder, such as .claude/skills in a repository

## `exaspark doctor`

Check the connection, the sign-in, the project and the tools this needs.

## `exaspark version`

Show the version of this CLI.

## Options every command takes

- `--json`: Print one JSON object on stdout; messages go to stderr
- `--project <id>`: Project to work on (default: SPK_PROJECT_ID, or the linked folder's)
- `--origin <url>`: ExaSpark address (default: SPK_API_ORIGIN, the linked folder's, or https://builder.exaspark.ai)
- `--token <token>`: Access token for this run (default: SPK_TOKEN or the saved sign-in)
- `--no-wait`: Return as soon as a long-running operation is accepted
- `--watch`: Print every step of a long-running operation on stderr
- `--timeout <seconds>`: How long to wait for an operation (default: 600)
- `--base <artifactId>`: With push: only if this is still the latest version on ExaSpark
- `--idempotency-key <key>`: Reuse the key of an earlier attempt so a retry runs once
- `--non-interactive`: Never ask a question
- `--help`: Show help (also -h)
