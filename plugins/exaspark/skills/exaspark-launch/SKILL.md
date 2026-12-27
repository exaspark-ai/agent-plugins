---
name: exaspark-launch
description: Check, preview, publish and roll back a website on ExaSpark, and move code between this folder and ExaSpark. Use when the user asks to deploy, go live, publish, ship it, get a preview link, get the project's code or go back to an earlier version, when a build or a deployment failed, or when push or deploy answers with a conflict. Also covers projects with several sites and syncing with GitHub.
---

# Launch a site

The way from a change in this folder to the live address, and back when something is wrong. A preview changes nothing for visitors. Publishing does, at once, so publish when the user asked for it.

## Publish a change

1. **Check it here.** This takes seconds and names each problem with its fix. Then run the project's own tests and `npm run build`.

   ```sh
   exaspark check
   ```

2. **Commit and send it.** Only what is committed is sent. Keep the `artifactId` from the answer: it is this version, and the next steps name it.

   ```sh
   exaspark push --json
   ```

3. **Look at a preview.** Open the `url`, wide and at phone width (390 px). Go through what changed, and through sign-in, forms and checkout if the site has them. A preview uses the development database and test payments, and anyone who has its address can open it.

   ```sh
   exaspark preview deploy --artifact <artifactId> --json
   ```

4. **Publish the version you looked at.** The site moves to it once the build, the migrations and the functions are done. If one of them fails, the old version stays live. New migrations run on the live database all together or not at all. They stay when a later step fails, and so do the new functions, so the old version has to work with both.

   ```sh
   exaspark deploy --artifact <artifactId> --description "<what is new>" --json
   ```

5. **Look at the live address**, then at `exaspark health --days 1`. Tell the user the address, the version ID, and that `exaspark deployments rollback <deploymentId>` goes back to an earlier release.

Without `--artifact`, steps 3 and 4 take the newest version on ExaSpark, and a teammate or ExaSpark's Agent may have saved a newer one since. If `push` answers with a `workspace` field, that is about to happen: your version is safe, so name it.

**The first publish** gives the site its address. Pick it with the user, because people will see it: `exaspark address suggest --name "<name>"` finds a free one, then add `--address <label>` to `exaspark deploy`. Without it ExaSpark makes one from the site's title or the project's name, and `exaspark address set <label>` changes it later. The preview takes the new name too, so a preview link from before stops working: give the user the one `exaspark deployments list` shows now. There is no earlier release to go back to yet, and only deleting the project takes a site offline, so look at the preview with care. What is wrong after that is fixed by publishing again.

**Several apps in one project:** `check`, `preview deploy` and `deploy` take `--app <name>`, the folder in `apps/`. An app's first publish also needs `--new-app` and gives it an address of its own. Before that it has no preview, so look at it on this computer and build it with `exaspark check --remote --app <name>`. A live site that was published without `--app` has no name yet. Publish it under its own name first, because the first name you use without `--new-app` takes over its address, in a preview too.

**A build nobody needs to look at:** `exaspark check --remote` builds the newest version on ExaSpark and publishes nothing. For the phone app, add `--app` with the name of its folder.

## Get the code

```sh
exaspark pull                              # merge the newest version into this folder
exaspark pull --dir <folder> --project <id>   # the whole project into a new folder
```

This is how the work of teammates and of ExaSpark's Agent arrives. It is a normal Git merge: your commits stay, and conflicts are left in the files. To look without merging, `exaspark versions list` and `exaspark versions show <artifactId> --view changes`.

With a GitHub repository connected, `exaspark git status` says whether both sides match, and `exaspark git sync` brings them together now.

## Go back

```sh
exaspark deployments list --env production
exaspark deployments rollback <deploymentId>
```

Name the last deployment that worked. Its code is published again. The database stays as it is, so a harmful migration needs a new one that repairs it (`exaspark-backend`). The newest code still has the problem: fix it before the next publish.

`exaspark versions restore <artifactId>` is something else. It sets ExaSpark's cloud workspace back, drops whatever is not saved as a version there, and leaves the live site alone.

## When it fails

| What you see | What to do |
|---|---|
| `check_failed` | Fix what `details.errors` lists. Each entry has its `fix` |
| `uncommitted_changes` | Commit them, or leave them out on purpose with `--allow-dirty` |
| `private_files_in_history` | Nothing was sent. Take the file out of the history and replace the key it held |
| `push` answers with `warnings` | Your version is saved, but it lacks something, mostly newer work such as the Agent's. Run the `exaspark pull --artifact …` it names, resolve, test and push again before you publish, or the site loses that work. With `--base` such a push is refused instead (`source_head_moved`) |
| `merge_conflict` | Both versions are in the files. Resolve them, `git add`, `git commit`, push |
| `shallow_repository` | This folder has only the newest commits, and ExaSpark needs all of them. `git fetch --unshallow` gets the rest. In a project imported from GitHub it is `git fetch --unshallow <url> <branch>`, with both from `exaspark git status` |
| `unrelated_histories` | This folder did not come from the project. Pull into a new folder with `--dir` and bring your changes over |
| The build failed | Read `error.message` and `details`. The log is in `events` of `exaspark ops get <operationId> --json`. Repeat it here with `npm ci && npm run build` |
| Works here, no data once published | The site reads settings that only this computer has. See `references/project-files.md` of the `exaspark` skill |
| `migration_conflict` | A migration that already ran was edited. Put its old text back and write the change as a new migration |
| `supabase_not_ready` | The version has migrations, and there is no backend yet, or it is still being prepared. `exaspark backend enable` makes it and waits |
| `source_missing` | ExaSpark has no version of this project yet. Push first |
| `app_not_found` | Nothing was published under that name. An app's first publish takes `--new-app`, and it has no preview before that |
| `wait_timeout` | The work goes on. `exaspark ops wait <operationId>`, never a second deploy |
| `…_requires_plan`, `…_limit_reached`, `insufficient_credits` | The plan does not cover this, or the credits are used up. Show the user the address in `next` |
| The site is offline though the deploy worked | `exaspark deployments safety` says whether it was taken down for its content |

## Without a terminal

`versions_list` and `source_read` show the code, `checks_run` builds it, `preview_deploy` and `production_deploy` publish a version, `deployments_list` and `deployment_rollback` go back, and `operation_wait` follows all of them. Files on a computer reach ExaSpark through `source_push`, which only `exaspark mcp serve` has. Without it, `exaspark-delegate` changes the code.

Next: a domain of their own is `exaspark-domains-email`, and how the launch is going is `exaspark-analytics-ops`.

Every command of this skill: [references/commands.md](references/commands.md).
