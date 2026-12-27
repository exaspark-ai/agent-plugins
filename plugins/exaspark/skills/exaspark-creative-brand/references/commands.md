# Commands of exaspark-creative-brand

Written from the CLI's own help. `exaspark help <command>` shows it for the version you have.

Every command takes `--json`: stdout is then one JSON object, and messages go to stderr. A command works on the project its folder is linked to; `--project <id>` names another. Work that takes longer is waited for up to `--timeout` seconds (600), or with `--no-wait` answers at once with an `operationId` for `exaspark ops wait`.

Exit codes: 0 done, 1 failed or timed out, 2 wrong usage or something to fix first, 3 a person has to open a link, 4 sign-in, plan or permission, 5 conflict, 6 network unreachable, 130 stopped.

The MCP tools named here are all at `https://builder.exaspark.ai/mcp/all`. A connection may have been made with only some of them.

Here: `creative models`, `creative image`, `creative video`, `creative assets list`, `creative assets get`, `creative assets upload`, `creative assets import`, `creative assets download`, `creative brand get`, `creative brand set`, `creative canvas get`, `creative canvas patch`, `ops list`, `ops get`, `ops wait`, `ops cancel`, `ops retry`.

## `exaspark creative models`

List image and video models, their settings and prices. MCP tool: `creative_models_list`.

## `exaspark creative image <prompt>`

Generate an image. MCP tool: `image_create`.

- `--model <id>`: Which model (default: the first available one)
- `--reference <assetId>`: Start from, or keep to, this asset (repeatable)
- `--option <name=value>`: A setting of the model, such as size=1920x1080 (repeatable)
- `--task text_to_image|image_edit`: What to do with the references (default: chosen from them)
- `--title <text>`: A name for the result

This uses credits. `exaspark creative models` lists prices and settings.

## `exaspark creative video <prompt>`

Generate a video. MCP tool: `video_create`.

- `--model <id>`: Which model (default: the first available one)
- `--reference <assetId>`: Start from, or keep to, this asset (repeatable)
- `--option <name=value>`: A setting of the model, such as durationSeconds=5 (repeatable)
- `--task text_to_video|image_to_video|reference_to_video|mixed_reference_video`: What to do with the references (default: chosen from them)
- `--title <text>`: A name for the result

This uses credits. `exaspark creative models` lists prices and settings.

## `exaspark creative assets list`

List the project's images, videos and audio. MCP tool: `assets_list`.

- `--search <text>`: Words in the name or prompt
- `--kind image|video|audio`: Only this kind
- `--limit <n>`: How many, up to 100 (default: 20)
- `--cursor <cursor>`: Continue where an earlier list ended

## `exaspark creative assets get <assetId>`

Show one asset, with a temporary address to download it. MCP tool: `asset_get`.

A generated picture or video also has publicUrl, the address for a page. An uploaded one has none: put its file into the site's own files.

## `exaspark creative assets upload <file>`

Upload an image, video or audio file. MCP tools: `asset_upload_start`, `asset_upload_complete`.

## `exaspark creative assets import <url>`

Copy an image or a video from a web address. MCP tool: `asset_import`.

## `exaspark creative assets download <assetId>`

Save an asset as a file. MCP tool: `asset_download`, only from `exaspark mcp serve`.

- `--out <path>`: Where to save it (default: this folder)
- `--overwrite`: Replace the file when it exists

## `exaspark creative brand get`

Show the project's logos, colors, fonts and tone. MCP tool: `brand_kit_get`.

## `exaspark creative brand set <file>`

Replace the brand kit. MCP tool: `brand_kit_update`.

`<file>` is JSON as `exaspark creative brand get --json` prints it; - reads standard input.

## `exaspark creative canvas get <canvasId>`

Read a creative canvas, the board where images and videos are laid out. MCP tool: `creative_canvas_get`.

`<canvasId>` can be main, the project's own canvas.

## `exaspark creative canvas patch <canvasId> <file>`

Rename a creative canvas, or replace its content. MCP tool: `creative_canvas_update`.

`<file>` is JSON as `exaspark creative canvas get <canvasId> --json` prints it, or only its title or document; - reads standard input.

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
