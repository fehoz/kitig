# duren

duren checks `aspect-ratio` rules that also fix both `width` and `height`, which makes the ratio ignored.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
When both dimensions are definite the ratio has nothing to compute, so media boxes distort on narrow screens. The declaration stays in the file and suggests the shape is protected. The conflict arrives when a height is added for one layout, which is when the images start to look stretched.

## How it decides
It reports rules declaring aspect-ratio together with non-auto width and height; equivalent logical sizing properties are considered too.

## Example
Input with the mistake:
```
.thumb {
  width: 300px;
  height: 200px;
  aspect-ratio: 16 / 9;
}
```
The finding that `duren media.css` prints:
```
media.css:4:3  aspect-ratio is ignored with fixed width and height
```

## Fix
Leave one dimension auto so the ratio can determine it. Object fit can protect the picture if both must stay.

## Usage
```sh
duren media.css
duren --strict cards/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--strict` | also check values arriving from other rules in the file |
| `--format json` | emit findings as JSON lines |
| `--ignore SELECTOR` | skip intentional fallbacks |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: duren
  run: duren media.css
```

## Limits
Percentage heights that resolve to auto are treated as fixed and may be over reported. Content driven overflow is not considered.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
