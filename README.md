# rattle-outline

Markdown as a flat list of blocks, for [Rattle](https://github.com/anthropics/rattle):
headings, paragraphs, list items, code, front matter and the blank lines between
them, each with its bytes, its lines and the heading it stands under. For programs
that store, search or cite notes piece by piece. It renders nothing. Pure and
total; it does no IO.

> **Status: experimental.** Proved total and panic-free, and it is proved that the
> blocks join back into the text exactly. Which kind a line gets is tested, not
> proved. No outside review yet.

## Use

```starlark
bazel_dep(name = "rattle_outline", version = "0.1.0")
```

```rattle
use rattle_outline::{Kind, outline, path, title};

let blocks = outline(text);
for block in blocks.iter() {
    // block.kind, bytes block.start..block.end, lines block.first_line..=block.last_line
}
// The headings that block 7 stands under, outermost first:
for &place in path(blocks.as_slice(), 7).iter() {
    // title(text, &blocks[place])
}
```

| Kind | What it is |
|---|---|
| `Front` | `---` on the first line, up to the next `---` or `...`. Without an end, or with a blank second line, it is no front matter |
| `Heading(level)` | `#` to `######`, or one line of text underlined with `===` or `---` |
| `Item` | A list item that isn't inside another, with everything nested in it |
| `Code` | A fence of three or more backticks or tildes, up to its end, or to the end of the text |
| `Rule` | `---`, `***` or `___`, also with blanks between |
| `Text` | Everything else: paragraphs, quotes, tables, HTML, indented code |
| `Blank` | Blank lines between two blocks |

`path(blocks, place)` gives the headings above a block, `title(text, block)` a
heading without its marks, and `fields(text)` the simple `key: value` lines of the
front matter.

## What is proven, and what is only tested

**Proven**, for every text:

- Every function ends, and none panics, overflows or reads out of bounds
  (`#![total(derives)]`).
- The first block starts at byte 0, each of the others starts where the one before
  it ended, none is empty, and the last ends at the end of the text. It is the
  contract of `outline`, stated in `specs/Lib.antt`. So nothing in a text is lost
  or given twice, whatever it holds.

**Tested:** the kinds, the line numbers and the headings. `tests/cases` runs 53
cases, one of them over 30,000 made-up texts in which every block's lines are
counted again and its heading is looked for in a slower way. Seventeen planted bugs
were tried. Three did not build, because the proof failed, and the tests caught the
other fourteen. It reads 4 MB of documents in 10 ms on a small cloud server, and 4 MB
of the worst input tried in 0.2 s.

## Limits

It reads the Markdown that people write in notes, and is not a CommonMark parser:

- A line belongs to an open item if it is indented by two more than the item,
  whatever the item's marker. An item, heading or rule that is indented by one
  more ends it.
- Only a single line of text can be underlined to make a heading. Two lines with
  `---` below are a paragraph and a rule.
- Tables, quotes, HTML and indented code are `Text`, and a list or heading inside a
  quote isn't seen.
- Inside HTML, a comment included, a line that starts with `#` still counts as a
  heading.
- A line that starts with a number and a dot is an item, also in the middle of a
  paragraph.
- Only a newline ends a line, with or without a carriage return before it.
- `path` needs the whole list that `outline` gave, because `under` is a place in it.
- `fields` is no YAML reader. It leaves out list items and nested values, and gives
  `[a, b]`, `|` or a comment after a value as they are written.
- What is proved is about bytes. That each span can be cut from a `&str` is tested.
- Builds for x86-64 Linux only, as its `targets` line says.

## Building

The module depends on `rattle` alone. Point it at a bootstrapped Rattle checkout,
for example with `--override_module=rattle=/path/to/rattle/rattle` or a
`local_path_override` in your root module, and include the registry:

```
common --registry=https://rattle.onle.gs
common --registry=https://bcr.bazel.build
```

## Licence

MIT.
