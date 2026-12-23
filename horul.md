# horul

horul finds `id` selectors and long descendant chains that push specificity so high that later overrides need `!important`.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Each override must match or beat the earlier weight, which leads to escalation and fragile styles. Themes and state classes stop working. A selector copied from the inspector looks precise and safe, and the next author adds even more weight to compete.

## How it decides
It computes specificity for every selector and reports those above the configured limit; pseudo-classes and attribute selectors are counted as the specification defines.

## Example
Input with the mistake:
```
#page div.content ul li a.link { color: red; }
```
The finding that `horul --max 0,3,0 src/` prints:
```
legacy.scss:1:1  specificity (1,2,4) exceeds 0,3,0
```

## Fix
Target a single class on the element, or wrap the context in :where() to add no weight.

## Usage
```sh
horul --max 0,3,0 src/
horul --strict legacy.scss
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--max TRIPLE` | highest allowed specificity |
| `--strict` | also forbid any id selector |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: horul
  run: horul --max 0,3,0 src/
```

## Limits
A high value is a maintenance smell rather than a failure. Specificity added by nesting in compiled Sass is only seen after compile.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
