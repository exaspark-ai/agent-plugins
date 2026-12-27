---
name: exaspark-creative-brand
description: Make images and video for an ExaSpark project and keep them on brand. Covers hero images, product photos, illustrations, cutouts, promo videos, editing a picture, uploading files, and the brand kit with logo, colors, type and tone. Use when a site has placeholder pictures, when the user asks for a visual or a video, wants a logo or brand colors used, or has files to add to the project. Generating uses the user's credits.
---

# Images, video and brand

Pictures and videos belong to the project as assets. What you generate has a public address that a page can use at once. What was uploaded has none: the page needs it among the site's own files.

## Before you generate

1. Read what the brand looks like: `exaspark creative brand get --json`, and `DESIGN.md` and `PRODUCT.md` in the project.
2. Look at what is there already: `exaspark creative assets list --search "hero"`.
3. `exaspark creative models --json` lists the models with their settings and prices. Leave `--model` out unless the default cannot do what you need, and never write a model ID from memory.

Every picture costs credits, and a video costs many times more. Make what was asked for without asking again. The free plan has only a few pictures in all, and no video. When a page only happens to need photos, generate the few that matter most, such as the hero, and take the rest from the user's own files or from free stock photos (CC0).

## Make an image

```sh
exaspark creative image "A potter's hands shaping a clay bowl, morning light from the left, linen apron, muted greens, calm empty space on the right" \
  --option size=1920x1080 --title "Hero" --json
```

- **Shape:** `size=<width>x<height>` gives exactly that. `aspectRatio` is only a hint. What the model cannot do is replaced by the nearest it can, and `note` in the answer says so.
- **Prompt:** say what is in the picture, the light, the framing, and where the page puts its text. Set the text itself in the page, not in the picture.
- **Same thing again:** `--reference <assetId>` edits that picture, or keeps its product, person or style in a new one. Repeat it for several. A variation of a good picture starts from that picture, not from words alone.
- **Cut something out:** `--reference <assetId> --option layerDecomposition=true` splits one PNG or JPEG into its background and up to 16 transparent layers. Every one of them costs credits. Look at them and take the one you need.
- **Look at it before you use it:** `exaspark creative assets download <assetId> --out /tmp/hero.png`. A file saved in the project would stop the next push. Check hands, faces, the product, and anything that looks like writing.

## Make a video

```sh
exaspark creative video "The bowl turns slowly on the wheel, camera moves closer" \
  --reference <assetId> --option referenceMode=first_frame --option durationSeconds=5 --title "Wheel" --json
```

It takes minutes and needs a plan with video. Start from a picture that is already right: with `referenceMode=first_frame` the video begins with exactly that one.

## Use it in the site

`exaspark creative assets get <assetId> --json` has the address of a generated picture in `asset.publicUrl`. Ask for the width the page shows:

```tsx
<img
  src={`${publicUrl}?x-tos-process=image/resize,w_1600/format,webp`}
  width={1600} height={900} alt="A potter shaping a bowl in the morning light"
/>
```

- `alt` says what the picture shows, and is empty for decoration. With `width` and `height` the page does not jump.
- The picture for shared links (`openGraph.images`) takes `w_1200/format,jpg`.
- `downloadUrl` in the same answer stops working after a while. Keep it out of pages.
- A phone app shows the same address with `expo-image`. One that has to work offline carries a downloaded copy.

**The user's own photos, and free ones from the web,** have no `publicUrl`. Commit them with the site: `apps/web/public/photos/shop.webp` is `/photos/shop.webp` on the page. Shrink them first to the size the page shows, rarely more than 1600 pixels wide and a few hundred KB, because nothing does it later. A long video belongs on a video service. Use only what the user may use.

`exaspark creative assets upload ./photo.jpg` and `exaspark creative assets import <url>` bring a file into the project's library, to generate from it with `--reference` or for the brand kit. A picture can have 32 MB, or 30 as a reference, a video 100 MB and audio 15 MB. `import` takes pictures and videos only.

Then show a preview, and publish if the user asked for it (`exaspark-launch`).

## The brand kit

ExaSpark's own Agent uses it for what it generates, and so do you: put its colors, type and guidance into the prompt, and its logos in `--reference`. A change replaces the whole kit, so start from what is there:

```sh
exaspark creative brand get --json > /tmp/brand.json
exaspark creative brand set /tmp/brand.json
```

`brandKit` has `name`, up to six `colors` as `#rrggbb`, `typography`, `guidance` (tone, subjects, what to avoid), up to six `assetIds` for logos and examples, and `enabled`. Each text is a single line, `guidance` up to 1,200 characters. A kit that is not `enabled` is not used, so leave it out of your prompts too. Turn it on when the user wants that. Leave `revision` in the file, so that nobody's change is overwritten. The kit decides how pictures and videos look, and `DESIGN.md` how the site does (`exaspark-design-canvas`). When they name different colors, tell the user and ask which are right.

`exaspark creative canvas get main` reads the board where these pictures lie. It is not the design canvas of the screens.

## When it fails

| What you see | What to do |
|---|---|
| `creative_request_invalid`, `creative_options_invalid` | The message names the setting that does not fit and what does. Nothing was charged |
| `insufficient_credits`, `image_limit_reached`, `video_requires_plan` | The credits or the free plan's pictures are used up, or the plan has no video. Show the user the address in `next` |
| `wait_timeout` | It is still being made. `exaspark ops wait <operationId>`, never the same request again |
| It failed | Read the message. If it is about the subject, a reference or a setting, change that in a new request. Otherwise `exaspark ops retry <operationId>` sends the same one again |
| `creative_asset_review_pending` | A photo that goes into a video is reviewed first. Try again in a few minutes |
| `creative_asset_review_rejected` | That photo cannot be used for a video. Choose another |
| Not what was meant | Change one thing in the prompt, with the last result as `--reference` |
| 409 on `creative brand set` | Somebody saved in between. Read the kit again and repeat your change |

## Without a terminal

`creative_models_list`, `image_create`, `video_create`, `operation_wait`, `operation_retry`, `assets_list`, `asset_get`, `asset_import`, `brand_kit_get` and `brand_kit_update` do the same. `asset_upload_start` answers with the address the file's bytes go to, and `asset_upload_complete` finishes it. To put an uploaded photo on a page, ask ExaSpark's Agent with `delegate_start` and name its asset ID. The connection may leave them out: they are in the tool group `creative`, and `https://builder.exaspark.ai/mcp/all` has every group.

Next: `exaspark-launch` publishes the pages that use them, and `exaspark-design-canvas` puts them on a board.

Every command of this skill: [references/commands.md](references/commands.md).
