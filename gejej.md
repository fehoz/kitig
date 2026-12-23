# gejej

gejej lints `animation` or `animation-name` references to `@keyframes` that are not defined.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
A missing or misspelled keyframe name means no animation runs and nothing is logged. Loading spinners stay still. The reference and the definition often sit in different partials, so a rename updates only one, and the author assumes the timing values are at fault.

## How it decides
It collects keyframe names from all given files and compares them with names used in animation declarations; both the longhand and the animation shorthand are parsed for names.

## Example
Input with the mistake:
```
.spinner {
  animation: rotat 1s linear infinite;
}
```
The finding that `gejej css/` prints:
```
app.css:2:14  no @keyframes named rotat
```

## Fix
Fix the name or import the file that defines the keyframes. Then watch the element to confirm that motion starts.

## Usage
```sh
gejej css/
gejej --external fadeIn,spin app.css
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--external LIST` | names provided by third party sheets |
| `--strict` | also report unused keyframes |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: gejej
  run: gejej css/
```

## Limits
Names computed by Sass interpolation are resolved only after compiling. Animations started from script are not checked.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
