# buzug

buzug detects selector lists where one unsupported or invalid selector causes the whole rule to be dropped.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A comma separated list is rejected entirely if any selector is unknown, so combining a vendor pseudo-element with a normal class removes the styling everywhere else. It works in one browser and vanishes in another. Grouping identical styles looks like good practice, so the breakage is often found only by users elsewhere.

## How it decides
It reports lists that mix engine specific pseudo-classes or pseudo-elements with other selectors outside is() or where(); forgiving selector functions are recognised as safe containers.

## Example
Input with the mistake:
```
input::-webkit-slider-thumb,
input::-moz-range-thumb { width: 1em; }
```
The finding that `buzug range.css` prints:
```
range.css:1:1  mixed engine pseudo-elements invalidate the rule in both browsers
```

## Fix
Write a separate rule for each engine specific selector. Repeating a few declarations is the price of reliability.

## Usage
```sh
buzug range.css
buzug --strict inputs/*.scss
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include newer pseudo-classes with partial support |
| `--format json` | emit findings as JSON lines |
| `--ignore SELECTOR` | permit a known safe list |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: buzug
  run: buzug range.css
```

## Limits
Engines sometimes accept each other's prefixed selectors for compatibility. The support table may lag behind new releases.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
