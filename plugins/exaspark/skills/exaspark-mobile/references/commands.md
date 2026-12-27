# Commands of exaspark-mobile

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `apps list`, `android status`, `android config`, `android build`, `android cancel`, `android share`, `android download`.

## `exaspark apps list`

List the websites and apps in the project. MCP tool: `apps_list`.

## `exaspark android status`

Show the Android app's name, builds and shared version. MCP tool: `android_get`.

- `--app <name>`: The app in `apps/<name>`, when there are several

## `exaspark android config`

Set the app's name, icon, oldest supported version and notes for Google Play. MCP tool: `android_update`.

- `--name <name>`: The name under the icon, up to 30 characters
- `--icon <png>`: A 512 × 512 PNG
- `--minimum-version <code>`: Ask people on builds older than this to update; none stops asking
- `--guide <file>`: Notes for the owner's way to Google Play as JSON, or - for standard input
- `--app <name>`: The app in `apps/<name>`, when there are several

The notes can have description and privacyUrl for the listing, and true for each finished step: account, create, listing, upload, test. What the file leaves out stays.

## `exaspark android build`

Build an installable APK, or an AAB for Google Play. MCP tool: `android_build`.

- `--format apk|aab`: apk to install on a phone (default), aab for Google Play
- `--app <name>`: The app in `apps/<name>`, when there are several
- `--artifact <id>`: The version of the code to build (default: the latest on ExaSpark)
- `--release <releaseId>`: Build --format for this release instead of a new one (default for an AAB: the newest release with an APK)
- `--new-app`: Build --app for the first time

An AAB is made from an APK that is already built, and needs a paid plan.

## `exaspark android cancel <operationId>`

Stop a running build. MCP tool: `android_build_cancel`.

## `exaspark android share [releaseId]`

Get a link where anyone can install a release. MCP tool: `android_share_set`.

- `--off`: Turn the link off
- `--app <name>`: The app in `apps/<name>`, when there are several

## `exaspark android download <releaseId>`

Save a build to this computer.

- `--format apk|aab`: Which package (default: apk)
- `--out <path>`: Where to save it (default: this folder)
- `--overwrite`: Replace the file when it exists
