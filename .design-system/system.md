# Datasheet: the blogo design system

The stylesheet is `public/css/datasheet.css`. It replaces `public/css/main.css`
and uses the class names that the components already use. The site does not
link it yet. The swap steps are at the end of this file.

The design comes from andrea.bio. That page is an 80-column technical
datasheet: one monospace face, ink on white, one rust accent, and uppercase
section labels over full-width rules. This system applies those rules to a
blog.

## Direction

**Personality:** precision and density. The page reads like a component
datasheet, not a magazine.

**Foundation:** neutral. Pure white paper and near-black ink, as on the source.

**Depth:** borders only. The one exception is the hard offset shadow of a
"boxed part" (see Components).

**Signature elements:**

1. The masthead row: the site name on the left, the description on the right,
   one rule beneath.
2. The section label: an uppercase heading over a full-width ink rule.
3. The post list as datasheet rows: a date column on the left, the entry on the
   right.
4. Tags as an inline list with bullet separators: `ai • deno • htmx`.
5. Rust marks state and values: hover, focus, the current page, emphasis, and
   the literal values in code.

## Sourced and derived values

The source page has no dark theme, code, tags, forms, or long prose. The values
for those are derived. Each table marks its source.

## Tokens

### Color

| Token          | Light                | Dark                    | Source  | Use                          |
| -------------- | -------------------- | ----------------------- | ------- | ---------------------------- |
| `--paper`      | `#ffffff`            | `#141413`               | sourced | Page background              |
| `--paper-shade`| `#f2f2f0`            | `#232321`               | derived | Inline code fill, diff add   |
| `--ink`        | `#1a1a1a`            | `#e6e4df`               | sourced | Text, rules, borders         |
| `--ink-muted`  | `#5e5e5e`            | `#a3a19b`               | derived | Meta, excerpts, captions     |
| `--rust`       | `#b13b1e`            | `#e57a5a`               | sourced | State, emphasis, code values |
| `--rule`       | `#1a1a1a`            | `#e6e4df`               | sourced | Section label rules          |
| `--rule-faint` | `#dcdcd8`            | `#34342f`               | derived | Separators between rows      |
| `--link-line`  | ink at 25%           | ink at 30%              | sourced | Resting link underline       |
| `--backdrop`   | ink at 40%           | black at 60%            | derived | Dialog backdrop              |

Contrast, measured with the WCAG 2 formula:

| Pair                  | Light | Dark  |
| --------------------- | ----- | ----- |
| ink on paper          | 17.40 | 14.51 |
| ink on paper-shade    | 15.53 | 12.39 |
| ink-muted on paper    | 6.48  | 7.14  |
| ink-muted on shade    | 5.78  | 6.09  |
| rust on paper         | 5.98  | 6.38  |
| rust on paper-shade   | 5.33  | 5.45  |
| rust against ink      | 2.91  | 2.28  |
| rule-faint on paper   | 1.38  | 1.47  |

Rust against ink is below 3:1. Rust must never be the only signal of a state.
The current page also has a 2px underline. The other links have a 1px
underline. Emphasis is also slanted. The focus outline is 2px.

The source shows its tagline in ink at 55% opacity, which is `#818181` on white
and measures 3.90. That is below the 4.5 minimum for text, so `--ink-muted` is
darker than the source value. `--rule-faint` is decoration and has no minimum.

A Mermaid diagram always has the light palette and a fixed `#1a1a1a` stroke
color. The dark theme inverts it with a filter. After the filter, an edge
measures 11.40 and a label 9.26 against the diagram background.

### Type

One face: JetBrains Mono, self-hosted at 400 and 600. The source uses Berkeley
Mono, a commercial face. JetBrains Mono is the free substitute. The source
loads weight 400 only and has no letter-spacing. Weight 600 is derived: a blog
needs it for titles and subheadings. Letter-spacing stays at zero, so each
character is one column.

| Token            | Value                         | Use                         |
| ---------------- | ----------------------------- | --------------------------- |
| root size        | `clamp(0.875rem, ..., 0.9375rem)` | 14px on a phone, 15px wide |
| root line-height | `1.6`                         | Prose. The source uses 1.17 for ASCII art. |
| `--size-small`   | `0.8125em`                    | Meta, tags, code blocks     |
| `--size-body`    | `1em`                         | Text and every heading but the title |
| `--size-title`   | `1.5em`                       | Post and page titles        |
| `--weight-bold`  | `600`                         | Titles, labels, code keywords |

Hierarchy comes from case, weight, rules, and space, not from size. Only the
page title is larger than the body text. Code ligatures are off, so `->` reads
as two characters. `em` is rust and slanted. The italic face is not hosted,
so the browser slants the regular face.

### Grid

Vertical space is counted in lines (`rlh`, the root line height). Horizontal
space is counted in columns (`ch`).

