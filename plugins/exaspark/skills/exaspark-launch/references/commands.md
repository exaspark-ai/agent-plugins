# Commands of exaspark-launch

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `push`, `pull`, `versions list`, `versions show`, `versions restore`, `git status`, `git sync`, `check`, `env pull`, `preview deploy`, `deploy`, `deployments list`, `deployments show`, `deployments rollback`, `deployments safety`, `ops list`, `ops get`, `ops wait`, `ops cancel`, `ops retry`.

## `exaspark push`

Send your commits to ExaSpark as a new version. MCP tool: `source_push`, only from `exaspark mcp serve`.

- `--base <artifactId>`: With push: only if this is still the latest version on ExaSpark
- `--force`: Skip the comparison with ExaSpark's latest version, --base included
- `--allow-dirty`: Push what is committed and leave other changes behind

Nothing goes live until you deploy. Files such as .env are refused, also when an old commit has them.

## `exaspark pull`

Merge the latest version from ExaSpark into this folder. MCP tool: `source_pull`, only from `exaspark mcp serve`.

- `--artifact <id>`: Pull this version instead of the latest
- `--dir <path>`: Pull into another folder, created if needed

It is a normal Git merge: your commits stay, and conflicts are left for you to resolve.

## `exaspark versions list`

List the versions ExaSpark keeps. MCP tool: `versions_list`.

- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark versions show <artifactId>`

Read a version's files or what it changed. MCP tool: `source_read`.

- `--view tree|file|changes`: The file list (default), one file, or the changes
- `--path <path>`: The file to read, or with --view tree the folder to list

## `exaspark versions restore <artifactId>`

Put the project's cloud workspace back to an earlier version. MCP tool: `version_restore`.

## `exaspark git status`

Show the connected GitHub repository and whether it is in sync. MCP tool: `git_get`.

## `exaspark git sync`

Sync the project with its GitHub repository now. MCP tool: `git_sync`.

## `exaspark check`

Find problems that would stop a build, before you push or publish. MCP tool: `checks_run` (`--remote`).

- `--remote`: Also build the newest version on ExaSpark, publishing nothing
- `--target web|android`: Check only the website or the Android app
- `--app <name>`: The app in `apps/<name>`
- `--artifact <id>`: Only build this version on ExaSpark, whatever is in the folder

## `exaspark env pull`

Write the backend's public address and key to .env.local.

- `--out <file>`: Another file (default: .env.local)

Only values that are safe in a browser are written. Secrets stay on ExaSpark. They are for this computer. A website built on ExaSpark reads /spk-runtime-config.js, or SUPABASE_URL and SUPABASE_ANON_KEY, instead; `exaspark check` says so when its code would miss them.

## `exaspark preview deploy`

Build a version and put it at a preview address, leaving the live site as it is. MCP tool: `preview_deploy`.

- `--artifact <id>`: The version to publish (default: the latest on ExaSpark)
- `--app <name>`: The app in `apps/<name>`, when there are several
- `--description <text>`: A note for the deployment list

It works with the development database and test payments. Anyone who has the address can open it.

## `exaspark deploy`

Publish a version to the live address. MCP tool: `production_deploy`.

- `--artifact <id>`: The version to publish (default: the latest on ExaSpark)
- `--app <name>`: The app in `apps/<name>`, when there are several
- `--description <text>`: A note for the deployment list
- `--new-app`: Publish --app for the first time, at an address of its own
- `--address <label>`: With the first publish: the name in `<label>.exaspark.app`
- `--purpose <text>`: What the site is for, in a sentence

First the live database runs the project's migrations that it does not have yet, in file name order: all of them, or none when one fails. They stay when a later step fails, so they have to suit the version that is live until then too.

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
