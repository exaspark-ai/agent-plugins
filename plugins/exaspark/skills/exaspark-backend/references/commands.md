# Commands of exaspark-backend

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `env pull`, `backend enable`, `backend config`, `db schema`, `db types`, `db migrations list`, `db migrations new`, `db migrations apply`, `db query`, `db execute`, `db advisors`, `db metrics`, `db logs`, `auth-config get`, `auth-config set`, `auth-config bootstrap-admin`, `users list`, `storage buckets`, `storage create`, `storage delete`, `storage ls`, `storage url`, `functions list`, `functions deploy`, `functions delete`, `secrets list`, `secrets set`, `secrets unset`.

## `exaspark env pull`

Write the backend's public address and key to .env.local.

- `--out <file>`: Another file (default: .env.local)

Only values that are safe in a browser are written. Secrets stay on ExaSpark. They are for this computer. A website built on ExaSpark reads /spk-runtime-config.js, or SUPABASE_URL and SUPABASE_ANON_KEY, instead; `exaspark check` says so when its code would miss them.

## `exaspark backend enable`

Give the project a Postgres database, sign-in, file storage and functions. MCP tool: `backend_enable`.

## `exaspark backend config`

Show the backend's public address and key. MCP tool: `backend_config_get`.

## `exaspark db schema`

Show tables, their columns and whether row-level security protects them. MCP tool: `db_schema_get`.

- `--schema <name>`: Which schema (default: public)
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark db types`

Generate TypeScript types from the database. MCP tool: `db_types_get`.

- `--out <file>`: Write them to a file
- `--schema <name>`: Which schema (default: public)
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark db migrations list`

List the migrations that have run. MCP tool: `db_migrations_list`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark db migrations new <name>`

Create an empty migration file with the right name.

## `exaspark db migrations apply <path>`

Run a migration file on the preview database. MCP tool: `db_migration_apply`.

- `--dry-run`: Try it and roll it back

Publishing runs the committed files on the live database. A migration that has run is never edited: add a new one.

## `exaspark db query <sql>`

Read data with one SELECT. MCP tool: `db_query`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

The SQL can also be @path for a file or - for standard input.

## `exaspark db execute <sql>`

Change data with SQL. MCP tool: `db_sql_execute`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)
- `--dry-run`: Try it and roll it back

The SQL can also be @path for a file or - for standard input. Change tables and policies with a migration instead, so a publish repeats it on the live database.

## `exaspark db advisors`

Check the database for security and speed problems. MCP tool: `db_advisors_get`.

- `--type all|security|performance`: Only one kind (default: all)
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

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

## `exaspark auth-config get`

Show how people sign in to your app. MCP tool: `auth_config_get`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark auth-config set`

Change how people sign in to your app. MCP tool: `auth_config_update`.

- `--email on|off`: Email sign-in
- `--google on|off`: Google sign-in run by ExaSpark
- `--apple on|off`: Apple sign-in run by ExaSpark
- `--site-url <url>`: Where people return after signing in
- `--redirect <url>`: Allow returning to this address as well (repeatable)
- `--replace-redirects`: Allow only the --redirect addresses given here, or none
- `--signups on|off`: Whether new people may sign up
- `--confirm-email on|off`: Whether a new email address must be confirmed
- `--anonymous on|off`: Whether people may start without signing up
- `--link-accounts on|off`: Whether a person may add a second way to sign in
- `--own-app <provider=on|off>`: Sign-in through your own app at a provider, such as github=on (repeatable)
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

A site that is already live takes over the methods and the sign-up rules at once. The addresses people return to are its own: set them with --env production.

## `exaspark auth-config bootstrap-admin`

Make your own account the first administrator of the app. MCP tool: `auth_admin_bootstrap`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark users list`

List the people who signed up to your app. MCP tool: `users_list`.

- `--search <text>`: Only matching email addresses or names
- `--status all|unconfirmed|blocked|anonymous`: Only people in this state
- `--provider <name>`: Only one way to sign in, such as google
- `--sort newest|oldest|last_sign_in|name`: Order (default: newest)
- `--env preview|production`: The development backend (preview, default) or the live site's (production)
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark storage buckets`

List storage buckets. MCP tool: `storage_list`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark storage create <name>`

Create a storage bucket. MCP tool: `storage_bucket_create`.

- `--public`: Let anyone with the address read its files (default: private)

## `exaspark storage delete <name>`

Delete a storage bucket. MCP tool: `storage_bucket_delete`.

## `exaspark storage ls <bucket> [prefix]`

List the files in a bucket. MCP tool: `storage_objects_list`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark storage url <bucket> <path>`

Get a link to a file in a bucket. MCP tool: `storage_object_url`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

It works for an hour. In a public bucket it does not end.

## `exaspark functions list`

List Edge Functions. MCP tool: `functions_list`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark functions deploy <slug>`

Deploy an Edge Function to the preview backend. MCP tool: `function_deploy`.

- `--file <path>`: Its code (default: `supabase/functions/<slug>/index.ts`)
- `--no-verify-jwt`: Take calls without the project's public key or a user's session, for webhooks
- `--import-map <file>`: An import map, as JSON

A function is one file. Publishing deploys the committed ones to the live backend. The public key is in every page, so the function itself has to check who calls.

## `exaspark functions delete <slug>`

Delete an Edge Function. MCP tool: `function_delete`.

## `exaspark secrets list`

List the names of the project's secrets. MCP tool: `secrets_list`.

## `exaspark secrets set <NAME>`

Save a secret for the app's server code. MCP tool: `secrets_set`.

- `--stdin`: Read the value from standard input
- `--from-file <file>`: Read the value from a file
- `--from-env <VAR>`: Take the value of an environment variable
- `--value <value>`: The value itself; it may stay in your shell history

## `exaspark secrets unset <NAME>`

Delete a secret. MCP tool: `secret_delete`.
