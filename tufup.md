# tufup

tufup finds Sass `/` division that should use `math.div` or `calc`.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
The slash is deprecated as a division operator because CSS uses it as a separator, and newer compiler versions will emit it literally. Spacing and widths silently become invalid strings. Old code compiles today with only a warning that scrolls past, and nobody connects the warning with the broken page later.

## How it decides
It detects slash operations between Sass expressions outside calc and outside properties where a slash is valid CSS; division inside map lookups and function arguments is included.

## Example
Input with the mistake:
```
$col: 100% / 12;
.c { width: $col; }
```
The finding that `tufup grid.scss` prints:
```
grid.scss:1:13  slash used for Sass division
```

## Fix
Use math.div(100%, 12) after @use "sass:math", or wrap the expression in calc. Treat the compiler warnings as errors until all are gone.

## Usage
```sh
tufup grid.scss
tufup --strict scss/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include slashes between literals |
| `--fix-preview` | show the math.div form |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: tufup
  run: tufup grid.scss
```

## Limits
Whether two literals were meant as a ratio cannot always be known. Compiled CSS has already lost the information.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
