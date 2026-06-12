# silicate

A minimalist design system. One stylesheet. No classes. No build step.
Style raw HTML and let the content do the work.

> The browser already knows how to render text. We give it just enough help —
> readable measure, comfortable leading, honest contrast — and step out of the
> way.

## Lineage

silicate is the direct descendant of three short manifestos:

- [motherfuckingwebsite.com](https://motherfuckingwebsite.com/) — _the
  browser's defaults are already good._
- [bettermotherfuckingwebsite.com](http://bettermotherfuckingwebsite.com/) —
  _seven lines of CSS make them better._
- [thebestmotherfucking.website](https://thebestmotherfucking.website/) —
  _a little more, but not much._

silicate keeps the spirit and adds the bare minimum a real product needs:
a token system, dark mode, focus styles, and styled coverage of every
HTML element you'll actually use.

## Principles

1. **Content first.** Markup carries meaning; CSS only refines it.
2. **Style elements, not classes.** If a tag exists for the job, use it.
   No `.btn`, no `.card` — `<button>`, `<article>`.
3. **One file, no dependencies.** The whole system is `silicate.css`.
   Drop it in. Done.
4. **Tokens, not magic numbers.** Every value is a `--silicate-*` custom
   property. Override at `:root` to retheme.
5. **Light + dark, by default.** Honors `prefers-color-scheme`. The user
   wins, not us.
6. **Accessible by default.** Visible focus rings, real contrast, generous
   tap targets, semantic landmarks.
7. **Print is a first-class medium.** Pages reflow and ink stays cheap.
8. **No JavaScript.** The system is presentation; behavior is your
   business.

## Use it

Copy `silicate.css` into your project, or install it:

```sh
npm install silicate-css
```

```html
<link rel="stylesheet" href="silicate.css">
<!-- or, from a CDN -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/silicate-css@0.1.0/silicate.css">
```

That's the whole API. Now write HTML.

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Hello</title>
  <link rel="stylesheet" href="silicate.css">
</head>
<body>
  <h1>Hello</h1>
  <p>This is already styled.</p>
</body>
</html>
```

Open `index.html` in this repo for the full living showcase.

## Tokens

All design decisions are exposed as CSS custom properties under the
`--silicate-*` namespace.

### Type

| Token                       | Default                          | Purpose                          |
| --------------------------- | -------------------------------- | -------------------------------- |
| `--silicate-font-sans`      | system UI sans stack             | Body and headings                |
| `--silicate-font-mono`      | system UI mono stack             | Code, kbd, samp                  |
| `--silicate-font-size`      | `1.125rem` (18px)                | Body size                        |
| `--silicate-line-height`    | `1.6`                            | Body leading                     |
| `--silicate-measure`        | `38rem` (~70 chars)              | Max line length                  |

### Space

A geometric scale (~1.5×) from `--silicate-space-1` (0.25rem) to
`--silicate-space-7` (3.5rem). Use `4` for default block flow, `5`/`6`
for section breathing room.

### Shape

| Token                       | Default | Purpose                          |
| --------------------------- | ------- | -------------------------------- |
| `--silicate-radius`         | `4px`   | Corners: code, inputs, buttons   |
| `--silicate-focus-width`    | `2px`   | Focus ring thickness             |

### Color

Each color is a single `light-dark()` pair; `color-scheme` picks the side.

| Token                            | Light       | Dark       | Purpose                       |
| -------------------------------- | ----------- | ---------- | ----------------------------- |
| `--silicate-fg`                  | `#1a1a1a`   | `#e8e8e6`  | Body text                     |
| `--silicate-bg`                  | `#fafaf7`   | `#111`     | Page background               |
| `--silicate-muted`               | `#666`      | `#999`     | De-emphasized text            |
| `--silicate-rule`                | `#ddd`      | `#333`     | Borders, hairlines            |
| `--silicate-accent`              | `#0a66c2`   | `#6cb6ff`  | Links, focus rings, controls  |
| `--silicate-accent-visited`      | `#6b3fa0`   | `#c9a3ff`  | Visited links                 |
| `--silicate-surface`             | `#f0f0eb`   | `#1c1c1c`  | Code blocks, kbd backgrounds  |
| `--silicate-selection`           | `#ffec99`   | `#5a4d1f`  | Text selection, marks         |
| `--silicate-danger`              | `#b3261e`   | `#ff8a80`  | Invalid form fields           |

## Retheming

Override tokens at `:root` (or any scope). No build, no plugin. The whole
system lives in the `silicate` cascade layer, so your unlayered CSS wins
every specificity fight by default.

```css
:root {
  --silicate-measure: 42rem;
  --silicate-accent: light-dark(#c2410c, #fb923c);
  --silicate-font-sans: "Inter", system-ui, sans-serif;
}
```

Want a brand palette? Set `--silicate-fg`, `--silicate-bg`, and
`--silicate-accent` as `light-dark()` pairs. That's it.

## Dark mode and theme toggles

silicate follows `prefers-color-scheme` out of the box. To offer a manual
toggle, flip `color-scheme` — every token follows:

```css
[data-theme="light"] { color-scheme: light; }
[data-theme="dark"]  { color-scheme: dark; }
```

The two-line script that sets `data-theme` is yours to write — behavior
is your business (principle 8).

## Element coverage

silicate styles every element you'll ship: sectioning, headings, text,
lists, code, blockquote, tables, figures, forms, disclosure, media,
rules. See [`docs/elements.md`](docs/elements.md) for the per-element
reference, or open `index.html` for the live version.

If you reach for a `<div class="…">`, ask first: is there a tag for this?

## What silicate does *not* include

By design:

- No grid system. Use CSS grid or flexbox where you need them.
- No utility classes. Add your own if your project warrants them.
- No icons, no JS components, no themes-as-a-package.
- No opinions about your build pipeline.

silicate is a foundation. Build on top of it; don't fight it. When you do
need a real-world layout (nav, two columns, callouts), see
[`docs/cookbook.md`](docs/cookbook.md) for the smallest amount of code
that will get you there honestly.

## Where silicate sits

Classless CSS is a healthy niche — water.css, simple.css, pico, sakura,
mvp.css all live here. silicate's bets, relative to the neighbors:

- **A namespaced token system** (`--silicate-*`) as the explicit, documented
  API — not just "some variables you can poke at."
- **A cascade layer**, so overriding never means out-specificity-ing the
  framework.
- **Print as a first-class medium**, not an afterthought.
- **Docs that teach the philosophy** — the elements reference and cookbook
  are half the product. When you need a layout, we show you the honest
  five lines rather than shipping a grid system.
- **Deliberately small surface.** No components, no JS, no themes-as-a-package.
  If you outgrow it, it gets out of your way instead of fighting you.

## Project layout

```
silicate/
├── README.md         — you are here
├── CHANGELOG.md      — what's landed
├── LICENSE           — MIT
├── silicate.css      — the design system, one file
├── index.html        — living showcase + style guide
└── docs/
    ├── elements.md   — per-element behavior reference
    └── cookbook.md   — recipes for common patterns
```

## Status

Foundation. Tokens, base elements, light/dark, print. Enough to build a
real page today. More will land as we use it in anger. See the
[CHANGELOG](CHANGELOG.md).

## License

[MIT](LICENSE).
