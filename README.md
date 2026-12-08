# Trulle Mono

**Trulle Mono**: For those who like to keep things _tidy_.

Two monospace typefaces for terminals, editors and typesetting, built from
custom [Iosevka](https://github.com/be5invis/Iosevka) build plans.

They are siblings rather than weights of the same face: **Cornered** is a
sans-serif tuned for dense code, **Slab** is a serifed face tuned for prose
you actually read. Both ship in Regular, Bold, Italic and Bold Italic, use
`term` spacing, and carry Iosevka's `default-calt` ligature set.

---

## Two families, two jobs

|                   | **Cornered**                                   | **Slab**                                        |
| ----------------- | ---------------------------------------------- | ----------------------------------------------- |
| Character         | Sans-serif                                     | Serifed uprights, serifless italics             |
| Best for          | Code, terminals, dense listings                | Documentation, prose, LaTeX                     |
| Serif strategy    | Serifs only where they disambiguate (`I`, `J`) | Serifs throughout, including `B C D S`          |
| Lowercase `i` `l` | Semi-tailed                                    | Serifed, asymmetric                             |
| Lowercase `a`     | Double-storey, flat bottom                     | Double-storey, inward-hooked                    |
| Weight (stem)     | 350 / 600                                      | 400 / 600                                       |
| Width             | 630                                            | 630                                             |
| Italic angle      | 2.9°                                           | 2.9°                                            |

Both families share the same disambiguation priorities — a slashed zero, an
unambiguous `1`, and `i` / `l` / `j` that never collapse into one another —
but each solves them with letterforms that suit its own character.

They also share the same 630-unit cell and the same sidebearing settings, so
switching from one to the other keeps every line exactly the same length.

The serifless italic in **Slab** is deliberate: against serifed uprights it
gives comments and string literals a contrast you can see at a glance,
without shouting.

---

## Samples

All samples below are rendered from the shipped TTFs with HarfBuzz and
FreeType at 16 pt on a 2× (Retina) pixel grid, unhinted and with
gamma-correct blending — so ligatures, spacing and stroke weight appear as
they do on a high-density screen.

### Legibility

The pairs that matter: `il1I`, `0OD8B`, `rn` vs `m`, `cl` vs `d`.

<img src=".samples/01-legibility.png" width="508" alt="Legibility test matrix">

### Code — Cornered

JavaScript, Rust, HTML and Clojure, with contextual ligatures active.

<img src=".samples/02-code-cornered.png" width="558" alt="Code sample in Trulle Mono Cornered">

### LaTeX and mathematics — Slab

Greek, mathematical operators and typesetting markup.

<img src=".samples/03-latex-slab.png" width="778" alt="LaTeX and mathematics sample in Trulle Mono Slab">

### Multilingual

English, Swedish, German and French — diacritics, ligatures and quotation
marks.

<img src=".samples/04-languages.png" width="658" alt="Multilingual samples">

### Styles

<img src=".samples/05-styles.png" width="648" alt="Regular, Bold, Italic and Bold Italic in both families">

---

## Installing

Download the TTFs from [`fonts/`](fonts/) and install them.

**macOS** — double-click each file and choose *Install Font*, or:

```sh
cp fonts/*.ttf ~/Library/Fonts/
```

**Linux**

```sh
mkdir -p ~/.local/share/fonts
cp fonts/*.ttf ~/.local/share/fonts/
fc-cache -f
```

**Windows** — select the files, right-click, *Install for all users*.

### Using them

The family names are `Trulle Mono Cornered` and `Trulle Mono Slab`.

WezTerm:

```lua
config.font = wezterm.font("Trulle Mono Cornered")
config.font_size = 14.5
```

Alacritty:

```toml
[font.normal]
family = "Trulle Mono Cornered"
```

VS Code:

```json
"editor.fontFamily": "Trulle Mono Cornered",
"editor.fontLigatures": true
```

CSS:

```css
font-family: "Trulle Mono Slab", ui-monospace, monospace;
```

---

## Credits and licence

Trulle Mono is a custom build of **Iosevka** by Renzhi Li (Belleve Invis).
Iosevka is licensed under the [SIL Open Font License 1.1][ofl], and this
derivative is distributed under the same licence. See [`LICENSE`](LICENSE)
for the full text and the original copyright notice.

[ofl]: https://scripts.sil.org/OFL
