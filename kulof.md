# kulof

kulof audits continuous or large-motion animations that have no `prefers-reduced-motion` override.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
People with vestibular disorders can feel ill from parallax, spinning or sliding effects, and their system setting is ignored. Reviewers without the setting enabled see only a pleasant effect. The omission is invisible unless someone looks for it, and nobody on the team hears about it unless a user complains.

## How it decides
It lists selectors with infinite or transform based animations and requires a reduced motion media rule covering each, or a global override; very small opacity fades are not counted as large motion.

## Example
Input with the mistake:
```
.orbit {
  animation: spin 4s linear infinite;
}
```
The finding that `kulof site.scss` prints:
```
site.scss:2:3  infinite animation on .orbit has no reduced motion rule
```

## Fix
Add a prefers-reduced-motion: reduce block that stops or calms the motion. Test with the system preference switched on.

## Usage
```sh
kulof site.scss
kulof --strict css/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include short transitions that move elements |
| `--global-selector SEL` | selector that counts as a global override |
| `--format json` | emit findings as JSON lines |

## In CI
Most value comes from running it on every change, since the mistake is cheap to fix before merge and costly after.
```yaml
- name: kulof
  run: kulof site.scss
```

## Limits
Motion driven by JavaScript or video is not seen. It cannot judge whether an effect is essential.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
