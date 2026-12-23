# tubev

tubev checks `calc()` additions that mix unitless numbers with lengths, such as `calc(100% - 20)`.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A plain number cannot be added to a length, so the whole value is invalid at computed time. The property reverts and the box jumps. It happens often after a variable loses its unit in a theme file, often only on the screens where that component appears.

## How it decides
It infers the type of each term, including literal custom property definitions, and reports sums of numbers and dimensions; zero written without a unit is still a number inside calc.

## Example
Input with the mistake:
```
:root { --pad: 8; }
.a { margin: calc(100% - var(--pad)); }
```
The finding that `tubev vars.scss` prints:
```
vars.scss:2:20  cannot subtract unitless --pad from a percentage
```

## Fix
Give the value a unit, or multiply it by a unit length such as 1px.

## Usage
```sh
tubev vars.scss
tubev --strict components/*.css
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report unknown variable types |
| `--format json` | emit findings as JSON lines |
| `--theme FILE` | read custom property values from a theme file |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: tubev
  run: tubev vars.scss
```

## Limits
Properties set from script have unknown types. Registered properties with declared syntax are not yet consulted.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
