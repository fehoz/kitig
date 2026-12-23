# mipuz

mipuz finds `z-index` declarations on rules with no positioning, flex or grid context that would make them apply.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
On a static box outside a flex or grid parent the property does nothing. Developers raise the number to very large values trying to lift a menu above content, and the real cause stays hidden. The declaration looks purposeful to anyone reading it, so nobody thinks to question the line during later debugging.

## How it decides
It reports z-index in rules lacking a position other than static or another stacking property in the same rule; values of auto are ignored since they request no stacking.

## Example
Input with the mistake:
```
.dropdown {
  z-index: 9999;
}
```
The finding that `mipuz components/` prints:
```
menu.css:2:3  z-index on a static element is ignored
```

## Fix
Add position: relative to the element or apply the z-index to the positioned ancestor that needs it.

## Usage
```sh
mipuz components/
mipuz --strict menu.css
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | ignore possible flex or grid item status |
| `--ignore SELECTOR` | skip a selector, repeatable |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: mipuz
  run: mipuz components/
```

## Limits
Flex and grid items accept z-index without positioning, which cannot be known from one rule. Cascaded position values are not resolved.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
