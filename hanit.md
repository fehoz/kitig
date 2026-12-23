# hanit

hanit detects media queries ordered so that a later, broader `min-width` rule overrides a narrower one.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Cascade order decides between rules of equal specificity, so a 600px block placed after a 1200px block wins on large screens too. The wide layout never appears. Appending new breakpoints at the end of a file is a natural editing habit, and the mistake remains until someone views a very wide screen.

## How it decides
It reports pairs of min-width queries, or max-width queries, that set the same property on the same selector in an order that hides one; only queries in the same nesting context are compared with each other.

## Example
Input with the mistake:
```
@media (min-width: 1200px) { .g { gap: 4rem; } }
@media (min-width: 600px) { .g { gap: 2rem; } }
```
The finding that `hanit page.css` prints:
```
page.css:2:34  gap overrides the value meant for 1200px and wider
```

## Fix
Order min-width queries from small to large and max-width queries from large to small. A shared breakpoint mixin helps keep that order consistent.

## Usage
```sh
hanit page.css
hanit --strict responsive/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report differing selectors with equal specificity |
| `--format json` | emit findings as JSON lines |
| `--order-only` | report ordering even without shared properties |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: hanit
  run: hanit page.css
```

## Limits
Order across separately loaded files depends on the page. Cascade layers can change the outcome and are considered only when declared.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
