# kegih

kegih lints `grid-area` names that do not appear in any `grid-template-areas` declaration.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A misspelled area name creates an implicit track, placing the item outside the intended layout. The page gains a mysterious extra column. Both strings look similar, and no tool in the browser flags the difference, and developers then adjust widths to hide the symptom.

## How it decides
It collects area names from templates and line based placement, then reports grid-area identifiers found in neither; implicit names created by named lines are also taken into account.

## Example
Input with the mistake:
```
.page { grid-template-areas: "main aside"; }
.note { grid-area: asside; }
```
The finding that `kegih dashboard.scss` prints:
```
dashboard.scss:2:20  grid area asside is not defined
```

## Fix
Correct the spelling or add the name to the template. Search the stylesheets for similar spellings while you are there.

## Usage
```sh
kegih dashboard.scss
kegih --scope dir layouts/
```
A clean run exits with 0. Findings give 1, and unreadable or unparsable input gives 2.

## Options
| Flag | What it does |
|---|---|
| `--scope file` | match names within one file or a whole directory |
| `--strict` | also report template names never used |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: kegih
  run: kegih dashboard.scss
```

## Limits
Templates defined in other bundles are unknown. Numeric line placement is not validated.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
