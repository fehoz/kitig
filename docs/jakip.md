# jakip

jakip finds `calc()` expressions with `+` or `-` not surrounded by spaces, which invalidates the declaration.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
The grammar requires whitespace around these operators, so `100% -20px` parses as two values and the browser drops the line. The element falls back to its default size. Minified looking expressions are easy to write and look mathematically fine, yet nobody receives an error message about it.

## How it decides
It tokenises the contents of calc, min, max and clamp and reports additive operators lacking whitespace on either side; unary signs that belong to a number are not treated as operators.

## Example
Input with the mistake:
```
.side {
  width: calc(100% -240px);
}
```
The finding that `jakip theme.css` prints:
```
theme.css:2:21  missing space around - inside calc()
```

## Fix
Put a space on both sides of every plus and minus inside math functions. Multiplication and division do not require the spaces.

## Usage
```sh
jakip theme.css
jakip --strict src/**/*.scss
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also check spacing in nested var() fallbacks |
| `--fix-preview` | show the corrected expression |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: jakip
  run: jakip theme.css
```

## Limits
Values assembled through Sass interpolation are checked only in compiled form. It does not verify that units are compatible.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
