# sibip

sibip finds flex items with long text content where `flex: 1` lacks `min-width: 0` and overflow is meant to truncate.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A flex item will not shrink below its content width by default, so ellipsis never appears and the row pushes past its container. Short demo strings fit, and a long title from real data breaks the layout. The truncation rules look complete, and the problem tends to be discovered by a customer.

## How it decides
It reports rules that combine text-overflow ellipsis with flex growth but set no min-width or overflow that allows shrinking; logical sizing equivalents are treated the same as physical ones.

## Example
Input with the mistake:
```
.title {
  flex: 1;
  white-space: nowrap;
  text-overflow: ellipsis;
}
```
The finding that `sibip row.css` prints:
```
row.css:4:3  ellipsis cannot apply while min-width is auto
```

## Fix
Add min-width: 0 and overflow: hidden to the flex item. Test the component with a very long title to confirm it.

## Usage
```sh
sibip row.css
sibip --strict components/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | check nested children of flex items too |
| `--format json` | emit findings as JSON lines |
| `--column` | apply the same rule to min-height in column layouts |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: sibip
  run: sibip row.css
```

## Limits
The parent's flex direction is often unknown from one rule. Text inside deeper descendants may need the same fix and is missed.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
