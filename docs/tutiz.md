# tutiz

tutiz checks `transition` declarations for properties that cannot interpolate, such as `display` or `height: auto` changes.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Browsers switch these values instantly unless special opt-ins are used, so the planned fade or slide never happens. The author adds longer durations and sees no change. The transition line itself is valid syntax, so the design is assumed to be broken in the browser.

## How it decides
It compares listed transition properties with their values in state rules of the same selector and reports discrete or keyword sized changes; initial and final values are taken from the base and state selectors.

## Example
Input with the mistake:
```
.p { height: 0; transition: height .3s; }
.p.open { height: auto; }
```
The finding that `tutiz accordion.scss` prints:
```
accordion.scss:2:11  height cannot animate to auto
```

## Fix
Animate grid-template-rows or max-height, or enable size interpolation where your targets support it. Confirm the motion in every browser you intend to support.

## Usage
```sh
tutiz accordion.scss
tutiz --strict ui/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | ignore allow-discrete and interpolate-size opt-ins |
| `--format json` | emit findings as JSON lines |
| `--states LIST` | class names that mark states |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: tutiz
  run: tutiz accordion.scss
```

## Limits
State changes applied by script through inline styles are invisible. Browser support for newer opt-ins is not tested.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
