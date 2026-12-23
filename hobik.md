# hobik

hobik checks quoted generic keywords such as `"sans-serif"` in font stacks, which name a font that does not exist.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Quoting turns the keyword into a family name, so the generic fallback never applies. The mistake is harmless while the first font loads, then the page drops to the browser default. Quotes look correct because other names in the list have them.

## How it decides
It reports generic family keywords that appear inside quotation marks.

## Example
Input with the mistake:
```
h1 { font-family: Georgia, "serif"; }
```
The finding that `hobik theme.scss` prints:
```
theme.scss:1:29  "serif" in quotes is treated as a font name
```

## Fix
Remove the quotes around generic family keywords.

## Usage
```sh
hobik theme.scss
hobik --fix-preview css/
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--fix-preview` | show the unquoted stack |
| `--format json` | emit findings as JSON lines |
| `--strict` | also flag quoted system-ui and math |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: hobik
  run: hobik theme.scss
```

## Limits
Fonts that really are named like a keyword are very unlikely and need suppression. Sass string output is checked after compile.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
