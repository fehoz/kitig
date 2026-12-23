# dupul

dupul finds `outline: none` or `outline: 0` on focus styles with no visible replacement indicator.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Keyboard users lose track of where they are on the page. Mouse testing never reveals the loss. The line is usually added to remove a ring a designer disliked on click, so people navigating by keyboard cannot complete even simple tasks.

## How it decides
It reports outline removal in rules that target focusable elements unless a focus or focus-visible rule adds a border, shadow or background change; both shorthand and longhand outline properties are read.

## Example
Input with the mistake:
```
button:focus {
  outline: none;
}
```
The finding that `dupul reset.css` prints:
```
reset.css:2:3  focus outline removed without replacement
```

## Fix
Style :focus-visible with a clear outline or box shadow instead of removing the indicator. Tab through the page to confirm every control shows focus.

## Usage
```sh
dupul reset.css
dupul --strict styles/*.scss
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | require an outline replacement, not a colour change |
| `--ignore SELECTOR` | skip containers focused only by script |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: dupul
  run: dupul reset.css
```

## Limits
The contrast of the replacement indicator is not measured. Scripted focus rings cannot be detected.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
