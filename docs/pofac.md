# pofac

pofac detects `clamp()` calls where the minimum exceeds the maximum in the same unit.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
The minimum wins in that case, so the fluid middle value is never used and the size is stuck. Typography stops scaling across screens. The three arguments look plausible until someone compares the outer two, so the intended scaling between small and large screens is lost.

## How it decides
It evaluates the first and third arguments when both are constants in comparable units and reports inverted bounds; negative bounds are compared with their signs taken into account.

## Example
Input with the mistake:
```
h1 {
  font-size: clamp(3rem, 4vw, 2rem);
}
```
The finding that `pofac type.scss` prints:
```
type.scss:2:14  clamp minimum 3rem is greater than maximum 2rem
```

## Fix
Swap or correct the bounds so the first argument is the smaller one. Preview both extremes of the viewport to confirm the scaling.

## Usage
```sh
pofac type.scss
pofac --root-px 16 tokens.css
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--root-px N` | convert rem to pixels for comparison |
| `--strict` | also flag equal bounds |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: pofac
  run: pofac type.scss
```

## Limits
Bounds that depend on viewport units cannot be compared statically. Unknown variables are skipped.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
