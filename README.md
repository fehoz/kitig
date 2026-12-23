# kitig

kitig is a collection of linter check specifications for CSS and SCSS: declarations silently dropped by browsers, layout traps, broken animations and fragile Sass constructs.

## About
The collection serves front end developers and design system maintainers who want to catch stylesheet faults before a page is opened on every device. CSS rarely reports anything when it is wrong, because an invalid or ineffective declaration is simply ignored. The checks therefore target rules that do nothing, rules that behave differently from what their text suggests, and Sass features that compile to surprising output. Areas covered include the cascade, flexbox and grid, positioning, units, media queries, animation, fonts, motion preferences and module imports.

## Conventions
Output is one finding per line, naming the stylesheet, the line, the column and the reason. The process ends with 0 when the sheets pass, 1 when something is reported and 2 when a sheet cannot be parsed. Findings are warnings by default and become errors with a strict flag where a page lists one. Ordering follows position in the source file, not in compiled output, so SCSS findings point at the author's lines. A comment placed above a rule can switch off a named concern for that rule only.

A finding is one line, for example from `cumir`:
```
page.scss:2:14  .toc cannot stick because .wrap creates a scroll container
```

## How to read a check page
Each page states the fault first and then explains its effect in the browser. A short rule description, a tiny failing snippet and the printed message follow. The closing flags and limits tell you how to adapt the check to your codebase.

The example on the `cumir` page starts from this input:
```
.wrap { overflow: hidden; }
.wrap .toc { position: sticky; top: 0; }
```
and every check is specified with the same command form and exit codes:
```sh
cumir page.scss
echo $?   # 0 clean, 1 findings, 2 unreadable input
```

## Selected checks
- [cumir](https://raw.githubusercontent.com/fehoz/kitig/main/docs/cumir.md)
- [dijel](https://raw.githubusercontent.com/fehoz/kitig/main/dijel.md)
- [hajok](https://raw.githubusercontent.com/fehoz/kitig/main/hajok.md)
- [hanit](https://raw.githubusercontent.com/fehoz/kitig/main/hanit.md)
- [kegih](https://raw.githubusercontent.com/fehoz/kitig/main/kegih.md)
- [lukeb](https://raw.githubusercontent.com/fehoz/kitig/main/docs/lukeb.md)
- [mipuz](https://raw.githubusercontent.com/fehoz/kitig/main/mipuz.md)
- [nosil](https://raw.githubusercontent.com/fehoz/kitig/main/docs/nosil.md)
- [sibip](https://raw.githubusercontent.com/fehoz/kitig/main/sibip.md)
- [totam](https://raw.githubusercontent.com/fehoz/kitig/main/docs/totam.md)
- [tubev](https://raw.githubusercontent.com/fehoz/kitig/main/tubev.md)
- [tutiz](https://raw.githubusercontent.com/fehoz/kitig/main/docs/tutiz.md)
- [zucam](https://raw.githubusercontent.com/fehoz/kitig/main/docs/zucam.md)

## Scope
These checks read source text and do not render pages, so they cannot measure layout or see the document structure. Colour choice, visual taste and naming schemes are left to other reviews. Vendor hacks for very old browsers are not treated specially.

## FAQ
**Are compiled CSS files checked too?**
They can be, though findings are more useful on source SCSS. Some Sass specific checks do nothing on plain CSS.

**Which browsers are assumed?**
Current evergreen engines unless a page states a target option. Older engines may make some flagged patterns necessary.

**Why warn about a declaration the browser ignores without harm?**
Ignored declarations mislead the next editor and usually indicate that an intended effect is missing.

## Status
The pages in this repository are specifications. They state what each check reports and why; no packaged release exists.

## License
MIT. See `LICENSE`.
