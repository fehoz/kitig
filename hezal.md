# hezal

hezal lints shorthand declarations that silently reset longhands set earlier in the same rule.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Writing background after background-image, or font after line-height, restores the omitted parts to initial values. The earlier line has no effect. Both declarations are present in the diff, so reviewers assume both apply, and it stays unnoticed in reviews of the diff.

## How it decides
It maps each shorthand to its longhands and reports a later shorthand that overrides an earlier longhand in one block; logical shorthands are compared with their longhands in the same way.

## Example
Input with the mistake:
```
.hero {
  background-repeat: no-repeat;
  background: url(a.png);
}
```
The finding that `hezal hero.css` prints:
```
hero.css:3:3  background resets background-repeat declared above
```

## Fix
Write the shorthand first and follow it with the specific longhands, or fold the value into it.

## Usage
```sh
hezal hero.css
hezal --strict components/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include logical property pairs |
| `--ignore PROP` | skip a shorthand |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: hezal
  run: hezal hero.css
```

## Limits
Overrides across separate rules are part of normal cascading and ignored. Variables inside shorthands are not expanded.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
