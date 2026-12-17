# gunan

A tiny TypeScript checker: base fix for HTML pages, readable in one sitting.

Base fix checks for HTML pages (typescript, single file, no dependencies)


## Links

- [Releases](https://github.com/tahuq/gunan/releases) and [wiki](https://github.com/tahuq/gunan/wiki)

## Quick start

```sh
npx gunan sample.html
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--apply", "sample.html"]);
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

What goes wrong in practice: inline event handlers block a strict content security policy; and separately, the lang attribute affects hyphenation and screen reader voice.

## Setup

```sh
npm install github:tahuq/gunan
```

Zero dependencies; requires Node 20 or newer.

## Checks

- Heading levels are often skipped, which hurts navigation for screen readers.
- Relative links resolve against the base element when one is present.
- A canonical link only helps when it points to a reachable page.

## Command-line options

| Option | Effect |
|---|---|
| `--json` | emit a JSON array of findings |
| `--first N` | check only the first N pages |
| `--no-output` | only the exit status matters |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**CI friendly?**
Yes; exit status plus optional JSON.

**Why not a full framework?**
This is meant to be dropped into a script without adding a dependency tree.

**Does it touch the original HTML pages?**
Never. Fixes, if requested, go to a new file.

**Same input, same output?**
Yes, byte for byte.


## Reporting issues

Open an issue with the smallest page that shows the problem.

## Reference

Inline event handlers block a strict content security policy. The lang attribute affects hyphenation and screen reader voice. Heading levels are often skipped, which hurts navigation for screen readers. Relative links resolve against the base element when one is present. A canonical link only helps when it points to a reachable page. Browsers repair broken markup differently than strict parsers.

## Example run

```
[FIXABLE] gunan page=1 inline event handlers block a strict content security policy
[FIXABLE] gunan page=2 the lang attribute affects hyphenation and screen reader voi
[OK] gunan page=3 heading levels are often skipped, which hurts navigation for
[FIXABLE] gunan page=4 relative links resolve against the base element when one is 
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Unclear input is flagged rather than interpreted. Everything is a command-line option. Stable ordering of results.

## Releases

- 0.1.0 published as a GitHub release.

## Scope

gunan only handles base fix for HTML pages. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
