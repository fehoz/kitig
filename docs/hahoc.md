# hahoc

hahoc audits `@extend` of placeholder or class selectors across media query boundaries in SCSS.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Sass cannot extend a selector defined outside the media block from inside it, and compilation fails or, in other arrangements, produces unexpected selector groups. The error appears when a responsive variant is added later. The extend line looks like a mixin call, so a harmless looking addition stops the whole build.

## How it decides
It resolves each extend target and compares the media context of the two places; nested media blocks and mixin bodies are followed as well.

## Example
Input with the mistake:
```
%base { padding: 1em; }
@media print { .b { @extend %base; } }
```
The finding that `hahoc scss/` prints:
```
_buttons.scss:2:20  cannot @extend %base from inside @media
```

## Fix
Use a mixin with @include for styles that must work inside media queries. The mixin keeps each context self contained and predictable.

## Usage
```sh
hahoc scss/
hahoc --strict _buttons.scss
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report every @extend for review |
| `--load-path DIR` | resolve targets in used modules |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: hahoc
  run: hahoc scss/
```

## Limits
Targets produced by interpolation are not resolved. It does not estimate output size.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
