# linof

linof finds `font-size` set in viewport units alone, which ignores the user's zoom and text size settings.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Text sized purely in vw does not grow when the page is zoomed, so readers who need larger text cannot get it. It also becomes tiny on phones. The design looks right on the designer's screen at default zoom, so the accessibility failure ships without anyone choosing it.

## How it decides
It reports font-size values that use viewport units without an added rem or em term or a clamp with relative bounds; root and component level declarations are both inspected.

## Example
Input with the mistake:
```
.headline {
  font-size: 5vw;
}
```
The finding that `linof typography.css` prints:
```
typography.css:2:14  5vw text does not respond to zoom
```

## Fix
Combine a relative part with the viewport part, for example calc(1rem + 2vw), inside clamp bounds.

## Usage
```sh
linof typography.css
linof --strict scss/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require clamp even when rem is present |
| `--ignore SELECTOR` | skip decorative display text |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: linof
  run: linof typography.css
```

## Limits
It does not test the rendered size at any viewport. Root font sizes set in viewport units are reported only at the root rule.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
