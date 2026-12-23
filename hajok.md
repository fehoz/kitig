# hajok

hajok checks `@import` statements placed after style rules in CSS, which browsers ignore.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
An import is valid only before other rules apart from charset and layer statements. A late one is discarded and its styles never load. Concatenating files during a build often moves an import into the middle without anyone editing it, with no error shown in the developer console by default.

## How it decides
It records the position of every import relative to rules in each compiled or plain stylesheet; comments and whitespace before the import do not count as rules.

## Example
Input with the mistake:
```
body { margin: 0; }
@import url("print.css");
```
The finding that `hajok dist/app.css` prints:
```
app.css:2:1  @import after a style rule is ignored
```

## Fix
Move imports to the top of the file or inline the content during the build.

## Usage
```sh
hajok dist/app.css
hajok --strict public/*.css
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also report any @import in production bundles |
| `--format json` | emit findings as JSON lines |
| `--allow-layer` | accept preceding @layer statements |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: hajok
  run: hajok dist/app.css
```

## Limits
It checks the files given, not the order in which HTML loads them. Sass imports follow different rules and are skipped.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
