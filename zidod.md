# zidod

zidod checks `height: 100vh` on full-screen mobile layouts where the collapsing browser toolbar hides content.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
On many phones 100vh matches the viewport with the toolbar retracted, so bottom buttons sit under the browser chrome on first load. Desktop testing never shows it. The unit sounds like exactly the visible height, and reports arrive only from people using certain handsets.

## How it decides
It reports height and min-height of 100vh without a following dynamic or small viewport unit declaration in the same rule; calculated values that subtract from the full viewport are included.

## Example
Input with the mistake:
```
.shell {
  height: 100vh;
}
```
The finding that `zidod screens/*.css` prints:
```
app.scss:2:11  100vh may exceed the visible mobile viewport
```

## Fix
Keep the vh line as fallback and follow it with height: 100dvh or 100svh. Test on a real phone, since desktop emulation hides the toolbar.

## Usage
```sh
zidod screens/*.css
zidod --allow-min-height app.scss
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--allow-min-height` | accept 100vh used as min-height |
| `--unit dvh` | replacement unit to suggest |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: zidod
  run: zidod screens/*.css
```

## Limits
Desktop only products may not care. It cannot know whether the element contains controls near the bottom.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
