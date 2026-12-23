# jazup

jazup checks CSS for `width`, `height`, `margin-top` or `margin-bottom` set on inline elements selected by tag, where they have no effect.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Non-replaced inline boxes ignore these properties, so a span or anchor keeps its natural size. The author tweaks the numbers, sees no change and adds more overrides. In review the declarations look valid, and the element type is implied only by the selector, so the intended spacing never reaches the page at all.

## How it decides
It finds rules whose selector targets an inline by default element and that set sizing or vertical margin without changing display or float in the same rule.

## Example
Input with the mistake:
```
span.badge {
  width: 40px;
  margin-top: 8px;
}
```
The finding that `jazup src/styles/*.css` prints:
```
buttons.scss:2:3  width has no effect on an inline element
```

## Fix
Set display to inline-block or block in the same rule, or remove the sizing declarations.

## Usage
```sh
jazup src/styles/*.css
jazup --strict buttons.scss
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report vertical padding that does not push lines apart |
| `--inline-tags LIST` | extra custom elements treated as inline |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: jazup
  run: jazup src/styles/*.css
```

## Limits
Display set by another rule cannot be matched without the document. Class only selectors are skipped because the element is unknown.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
