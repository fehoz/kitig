# lalar

lalar finds `pointer-events: none` used to disable controls that remain reachable by keyboard.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
The mouse can no longer click, but Tab and Enter still activate the button or link. A form may be submitted twice by keyboard users. Visually the control looks and feels disabled during testing, so the fault reaches production and causes duplicate requests.

## How it decides
It reports the declaration on selectors matching disabled or loading states of interactive elements without a related disabled attribute selector; class names that signal a busy state are included.

## Example
Input with the mistake:
```
a.is-disabled {
  pointer-events: none;
}
```
The finding that `lalar states.scss` prints:
```
buttons.css:2:3  link is still keyboard operable despite pointer-events none
```

## Fix
Use the disabled attribute or remove the href and set aria-disabled in markup. Confirm with the keyboard that the action can no longer run.

## Usage
```sh
lalar states.scss
lalar --strict buttons.css
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report all uses on interactive selectors |
| `--states LIST` | class names that mean disabled |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: lalar
  run: lalar states.scss
```

## Limits
Scripts may already block the keyboard action, which the check cannot see. Decorative overlays using the property are ignored.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
