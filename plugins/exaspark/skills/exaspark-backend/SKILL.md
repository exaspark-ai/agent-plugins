---
name: exaspark-backend
description: Set up and change an ExaSpark project's backend, which is Postgres tables, row-level security, sign-in methods, users, file storage, Edge Functions and secrets. Use for adding a table, writing a migration, an RLS policy, Google or email sign-in, an admin page, file uploads, a webhook or an API key, and when users cannot see their data, a sign-in fails, or a query or function answers with an error.
---

# Work on the backend

Every project has two backends that look the same. The **development** one serves this computer and previews. The **live** one serves the published site. You change development, and publishing brings migrations, functions and new buckets to the live one. `--env production` reads the live one, for example `exaspark db query "<sql>" --env production`.

- **Two things reach a live site without a publish.** Sign-in methods and sign-up rules change there at once, and its functions have a new secret at once.
- **The first publish, or the first APK, makes the live backend** as a copy of the development one, with its rows and accounts. Before that, delete what you made up for testing: rows with `exaspark db execute`, and the owner deletes accounts on the project's **Users** page.

## Start

```sh
exaspark db schema                # tables, columns, and whether RLS protects them
exaspark db migrations list       # what has run
exaspark auth-config get          # how people sign in
```

`supabase_not_ready` means there is none yet, or it is still being prepared. `exaspark backend enable` makes it before the first migration, waits until it is ready, and changes nothing where there is one. Then `exaspark env pull` writes its public address and key to `.env.local`, and the site here can reach it. Published sites get them another way, which `references/project-files.md` of the `exaspark` skill shows. Read that before you write the client.

## Change tables

1. Make the file. The command names it so that it runs last.

   ```sh
   exaspark db migrations new add_orders
   ```

2. Write the SQL. Every table gets row-level security, grants and policies in the same file:

   ```sql
   create table public.orders (
     id uuid primary key default gen_random_uuid(),
     user_id uuid not null default auth.uid() references auth.users (id) on delete cascade,
     note text not null check (char_length(note) <= 500),
     created_at timestamptz not null default now()
   );
   create index orders_user_id_idx on public.orders (user_id);

   alter table public.orders enable row level security;
   revoke all on public.orders from anon, authenticated;
   grant select, insert on public.orders to authenticated;
   create policy "People read their own orders" on public.orders
     for select to authenticated using ((select auth.uid()) = user_id);
   create policy "People add their own orders" on public.orders
     for insert to authenticated with check ((select auth.uid()) = user_id);
   ```

3. Try it, run it, and see what the database thinks of it.

   ```sh
   exaspark db migrations apply supabase/migrations/<file>.sql --dry-run
   exaspark db migrations apply supabase/migrations/<file>.sql
   exaspark db advisors
   exaspark db types --out lib/database.types.ts
   ```

4. Read the table as one of your users would. `db query` sees every row, whatever the policies say. This takes a user's place and rolls back:

   ```sh
   exaspark db execute --dry-run "set local role authenticated; select set_config('request.jwt.claims', '{\"sub\": \"<userId>\", \"role\": \"authenticated\"}', true); select count(*) from public.orders;"
   ```

   `exaspark users list` has the IDs. Try two users, and `anon` for visitors who are not signed in.

5. Commit the file. Publishing runs it on the live database with `exaspark-launch`.

Rules that keep both databases the same:

- A migration that has run is never edited, not even its spacing. Write a new one. One that failed did not run, so fix it in place.
- Tables, policies, functions and triggers change in migrations only. `exaspark db execute` is for development data, and the live database refuses it.
- Leave out `begin` and `commit`: each file already runs as one transaction. Never change the `auth` schema.
- The live site keeps using the old tables until the new version is published, and installed phone apps much longer. Add first, move the code over, and remove in a later release.
- Dropping a table or a column deletes what people have stored in it, on the live site too, and rolling back the site does not bring it back.
- `supabase/migrations/` holds `.sql` files only.

## A form anyone can send

A waitlist or a contact form takes rows from visitors who are not signed in, and shows them to nobody. So its table has neither a `grant` nor a policy to read:

```sql
create table public.signups (
  id uuid primary key default gen_random_uuid(),
  email text not null check (email ~ '^[^@[:space:]]+@[^@[:space:]]+\.[^@[:space:]]+$'),
  created_at timestamptz not null default now()
);

alter table public.signups enable row level security;
revoke all on public.signups from anon, authenticated;
grant insert (email) on public.signups to anon, authenticated;
create policy "Anyone can leave an address" on public.signups
  for insert to anon, authenticated with check (char_length(email) <= 254);
```

