# pawus

pawus checks for `align-items`, `justify-content` or `gap` on rules that never set a flex or grid display.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
These alignment properties act only inside a flex, grid or multicolumn container, so a block element ignores them. Centering silently fails. The declaration reads exactly like working code copied from another component, which sends the author looking for a specificity conflict instead.

## How it decides
It reports container alignment properties in rules without display flex, inline-flex, grid or inline-grid, following nested and extended rules within the file; block layout alignment is recognised only when a target option allows it.

## Example
Input with the mistake:
```
.hero {
  justify-content: center;
  align-items: center;
}
```
The finding that `pawus ui/*.scss` prints:
```
card.css:2:3  justify-content needs a flex or grid container
```

## Fix
Add display: flex or display: grid to the rule, or remove the alignment declarations. Verify the alignment with content shorter than the container.

## Usage
```sh
pawus ui/*.scss
pawus --strict card.css
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | do not assume display is set elsewhere |
| `--ignore SELECTOR` | skip modifier classes, repeatable |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: pawus
  run: pawus ui/*.scss
```

## Limits
Modifier classes applied alongside a flex base class are valid and hard to tell apart. Newer block alignment support is not assumed.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
