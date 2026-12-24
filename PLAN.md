# Plan for rattle_outline

Markdown as a flat list of blocks, for programs that store, search or cite notes
piece by piece. It is no renderer. Pure, `#![total]`, one pass over the lines.

## Blocks

| Kind | What |
|---|---|
| `Front` | `---` on the first line up to the next `---` or `...`; without an end, or with a blank second line, it is no front matter |
| `Heading(level)` | `#` to `######`, and one line of text underlined with `===` or `---` |
| `Item` | a list item that isn't inside another, with all that is nested in it |
| `Code` | a fence of three or more backticks or tildes, up to its end or the end of the text |
| `Rule` | `---`, `***` or `___` |
| `Text` | everything else: paragraphs, quotes, tables, HTML, indented code |
| `Blank` | blank lines between blocks |

Each has its bytes, its lines, and `under`: the heading it stands under, as an
index into the list. A heading's own `under` is the next heading up, so following
it gives the heading path.

## Decisions

- **The blocks tile the text.** Blank lines are blocks too, so that joining all
  spans gives the input back, byte for byte. A block starts where the last ended;
  the code can't say anything else.
- **Nesting stays inside the item.** A line indented by two more than the open
  item belongs to it, also after a blank line. A fence inside an item hides what looks
  like a heading or an item.
- **Not CommonMark.** Where the two differ it is listed in the README.

## To prove

1. Total.
2. `outline(text)`: the first block starts at 0, each starts where the one before
   it ended, none is empty, the last ends at the text's length.

## To test

Every kind and every pair of neighbours; nested lists, loose lists, fences in
items; front matter with and without an end; CRLF; no newline at the end; empty
text; random texts from scraps (spans join, lines add up, `under` points to an
earlier heading of a lower level); planted bugs; a large file for speed.
