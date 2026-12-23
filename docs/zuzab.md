# zuzab

zuzab checks SCSS files that still use `@import` instead of `@use` or `@forward`.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Sass has deprecated its import rule, and it places every variable and mixin in one global namespace where later files overwrite earlier ones. Upgrading the compiler turns warnings into build failures. Existing files keep working until then, which turns a routine dependency upgrade into urgent work.

## How it decides
It reports Sass imports, ignoring plain CSS imports of URLs or files ending in .css; forwarding statements are inspected under the same rule.

## Example
Input with the mistake:
```
@import "variables";
@import "mixins";
```
The finding that `zuzab styles/**/*.scss` prints:
```
main.scss:1:1  Sass @import is deprecated
```

## Fix
Load members with @use and re-export shared ones with @forward. The migration tool shipped with Sass can help with renaming.

## Usage
```sh
zuzab styles/**/*.scss
zuzab --allow vendor/ main.scss
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--allow DIR` | skip third party folders |
| `--strict` | treat findings as errors |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: zuzab
  run: zuzab styles/**/*.scss
```

## Limits
It does not rewrite namespaced references for you. Indented syntax files are read only when named.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