- The page calls `insert({ email })` without `.select()`, which would ask for the row back and fail with `permission denied`.
- Leave out a unique index on the address. Its error tells anyone who asks whether somebody is on the list. Count each address once when you read them instead.
- The owner finds the rows on the **Database** page of the project, whose address is `urls.workspace` in `exaspark projects get --json`. You read them with `exaspark db query "select distinct email from public.signups order by email limit 100" --env production`. One answer has 100 rows or 64 KB at most and says `truncated` when there is more: go on with `offset 100`.

## Sign-in

```sh
exaspark auth-config set --email on --redirect http://localhost:3000/auth/callback
exaspark auth-config set --google on
```

Email works with the normal `supabase-js` calls. Google and Apple need no developer account, because ExaSpark runs them. That makes their button a link to ExaSpark and not `signInWithOAuth`: read [references/sign-in.md](references/sign-in.md) before you build it. ExaSpark allows the live address and custom domains as return addresses by itself. `--redirect` adds one for development, such as this computer's, and with `--env production` for the live site.

An administrator for the app: `exaspark auth-config bootstrap-admin` makes the owner's account the first one, and the next publish does the same on the live site. It needs the starter's admin migration (`features/admin/README.md`).

## Files, functions, secrets

- **Files.** `exaspark storage create <name>` makes a private bucket, `--public` one whose files anyone can open. A private bucket needs policies on `storage.objects`, in a migration. Put each person's files under their user ID.
- **Functions.** One file, `supabase/functions/<slug>/index.ts`, sent with `exaspark functions deploy <slug>`. A website's own server code (`app/api/…/route.ts`) is simpler; use a function when a phone app needs the same logic. The project's public key is enough to call one, and every page contains that key, so check the caller inside with `auth.getUser(token)`. The privileged key is there as `SUPABASE_SERVICE_ROLE_KEY`, and only there.
- **Webhooks** come from services that have no key of the project. Receive them in the website's server code and check their signature. A function is the wrong place: it needs `--no-verify-jwt`, and publishing does not bring that to the live site.
- **Something that repeats.** A database that nobody uses for a few minutes goes to sleep, and a `pg_cron` job in it does not run then. Use a timer outside, such as a GitHub Actions workflow with `on: schedule`. It calls a route of the site that checks a secret of its own, or runs these commands with a token in `SPK_TOKEN`.
- **Secrets.** `exaspark secrets set <NAME> --from-env <VAR>` saves a key for server code and functions, which read it by that name. The value is never shown again. Both backends share one list: functions have a new value at once, the live ones too, and a website has it from its next preview or publish on. So never save a test key over a live one. Give it a name of its own.

## When it fails

| What you see | What to do |
|---|---|
| A list is empty for people, full in `db query` | No policy lets them read, and step 4 shows it as they see it. Write one for the rows they may see. `using (true)` shows every row to anyone who opens the site: right for a menu, not for what customers sent |
| `permission denied for table` | There is no `grant` for it. On the table of a form that is how it should be, so take `.select()` out of the page's code. Elsewhere add the `grant` together with its policy |
| `new row violates row-level security policy` | The insert policy's `with check` does not match the row, or `user_id` is not the caller's |
| `migration_conflict` | An applied file was edited. Put the old text back and add a new file |
| `production_sql_disabled` | The live database changes through migrations and publishing only |
| `supabase_not_ready`, from `env pull` also `backend_not_enabled` or `backend_not_ready` | There is no backend yet, or it is still being prepared. `exaspark backend enable` makes it and waits |
| Sign-in returns to the wrong place | The address is not allowed. Add it with `--redirect`, on the live site with `--env production` as well |
| Sign-in emails do not arrive | `exaspark email messages`, then `exaspark-domains-email` |
| A function answers 401 | The call carries neither the project's key nor a session. `supabase.functions.invoke` sends them |
| Something else | `exaspark logs --service auth --since 1h` shows sign-ins, `postgres` slow and failed work of the database, `edge_function` when functions were deployed. Calls of a function and its `console.log` lines are not in there, so return the reason in its answer |

## Without a terminal

`db_schema_get`, `db_query`, `db_migration_apply` with the SQL and a name, `db_advisors_get`, `auth_config_get`, `auth_config_update`, `logs_read`, `functions_list`, `function_deploy` and `secrets_set` do the same work. A migration that ran this way also has to be in the code under the same name, or the live database never gets it. Ask ExaSpark's Agent to add the file with `delegate_start`.

Next: `exaspark-launch` publishes it, and `exaspark-payments` adds paid plans on top of these accounts.

Every command of this skill: [references/commands.md](references/commands.md).