| Token          | Value       | Use                                   |
| -------------- | ----------- | ------------------------------------- |
| `--line`       | `1rlh`      | Gap between blocks                    |
| `--half-line`  | `0.5rlh`    | Gap after a heading                   |
| `--quarter-line` | `0.25rlh` | Gap between a label and its rule      |
| `--col`        | `1ch`       | Inline padding unit                   |
| `--indent`     | `4ch`       | List indent. The source has `tab-size: 4`. |
| `--sheet`      | `80ch`      | Width of the sheet                    |
| `--date-col`   | `12ch`      | Date column of a post row             |
| `--gutter`     | `16px`      | Side padding of the sheet, as on the source |
| `--space-xl`   | `2rlh`      | Alias for inline styles in the TSX    |

### Glyphs

The font has two files per weight. The Latin subset (229 code points, about
21 KB) draws all ordinary text. The full JetBrains Mono v2.304 file (1317 code
points, about 92 KB) draws only arrows, math, box drawing, blocks, shapes,
and dingbats (`U+2190-22FF, U+2500-25FF, U+2700-27BF`). A browser loads the
full file only for a page that uses one of those characters.

So `───`, `┌─┐`, `░`, `→`, `⇐`, and `✕` all render in JetBrains Mono and align
to the column grid. ASCII diagrams in code blocks line up. Section rules still
use CSS borders, because a border spans any width and a glyph run does not.

## Components

| Component     | Classes                                   | Rule |
| ------------- | ----------------------------------------- | ---- |
| Masthead      | `.site-header`, `.site-branding`          | Name and description on one row, rule beneath |
| Navigation    | `.site-nav`                               | Uppercase text links; icon buttons pushed to the end, 44px targets |
| Section label | `.post-list-header h1`, `.main-content > h1`, `.content h2`, `.topic-section h2`, `.rss-content h2`, `.about-content h2`, `dialog h2` | Uppercase, 1px ink rule beneath, start-aligned |
| Post row      | `.post-list`, `.post-card`                | Date column at 60ch container width and up; stacked below. Search result rows use the same row without the date column |
| Tag list      | `.tags`, `.tag-grid`, `.tag`              | Inline, bullet-separated, muted, rust on hover, target at least 24px high |
| Prose         | `.content`                                | One blank line between blocks |
| Code block    | `.content pre`, `.hljs-*`                 | 1px ink box on paper; bold keywords, rust values (strings, numbers, literals), muted comments, ink names |
| Diagram       | `.mermaid-diagram`                        | Light palette with fixed ink; inverted by a filter in the dark theme; not inverted in print |
| Quote         | `.content blockquote`                     | Dashed box, muted text |
| Table         | `.content table`                          | Uppercase header over an ink rule, faint row rules |
| Boxed part    | `button.copy`, `dialog`, search submit     | 1px ink border plus a hard shadow of 1ch by half a line; rust text on hover |
| Search result | `.search-result-link`                     | One link per row in the dialog |
| Footer        | `.site-footer`                            | Rule, then one muted line |

The boxed part is the only element with a shadow. The shadow marks a thing that
the reader can operate. A button press removes the shadow and moves the button
into its place.

## Swap steps

1. In `src/components/Layout.tsx`, change the stylesheet link from
   `/css/main.css` to `/css/datasheet.css`. Or replace the content of
   `main.css`.
2. Remove the palette button from `Layout.tsx`, the `togglePalette` code from
   `public/js/site.js`, the `data-palette` attribute, and the palette part of
   the theme init script. Until then, the stylesheet hides the button.
3. Set the `theme-color` meta and `manifest.json` `theme_color` to `#1a1a1a`.
4. Optional: format `formattedDate` as `YYYY/MM/DD`. The source uses that form,
   and it fills the 12ch date column.
5. Delete `main.css` when nothing links to it.

The classes `u-shell` and `u-flow-lg` occur in `SearchResults.tsx`, but no
stylesheet defines them. This system keeps that state.

Print uses the light palette in both themes and hides the navigation, the
dialog, and every button.

## Decisions

| Decision | Rationale | Date |
| --- | --- | --- |
| JetBrains Mono, not Berkeley Mono | Berkeley Mono is commercial; JetBrains Mono is already self-hosted | 2026-11-11 |
| CSS borders for section rules | A border spans any width; a glyph run does not | 2026-11-11 |
| Full font behind a `unicode-range` | Box drawing and arrows render in JetBrains Mono; ordinary pages keep the 21 KB subset | 2026-11-11 |
| Line height 1.6, not 1.17 | The source value suits ASCII art, not paragraphs | 2026-11-11 |
| One accent, no second syntax hue | The source uses one spot color | 2026-11-11 |
| Rust for code values, bold for keywords | Strings and names had the same ink. A keyword is clear from its word; a value is not | 2026-11-11 |
| No letter-spacing | The source has none, and tracking breaks the `ch` grid | 2026-11-11 |
| Fixed gutter of 16px | `env(safe-area-inset-*)` is 0 without `viewport-fit=cover` | 2026-11-11 |
| Space in `rlh` and `ch` | The source aligns to a character grid | 2026-11-11 |
