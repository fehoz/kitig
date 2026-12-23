# pisil

pisil detects `transform`, `opacity` or `filter` on ancestors that trap `position: fixed` or high z-index descendants in a stacking context.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A transformed or filtered parent becomes the containing block for fixed children, so a modal scrolls with the card or is clipped under a neighbour. The bug appears only when the animation class is added. The two rules live far apart in the stylesheet, so the usual response is to keep raising numbers without effect.

## How it decides
It pairs descendant selectors using position fixed with ancestor selectors in the same files that set transform, perspective or filter; properties that create stacking contexts on the ancestor are listed in the finding.

## Example
Input with the mistake:
```
.card { transform: translateY(0); }
.card .modal { position: fixed; inset: 0; }
```
The finding that `pisil styles/` prints:
```
app.scss:2:16  fixed .modal is positioned against transformed .card
```

## Fix
Move the overlay outside the transformed element or remove the transform when the overlay is open.

## Usage
```sh
pisil styles/
pisil --include-will-change app.scss
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--include-will-change` | treat will-change transform the same way |
| `--strict` | also report opacity below one for stacking order |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: pisil
  run: pisil styles/
```

## Limits
Only relationships visible in selectors are detected. Components composed at runtime may nest elements the check never sees.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
