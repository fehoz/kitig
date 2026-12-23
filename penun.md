# penun

penun checks hover-only reveal rules that hide controls with no matching `:focus` or `:focus-within` state.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A menu or delete button that appears only on hover cannot be reached by keyboard and behaves oddly on touch screens. Mouse users never notice. The hidden element and the hover rule look like a neat design detail, so keyboard users never learn that the control exists.

## How it decides
It finds rules that change display, visibility or opacity on hover and looks for equivalent focus based selectors; sibling and descendant reveal patterns are both covered.

## Example
Input with the mistake:
```
.row .del { opacity: 0; }
.row:hover .del { opacity: 1; }
```
The finding that `penun table.css` prints:
```
table.css:2:1  .del is revealed on hover but not on keyboard focus
```

## Fix
Add a :focus-within selector alongside the hover one, or keep the control visible. Tab through each row to confirm the button appears.

## Usage
```sh
penun table.css
penun --strict components/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also require a touch media query alternative |
| `--format json` | emit findings as JSON lines |
| `--ignore SELECTOR` | skip decorative elements |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: penun
  run: penun table.css
```

## Limits
It cannot tell decoration from controls. Script that toggles classes on focus is not seen.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
