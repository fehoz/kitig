# totam

totam detects Sass variables interpolated missing inside custom property values, which are emitted literally.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Sass does not evaluate SassScript in custom property declarations, so `--c: $brand` writes the text $brand into the CSS. Every consumer of the property gets an invalid value. It looks identical to a normal assignment, so the colour or size silently disappears from consumers.

## How it decides
It reports custom property values containing a Sass variable or function outside interpolation braces; nested maps and lists inside such values are also examined.

## Example
Input with the mistake:
```
$brand: #06c;
:root { --brand: $brand; }
```
The finding that `totam tokens.scss` prints:
```
tokens.scss:2:18  $brand is written literally into --brand
```

## Fix
Interpolate the value as #{$brand}. Inspect the compiled CSS to confirm the real value appears.

## Usage
```sh
totam tokens.scss
totam --strict themes/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also check function calls |
| `--fix-preview` | show the interpolated form |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: totam
  run: totam tokens.scss
```

## Limits
It cannot know if literal text with a dollar sign was intended. Quoted strings are skipped.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
