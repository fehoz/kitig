# vinov

vinov finds vendor prefixed declarations placed after the standard property they should precede.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
The last declaration wins when a browser understands both, so the old prefixed behaviour replaces the standard one. Rendering differs between engines. The list of near identical lines gets reordered by sorting tools without notice, and users of one browser report a difference nobody reproduces.

## How it decides
It reports a prefixed property appearing later in a rule than its unprefixed form; both property prefixes and value prefixes are compared.

## Example
Input with the mistake:
```
.g {
  user-select: none;
  -webkit-user-select: text;
}
```
The finding that `vinov legacy.css` prints:
```
legacy.css:3:3  prefixed user-select follows the standard declaration
```

## Fix
Put prefixed versions first and the standard property last, or let a build step add prefixes.

## Usage
```sh
vinov legacy.css
vinov --strict vendor/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | report all hand written prefixes |
| `--keep LIST` | prefixed properties with no standard form |
| `--format json` | emit findings as JSON lines |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: vinov
  run: vinov legacy.css
```

## Limits
Differences in values between the two may be deliberate. It does not know which browsers still need the prefix.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
