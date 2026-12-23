# zucam

zucam checks `content` values on `::before` and `::after` that carry meaningful text not available to assistive technology or translation.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Generated text may be read inconsistently, cannot be selected and is missed by translation tooling. Warnings such as required or new then reach only some users. It renders perfectly for a sighted tester, so the omission is rarely reported by the team itself.

## How it decides
It reports pseudo-element content strings containing words, ignoring punctuation, icons in private use ranges and empty strings; both single and double colon forms of the pseudo-elements are read.

## Example
Input with the mistake:
```
label.req::after {
  content: " (required)";
}
```
The finding that `zucam form.css` prints:
```
form.css:2:12  meaningful text "(required)" exists only in CSS
```

## Fix
Put the words in the markup and keep pseudo-elements for decoration. An asterisk in the label text also helps sighted users.

## Usage
```sh
zucam form.css
zucam --min-words 1 ui/
```
The exit code is 0 for no findings, 1 for one or more findings, and 2 for input that could not be parsed.

## Options
| Flag | What it does |
|---|---|
| `--min-words N` | smallest text length to report |
| `--allow STRING` | permit a specific string |
| `--format json` | emit findings as JSON lines |

## In CI
Run it as a build step before review. The job fails on the first finding and the log shows the file and line.
```yaml
- name: zucam
  run: zucam form.css
```

## Limits
It cannot tell whether equivalent text also exists in the HTML. Text from attr() is reported only in strict mode.

## Status
This is the written specification of the check, not a released tool. Anything implementing it should produce the finding shown in the example.
