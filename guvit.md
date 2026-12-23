# guvit

guvit detects animations and transitions of layout properties like `top`, `left` or `width` that force reflow on every frame.

It is one of the checks for CSS and SCSS stylesheets specified in the kitig collection.

## Why
Animating geometry makes the browser recalculate layout and repaint continuously, which stutters on modest phones. Motion feels smooth on a developer machine. The properties are the obvious ones to move or grow something, and complaints come from users whose devices are slower.

## How it decides
It reports keyframes and transitions that change box geometry or offsets and suggests transform equivalents; the finding names the property and suggests the closest transform function.

## Example
Input with the mistake:
```
@keyframes slide {
  from { left: -100px; }
  to { left: 0; }
}
```
The finding that `guvit motion.css` prints:
```
motion.css:2:10  animating left triggers layout each frame
```

## Fix
Animate transform: translate or scale instead of offsets and dimensions. Record a performance trace to confirm the improvement.

## Usage
```sh
guvit motion.css
guvit --strict animations/
```
It prints nothing and exits 0 when the input is clean; findings exit with 1 and read errors with 2.

## Options
| Flag | What it does |
|---|---|
| `--strict` | include margin and padding |
| `--ignore SELECTOR` | skip rarely played animations |
| `--format json` | emit findings as JSON lines |

## In CI
It needs no network access and no running services, so it fits a locked-down build agent.
```yaml
- name: guvit
  run: guvit motion.css
```

## Limits
It does not measure frame rate. Some size changes cannot be expressed with transform without distortion.

## Status
Specification only. The page defines the check's input, rule and output so that it can be implemented or reviewed; there is no published package to install.
