# dijel

dijel audits media queries whose breakpoints leave gaps or overlaps between `max-width` and `min-width` ranges.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
With max-width 768px and min-width 768px both apply at exactly that width, while 767 and 769 leave a hole. Layouts glitch at one specific tablet size. Each query is correct alone, and the pair is rarely reviewed together, and the fault is easy to dismiss as a rendering glitch.

## How it decides
It collects width queries across the files and compares adjacent boundaries for shared or missing pixel values, including fractional widths; both prefixed range forms and modern range syntax are understood.

## Example
Input with the mistake:
```
@media (max-width: 768px) { .a { } }
@media (min-width: 768px) { .a { } }
```
The finding that `dijel styles/*.scss` prints:
```
main.css:2:20  both ranges match a width of 768px
```

## Fix
Use range syntax such as (width < 768px) and (width >= 768px), or offset one bound.

## Usage
```sh
dijel styles/*.scss
dijel --tolerance 0.02px main.css
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--tolerance LEN` | accepted fractional gap |
| `--strict` | compare queries for different selectors too |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: dijel
  run: dijel styles/*.scss
```

## Limits
Queries built by Sass mixins are read only after compilation. Intentional overlaps need suppression.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
