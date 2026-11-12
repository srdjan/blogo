# Fonts

The site uses one face, JetBrains Mono v2.304. These WOFF2 files are subsets
of the vendored source in `vendor/jetbrains-mono/`. Do not edit them by hand.

Run `deno task fonts:subset` to rebuild them. The task needs `uv` and Python
3.14. It writes the files here and rewrites the generated `@font-face` block
in `public/css/datasheet.css`.

| File                         | Characters                                   | Loads on                       |
| ---------------------------- | -------------------------------------------- | ------------------------------ |
| `jetbrains-mono-latin-*`     | Latin, punctuation, the footer signature     | every page                     |
| `jetbrains-mono-latin-ext-*` | Accented Latin letters                       | pages that use them            |
| `jetbrains-mono-arrows-400`  | Arrows                                       | pages that use them            |
| `jetbrains-mono-math-400`    | Math operators                               | pages that use them            |
| `jetbrains-mono-technical-400` | Technical symbols                          | pages that use them            |
| `jetbrains-mono-drawing-400` | Box drawing, blocks, geometric shapes        | pages that use them            |
| `jetbrains-mono-symbols-400` | Miscellaneous symbols and dingbats           | pages that use them            |

Each `unicode-range` lists only the characters that the subset has. An emoji
that the font lacks never triggers a download. The subsets keep no ligature
tables, because the stylesheet turns ligatures off.
