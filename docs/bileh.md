# bileh

bileh checks `position: sticky` rules that declare no `top`, `bottom`, `left` or `right` offset.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Without an inset the element has no threshold at which to stick, so it scrolls away like any other block. Authors often blame the parent's overflow and spend time on the wrong problem. The single word sticky reads as if it were sufficient, and nothing in the inspector marks the declaration as ineffective.

## How it decides
It looks for sticky positioning and requires at least one inset property or the inset shorthand in the same rule or a matching variant; variants include the same selector inside media or support queries.

## Example
Input with the mistake:
```
th {
  position: sticky;
  background: white;
}
```
The finding that `bileh header.css` prints:
```
layout.scss:2:3  sticky element has no inset offset
```

## Fix
Add an offset such as top: 0 next to the position declaration. Scroll the page to confirm that the header now stays.

## Usage
```sh
bileh header.css
bileh --strict layout/*.scss
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require the offset in the very same rule block |
| `--format json` | emit findings as JSON lines |
| `--quiet` | print only totals |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: bileh
  run: bileh header.css
```

## Limits
Offsets supplied by a utility class on the element cannot be joined to this rule. It does not check ancestors that block sticking.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
