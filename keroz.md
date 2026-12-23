# keroz

keroz lints Sass `&-suffix` nesting that builds class names impossible to find by searching the source.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A class like .card-title never appears as written, so a developer searching for it finds nothing and assumes it is unused. Deleting or renaming then breaks pages. The nesting looks tidy and reduces typing, and the cost is paid by whoever maintains it later.

## How it decides
It reports parent selector suffixes and lists the compiled class name for each; suffixes joined with hyphens or underscores are both recognised.

## Example
Input with the mistake:
```
.card {
  &-title { font-weight: 700; }
}
```
The finding that `keroz blocks/*.scss` prints:
```
card.scss:2:3  .card-title is assembled by suffix nesting
```

## Fix
Write the full class name as its own selector. Repeating the block name is a small price for searchability.

## Usage
```sh
keroz blocks/*.scss
keroz --depth 2 card.scss
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--depth N` | report only suffixes nested at least this deep |
| `--strict` | include modifier suffixes starting with two dashes |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: keroz
  run: keroz blocks/*.scss
```

## Limits
This is a maintainability convention and not a rendering fault. Names assembled with interpolation are listed only when constant.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
