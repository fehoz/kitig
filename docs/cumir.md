# cumir

cumir audits sticky elements whose ancestor selector sets `overflow: hidden`, which creates a scroll container and stops them sticking.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Sticky boxes stick relative to the nearest ancestor with a scrolling mechanism, and hidden overflow counts as one. A header that stuck yesterday stops after someone adds clipping to fix a shadow. Nothing connects the two edits in the diff, and the person fixing the shadow never sees the header.

## How it decides
It matches selectors with position sticky against ancestor selectors that declare overflow other than visible or clip; shorthand overflow values with two keywords are read for both axes.

## Example
Input with the mistake:
```
.wrap { overflow: hidden; }
.wrap .toc { position: sticky; top: 0; }
```
The finding that `cumir page.scss` prints:
```
page.scss:2:14  .toc cannot stick because .wrap creates a scroll container
```

## Fix
Replace hidden with clip on the ancestor, or move the clipping to an element that does not contain the sticky one.

## Usage
```sh
cumir page.scss
cumir --strict css/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also warn for overflow-x alone |
| `--ignore SELECTOR` | skip intentional scroll panes |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: cumir
  run: cumir page.scss
```

## Limits
It sees only nesting expressed in selectors. Scrolling panes meant to host sticky headers are valid and need suppression.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
