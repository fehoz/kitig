# zered

zered finds `font-family` stacks that end without a generic family keyword.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
If the named fonts fail to load or are not installed, the browser falls back to its default serif, which changes the look and the line lengths. The developer has the font locally and sees nothing. A stack of two names looks complete, and the difference is noticed only by some visitors.

## How it decides
It reads font-family and font shorthand values and checks that the last entry is a generic keyword or a variable; system font keywords are accepted as a final entry.

## Example
Input with the mistake:
```
body {
  font-family: "Inter", "Helvetica Neue";
}
```
The finding that `zered base.css` prints:
```
base.css:2:16  font stack has no generic fallback
```

## Fix
End the list with sans-serif, serif, monospace or system-ui as appropriate. Match fallback metrics where layout stability matters a lot.

## Usage
```sh
zered base.css
zered --strict scss/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require variables to resolve to a generic keyword |
| `--ignore FAMILY` | skip icon fonts |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: zered
  run: zered base.css
```

## Limits
Fallback metrics are not compared. Icon fonts often should not have a text fallback and need ignoring.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
