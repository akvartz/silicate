# Changelog

## 0.1.0 — 2026-06-12

First cut. Everything below.

### Changed

- **Cascade layer.** The whole system now lives in `@layer silicate`, so
  unlayered project CSS always wins — no specificity fights.
- **`light-dark()` colors.** Every color token is a single `light-dark()`
  pair instead of duplicated light/dark blocks. Manual theme toggles are
  now one line: set `color-scheme` on any scope.
- **Logical properties.** `padding-inline-start`, `border-inline-start`,
  `margin-inline-end`, `text-align: start` — blockquotes, lists, tables,
  and form controls now flow correctly in RTL scripts.
- **Shape tokens.** Border radius (`--silicate-radius`) and focus ring
  width (`--silicate-focus-width`) are tokens, not magic numbers. Inline
  code and `<kbd>` corners went from 3px to the shared 4px.
- Headings get `text-wrap: balance`; paragraphs get `text-wrap: pretty`.
- Smooth scrolling for users who haven't asked for reduced motion, and
  `scroll-margin` on `:target` so anchor jumps don't pin content to the
  top edge.

### Added (post-foundation)

- **`<dialog>`** styling with a dimmed `::backdrop` for modal use.
- **`<progress>` / `<meter>`** fill their container; **`<optgroup>`**
  labels are bold and upright.
- **Classless form validation.** `:user-invalid` fields get a
  `--silicate-danger` border — no classes, no JS.
- **`--silicate-danger`** color token.
- **Focus ring for `<summary>`** matching the rest of the system.
- **npm package** (`silicate-css`) and a GitHub Pages deploy of the
  showcase.
- **CI.** stylelint + html-validate on every push and pull request.

### Fixed

- **`pre code` font-size compounding.** Code inside `<pre>` matched both the
  `code` and `pre` font-size rules and rendered at ~0.88em; it now inherits
  the `pre` size.
- **Non-text inputs.** `type="file"`, `type="range"`, and `type="color"`
  no longer get the text-input border, padding, and background forced on
  their native chrome.
- **Disabled buttons.** Disabled styling now uses `:disabled` (so
  `<fieldset disabled>` counts too) and covers `input[type="submit"|"button"|"reset"]`,
  not just `<button>`.
- **Button alignment.** `input[type="submit"]` no longer inherits the
  text-input bottom margin, so it sits level with `<button>`.
- **Print.** `<pre>` wraps instead of clipping at the page edge.
- **Showcase practices what the docs preach.** `index.html` now uses
  `<main>`, keeps its heading specimen inside an `<article>`, drops the
  inline JavaScript, swaps the hotlinked photo for an inline SVG (works
  offline), and adds `scope="col"` to table headers.

### Added (foundation)

- **Foundation.** Token-driven single-file stylesheet that styles raw HTML.
- **Tokens.** Type, space, and color scales as `--silicate-*` custom
  properties. Light + dark via `prefers-color-scheme`.
- **Element coverage.** Headings, body text, links, lists, code, blockquote,
  tables, figures, forms, disclosure, media, rules.
- **Print styles.** Page reflow, neutralized link color, surface backgrounds
  for code.
- **Showcase.** `index.html` exercises every styled element and doubles as
  the living style guide.
- **Docs.**
  - `README.md` — philosophy, principles, install, token surface.
  - `docs/elements.md` — per-element behavior reference.
  - `docs/cookbook.md` — recipes for common patterns without utility classes.
- **More inline coverage.** `<del>`, `<ins>`, and `<sub>`/`<sup>` (scaled
  without disturbing line rhythm).
- **More media coverage.** `<audio>` fills its container; `<iframe>` capped
  at 100% width.
- **Form control accents.** `accent-color: var(--silicate-accent)` at
  `:root` ties checkboxes, radios, ranges, and progress bars into the
  palette; checkboxes and radios sized up to 1.125em for honest tap targets.
- **Cookbook recipe** for horizontally scrolling wide tables.
- **License.** MIT.
