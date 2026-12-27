# Commands of exaspark-domains-email

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `domains list`, `domains add`, `domains verify`, `domains mode`, `domains remove`, `address suggest`, `address set`, `email status`, `email set`, `email domain add`, `email domain verify`, `email domain remove`, `email test`, `email messages`.

## `exaspark domains list`

Show the site's addresses and the state of its own domain. MCP tool: `domains_list`.

## `exaspark domains add <host>`

Connect a domain you own. MCP tool: `domain_add`.

## `exaspark domains verify <host>`

Check the domain's DNS records and certificate. MCP tool: `domain_verify`.

## `exaspark domains mode <mode>`

Choose what the exaspark.app address does once your own domain works. MCP tool: `domain_mode_update`.

`<mode>` is active (both work), redirect_to_primary or disabled.

## `exaspark domains remove <host>`

Disconnect a domain. MCP tool: `domain_remove`.

## `exaspark address suggest`

Suggest a free exaspark.app address. MCP tool: `address_suggest`.

- `--name <name>`: What to base it on (default: the project's name)
- `--category <text>`: What the site is, such as bakery

## `exaspark address set <label>`

Change the site's exaspark.app address. MCP tool: `site_address_update`.

## `exaspark email status`

Show the sender, sending domains with their DNS records, templates and how much was sent. MCP tool: `email_get`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark email set`

Choose who the app's sign-in emails come from. MCP tool: `email_settings_update`.

- `--enabled on|off`: Send from your own domain under your own name, or (off) from ExaSpark
- `--sender <name>`: The name people see
- `--reply-to <email>`: Where replies go; none clears it
- `--domain <domainId>`: Your verified domain to send from; none clears it
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

Name, reply address and domain are used once --enabled is on. That needs a verified domain and a plan that includes it.

## `exaspark email domain add <domain>`

Add a domain to send email from. MCP tool: `email_domain_add`.

## `exaspark email domain verify <domainId>`

Check a sending domain's DNS records. MCP tool: `email_domain_verify`.

## `exaspark email domain remove <domainId>`

Stop sending from a domain. MCP tool: `email_domain_remove`.

## `exaspark email test`

Send yourself one of the app's emails, to see how it looks. MCP tool: `email_test_send`.

- `--template <templateId>`: Which one, from `exaspark email status` (default: the first)
- `--to <email>`: Your account's address, the only one a test can go to (default)
- `--env preview|production`: The development backend (preview, default) or the live site's (production)

## `exaspark email messages`

List sent emails and whether they arrived. MCP tool: `email_messages_list`.

- `--env preview|production`: The development backend (preview, default) or the live site's (production)
- `--cursor <cursor>`: Continue where an earlier list ended
