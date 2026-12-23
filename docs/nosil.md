# nosil

nosil detects `scroll-behavior: smooth` set globally without a reduced-motion exception.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Smooth scrolling across a long page moves a lot of content and can cause discomfort, and it also slows in-page navigation. The preference a user set in their system is overridden. It is a single line that feels like a free improvement, and affected users are unlikely to file a clear report.

## How it decides
It reports the declaration on html, body or universal selectors when not wrapped in a no-preference motion query; inherited values from these root selectors reach the whole page.

## Example
Input with the mistake:
```
html {
  scroll-behavior: smooth;
}
```
The finding that `nosil base.scss` prints:
```
global.css:2:3  smooth scrolling ignores reduced motion preference
```

## Fix
Wrap the rule in @media (prefers-reduced-motion: no-preference). Keyboard and script navigation then respect the preference too.

## Usage
```sh
nosil base.scss
nosil --strict global.css
```
Exit status is 0 when nothing is found, 1 when there are findings and 2 when the input cannot be read.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include smooth scrolling on any container |
| `--format json` | emit findings as JSON lines |
| `--fix-preview` | show the wrapped rule |

## In CI
Use it as one step among other linters: it checks a single thing and says exactly where the problem is.
```yaml
- name: nosil
  run: nosil base.scss
```

## Limits
Smooth scrolling requested from script is not covered. Small scroll containers are usually acceptable.

## Status
This page is a specification: it describes what the check reports and why. No packaged release exists; the behaviour above is the contract an implementation has to meet.
