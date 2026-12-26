# Kolibri

A color theme for code editors and terminals, with a dark and a light variant. Its colors come from the fiery-throated hummingbird; *Kolibri* means "hummingbird" in German and several other languages.

For now this repository has only the palettes, not ready-made themes for each program.

## Colors

| Color | Dark | Light |
|---|---|---|
| flame | `#eb9070` | `#b34f2a` |
| gold | `#d1ab6a` | `#855900` |
| lichen | `#bfc572` | `#536304` |
| emerald | `#6db272` | `#007908` |
| turquoise | `#6ab4b2` | `#00736e` |
| cerulean | `#83bdf5` | `#0f72bb` |
| crown | `#a19bdc` | `#6759b2` |
| fuchsia | `#df80b9` | `#a12e7b` |
| ruby | `#dc5d5d` | `#a31727` |

## Surfaces and text

| Name | Used for | Dark | Light |
|---|---|---|---|
| `base` | Sidebar, tab bar, status bar | `#0e0d0b` | `#eeecea` |
| `bg` | Editor | `#181715` | `#f7f5f2` |
| `raised` | Current line, hover, widgets | `#242321` | `#e6e4e2` |
| `border` | Borders | `#2c2b29` | `#dcdad8` |
| `muted` | Line numbers, whitespace | `#5c5a58` | `#9a9895` |
| `comment` | Comments | `#83807b` | `#736f6b` |
| `subtle` | Punctuation, operators | `#a6a4a2` | `#4c4a48` |
| `fg` | Text, text cursor | `#d5d4d2` | `#272625` |

## Roles

Which color each part of the code or interface uses. The variants differ only in numbers and constants, so `lichen` has no role in the light one.

| Role | Used for | Dark | Light |
|---|---|---|---|
| `keyword` | Keywords | crown | crown |
| `function` | Functions | flame | flame |
| `type` | Types | turquoise | turquoise |
| `string` | Strings | emerald | emerald |
| `constant` | Numbers, constants | lichen | fuchsia |
| `property` | Properties, fields | cerulean | cerulean |
| `macro` | Macros, attributes | gold | gold |
| `escape` | Escapes, regex, lifetimes | fuchsia | fuchsia |
| `heading` | Markdown headings | crown | crown |
| `link` | Links | cerulean | cerulean |
| `error` | Errors | ruby | ruby |
| `highlight` | Active tab, matches in lists | flame | flame |
| `accent` | Selection, buttons | crown | crown |

## Palette files

The palettes are in [`theme/palette-dark.json`](theme/palette-dark.json) and [`theme/palette-light.json`](theme/palette-light.json). In each file, `accents` holds the colors, `neutrals` the surfaces and text, and `roles` the name of the accent each role uses.

Every color is given as sRGB hex and as OKLCH:

```json
"crown": { "hex": "#a19bdc", "l": 0.72, "c": 0.093, "h": 288 }
```

`l` is lightness from 0 to 1, `c` is chroma, and `h` is hue in degrees. In CSS, that is `oklch(0.72 0.093 288)`.

## License

MIT. See [LICENSE](LICENSE).
