---
name: exaspark-design-canvas
description: Read and edit the design canvas of an ExaSpark project (Spark Canvas, the files design/canvas.json and .dc.html), draw new boards on it, export them, and turn a board into code that matches. Use when the user asks for a mockup, wants to design first, see options or change a screen on the canvas, when code has to match the design, when the repo has a design folder, or for DESIGN.md, PRODUCT.md and the project's documents.
---

# Design canvas

A project's design is a set of files in its repository: boards that people move and edit on a canvas in ExaSpark, and that you read and write as HTML. The canvas, `DESIGN.md` (colors, type, spacing) and `PRODUCT.md` (screens and flows) say what the product should look like. The code follows them.

People edit boards by hand. So get the newest state before you start, change only what was asked, and keep everything else as it is.

```sh
exaspark pull
exaspark design read --json
```

`design read` lists the pages and boards with their sizes and files. Without a canvas it says `exists: false`.

## Turn a board into code

1. **Collect every board of the screen**: desktop, phone, each view behind a click, and the empty, loading and error states. Flows and requirements are in `PRODUCT.md`.
2. **Look at them.** Text alone does not show proportions.

   ```sh
   exaspark design export --board Main.dc.html --scale 2 --out /tmp/main.png
   ```

3. **Read their source** for exact values: the `.dc.html` files and the stylesheets they load. In a project without the code here, `exaspark design read --board Main.dc.html`.
4. **Write the screen with the project's own components.** Colors, type and spacing come from the tokens in `DESIGN.md`, not from copied inline styles. Text comes from the board word for word. Put in real data and real links where the board shows examples.
5. **Compare.** Open your page at the board's width, take a screenshot and put it next to the picture from step 2. Fix what differs in layout, size, color, text and states, then do the same at phone width.
6. Send it with `exaspark-launch`.

A picture from ExaSpark carries its asset ID in the board, as `data-spk-asset-id`. In the page use that asset's `publicUrl` (`exaspark creative assets get <assetId> --json`), not the address in the board. An uploaded picture has none: save it in the site's `public/` folder with `exaspark creative assets download <assetId> --out <path>`.

## Draw or change a board

Read [references/board-format.md](references/board-format.md) before you write a board. Several of its rules fail without an error.

1. Decide what is asked: a change to a board, another version beside it, or a new screen. Options are separate boards next to each other on one page, each with a title that says what is different.
2. Follow `DESIGN.md`. Without one, choose colors, type and spacing for this product, write them there, and use them on every board.
3. Write the `.dc.html` file, and for a new board its entry in `design/canvas.json`. Draw real content: names, prices and texts this product would have. Mark a missing picture as a placeholder.
4. Commit and `exaspark push`. The canvas shows it, unless the answer has a `workspace` field: then do what its `next` says. Check with `exaspark design export`, and look at the result, not only at the exit code.

When the user asked for the design alone, stop there and show them the boards. Otherwise go on and build.

For a new product look, or many screens at once, ExaSpark's own Agent has design tools and references that are not in this skill: `exaspark delegate "Design ..."`.

## Give the design to somebody

`exaspark design export` saves one board as `png`, `jpeg`, `pdf` or `html`. `--format zip` saves the whole canvas with its sources. It exports the newest version on ExaSpark, or the one `--artifact` names, so push first.

## Documents

Briefs, notes and research are Markdown files in `docs/`, `reports/` or `notes/`, or at the top of the project. The user reads and edits them in ExaSpark, and its Agent works from them. These commands change ExaSpark's copy at once. The next version saved there has the change too, so pull before you go on with the code.

```sh
exaspark docs list
exaspark docs read docs/research/interviews.md --out /tmp/interviews.md
exaspark docs write docs/research/interviews.md --from /tmp/interviews.md --expected-version 3
exaspark docs share docs/research/interviews.md
```

`docs share` makes a link that anybody can open. Do that only when the user wants it.

## When it fails

| What you see | What to do |
|---|---|
| `exists: false` | There is no canvas yet. Draw the first board, or let ExaSpark's Agent do it |
| `design_invalid` | The message names the file and the rule it breaks. Fix that, push, export again |
| `design_export_busy` | Another export is running. Wait a moment |
| `design_export_invalid` | The picture would be too large. Choose a smaller `--scale`. A board longer than 8,192 pixels goes out as `html`, or in the `zip` |
| `internal_error` for a picture | Try once more. If it stays, the board's own script fails: export it as `html`, open that file and read the browser's console |
| The board is empty or a value is missing | A name in `{{ }}` is not returned by `renderVals()`, or an element is not closed |
| `source_head_moved` on push | Somebody edited the canvas. `exaspark pull`, keep their change, push again |

## Without a terminal

`design_read` lists boards and returns a board's source, `design_export` returns a picture or file, and `documents_list`, `document_read` and `document_write` handle documents. Boards are files, so changing one needs `source_push` from `exaspark mcp serve`, or `exaspark-delegate`. The connection may leave them out: they are in the tool group `design`, and `https://builder.exaspark.ai/mcp/all` has every group.

Next: `exaspark-launch` to preview and publish what you built.

Every command of this skill: [references/commands.md](references/commands.md).
