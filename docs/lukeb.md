# lukeb

lukeb finds `var()` or `env()` used inside media query conditions, where they are not supported.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Custom properties belong to elements, and a media query is evaluated before any element styles, so the condition never matches. A breakpoint token appears to work in the editor and does nothing in the browser. Tokenising breakpoints is a common refactor, leaving the refactored layout broken at exactly those widths.

## How it decides
It inspects the prelude of media and container queries for var references; the same test applies to custom properties inside range syntax.

## Example
Input with the mistake:
```
@media (min-width: var(--bp-md)) {
  .nav { display: flex; }
}
```
The finding that `lukeb tokens.css` prints:
```
tokens.css:1:20  var() cannot be used in a media query condition
```

## Fix
Define breakpoints as Sass variables or custom media in a build step that writes literal values.

## Usage
```sh
lukeb tokens.css
lukeb --strict src/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--allow-env` | accept env() where a preprocessor resolves it |
| `--format json` | emit findings as JSON lines |
| `--quiet` | list file names only |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: lukeb
  run: lukeb tokens.css
```

## Limits
Build plugins that substitute the value make the source valid, which the check cannot know. It does not suggest the literal value.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
