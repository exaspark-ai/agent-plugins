# The files of a design canvas

- [The index](#the-index)
- [A board](#a-board)
- [Rules that fail without an error](#rules-that-fail-without-an-error)
- [Lists, states and links](#lists-states-and-links)
- [DESIGN.md](#designmd)
- [PRODUCT.md](#productmd)

## The index

`design/canvas.json` says which boards there are and where they lie:

```json
{
  "v": 3,
  "title": "Harbor Coffee",
  "launch": { "view": "canvas" },
  "pages": [{ "id": "shop", "name": "Shop" }],
  "boards": {
    "Main.dc.html": { "x": 0, "y": 0, "w": 1440, "h": 1800, "title": "Home", "page": "shop", "expand": "fill" },
    "HomePhone.dc.html": { "x": 1520, "y": 0, "w": 390, "h": 844, "title": "Home, phone", "page": "shop" }
  },
  "order": ["Main.dc.html", "HomePhone.dc.html"],
  "notes": {},
  "designSystems": []
}
```

- A board needs three things: its file `design/<name>.dc.html`, its entry in `boards`, and its place in `order`. The first board is called `Main.dc.html`. Names start with a letter and have no spaces.
- `x`, `y`, `w` and `h` are pixels on the canvas. Leave 80 between boards in a row and 120 between rows. A phone screen is 390 × 844, a web page 1280 to 1440 wide.
- `"expand": "fill"` marks a page that grows with the window and scrolls. Its root has no fixed width. A phone screen, a poster or a social image has no `expand`, and its root has exactly the size of the board.
- `"is_interactive": true` belongs on boards whose buttons and inputs really work.
- Keep every key and entry you are not changing, also those you do not know.

## A board

One complete HTML file. Everything visible is markup inside `<x-dc>`, with inline styles, because that is what people edit on the canvas.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Pickup</title>
</head>
<body>
<x-dc>
<helmet>
<style>
body { margin: 0; font-family: system-ui, sans-serif; background: #ffffff; color: #171717; }
a { color: #0f5c4d; } a:hover { color: #0a4338; }
</style>
</helmet>
<div style="width: 390px; height: 844px; box-sizing: border-box; padding: 24px; display: flex; flex-direction: column; gap: 16px">
  <h1 style="margin: 0; font-size: 28px; line-height: 1.2">Pick up today</h1>
  <sc-for list="{{ times }}" as="time" hint-placeholder-count="3">
    <button type="button" onClick="{{ time.pick }}" style="{{ time.look }}">{{ time.label }}</button>
  </sc-for>
</div>
</x-dc>
<script type="text/x-dc" data-dc-script data-props='{"accent":{"editor":"color","default":"#0f5c4d"},"$preview":{"width":390,"height":844}}'>
class Component extends DCLogic {
  state = { picked: '9:15' };
  renderVals() {
    const accent = this.props.accent ?? '#0f5c4d';
    return {
      times: ['9:00', '9:15', '9:30'].map((label) => ({
        label,
        pick: () => this.setState({ picked: label }),
        look: `min-height: 48px; border-radius: 12px; border: 1px solid ${label === this.state.picked ? accent : '#d4d4d4'}; background: #ffffff; font-size: 16px`,
      })),
    };
  }
}
</script>
</body>
</html>
```

`$preview` repeats the size of the board. `data-props` holds the few settings worth a control on the canvas, such as an accent color or a dark version. Texts are not among them: write them straight into the markup.

## Rules that fail without an error

- `{{ name }}` only looks a value up, also `{{ user.name }}`. It cannot calculate. Work it out in `renderVals()` and return it.
- Close every element and quote every attribute. `data-props` is JSON in single quotes, with `&#39;` for an apostrophe and `&amp;` for `&` inside it.
- Every board has the `data-dc-script` block, even an empty `class Component extends DCLogic { renderVals() { return {}; } }`. It is plain JavaScript without imports or types.
- Do not build elements in the script, and do not call an API. A board shows a design. ExaSpark supplies the runtime, so do not add one.
- Lay groups out with flex or grid and `gap`. Equal columns are `repeat(3, minmax(0, 1fr))`.
- Icons are inline SVG or come from the design system. No emoji, no `<iframe>`, no `<object>`.
- Fonts come from a Google Fonts `<link>` inside `<helmet>`. Pictures are `https://` addresses that do not expire. Files of your own, pictures and fonts, lie in `design/assets/` and are written `assets/bowl.webp`; from any other folder they do not load.

## Lists, states and links

| You need | Write |
|---|---|
| A list | `<sc-for list="{{ items }}" as="item" hint-placeholder-count="3">…</sc-for>`, with `{{ item.name }}` and `{{ $index }}` inside |
| A condition | `<sc-if value="{{ open }}" hint-placeholder-val="{{ true }}">…</sc-if>` |
| A click | `onClick="{{ pick }}"`, where `renderVals()` returns the function `pick` |
| Another board inside this one | `<dc-import name="Card" item="{{ item }}" hint-size="100%,120px"></dc-import>` for `Card.dc.html` |
| A link to another screen | `<a href="Cart.dc.html">Cart</a>`. Style the link itself as the button |

Each board keeps its own state. A flow that has to remember something is one board with several `<sc-if>` screens.

## DESIGN.md

The product's colors, type and spacing. The site's code reads them from the block at the top. A board does not, so write the same values into it. The text below the block is for components, behavior and tone.

```yaml
---
schema: spk.design.v1
name: Harbor Coffee
defaultTheme: light
brand: { primary: '#0F5C4D' }
themes:
  light: { background: '#FFFFFF', foreground: '#171717', primary: '#0F5C4D', primary-foreground: '#FFFFFF' }
  dark: { background: '#141414', foreground: '#FAFAFA', primary: '#7FD1BE', primary-foreground: '#0B2620' }
typography:
  body: { family: [system-ui, sans-serif], size: 16px, weight: 400, lineHeight: 1.5 }
radius: { sm: 4px, md: 8px, lg: 12px, full: 9999px }
spacing: { control: 8px, panel: 24px, section: 40px }
layout: { contentMaxWidth: 1200px }
---
```

There are no other top-level fields but `fonts`, and `typography` also takes `heading` and `mono`. Themes also take `card`, `popover`, `secondary`, `muted`, `accent`, `destructive`, `success` and `warning`, each with its `-foreground`, and `border`, `input`, `ring` and `chart-1` to `chart-5`. A sidebar has `sidebar-background`, `sidebar-foreground`, `sidebar-primary`, `sidebar-accent`, `sidebar-border` and `sidebar-ring`. A color is a quoted hex value, `rgb()`, `hsl()` or `oklch()`, not a variable. Unknown fields are refused.

## PRODUCT.md

The screens the product has, how people move between them, and what it must do.

```yaml
---
schema: spk.product.v1
screens:
  - id: home
    title: Home
    path: /
  - id: order
    title: "Order: status and pickup time"
    path: /orders/[id]
    requirements:
      - pickup
flows:
  - id: open-order
    from: home
    to: order
    action: Tap an order
requirements:
  - id: pickup
    title: Customers choose a pickup time
    scope: included
---
```

`scope` is `included`, `excluded` or `later`. Every id that is used is also listed. Quote a title with a colon in it.
