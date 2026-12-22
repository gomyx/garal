# garal: redaction tool for checksums and digests

garal is a small TypeScript redaction tool for checksums and digests: it reads each digest, reports what it finds, and exits with a clear status code.

## Install

```sh
npm install github:gomyx/garal
```

No runtime dependencies. Needs Node 20 or newer.

## Usage

```sh
npx garal sample.txt
npx garal --json sample.txt > report.jsonl
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--include", "sample.txt"]);
```

## Options

| Option | Effect |
|---|---|
| `--include GLOB` | only check paths matching GLOB |
| `--summary` | print only the totals line |
| `--max N` | stop after N findings |
| `--baseline FILE` | ignore findings already listed in FILE |
| `--quiet` | print nothing and only set the exit code |
| `--json` | print findings as one JSON object per line |

## Exit codes

- 0: every digest passed
- 1: at least one finding was reported
- 4: the input could not be read

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: SRI strings prefix the algorithm name, which plain digests lack, and the same file hashed in text mode on Windows can differ.

## Edge cases it handles

- Base64 and base64url encodings differ in two characters and padding.
- Truncated digests are common in UIs but weaker.
- Hex digests may be upper or lower case for the same value.

## Example report

```
garal: sample.txt:321: error - SRI strings prefix the algorithm name, which plain digests l
garal: sample.txt:291: ok - the same file hashed in text mode on Windows can differ
garal: sample.txt:316: ok - base64 and base64url encodings differ in two characters and padd
garal: sample.txt:218: warn - truncated digests are common in UIs but weaker
garal: sample.txt:23: error - hex digests may be upper or lower case for th
garal: sample.txt:4: warn - line-ending conversion changes the hash of a text file
garal: 6 digests checked, 4 need attention
```

## FAQ

**Why not use a bigger library?**
If you already depend on one, use it. garal is for scripts and CI jobs where one small file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input print the same report.

**Which versions are supported?**
Node 20 or newer; nothing else is required.


## Limitations

Locale-specific formats are detected but not converted.

## Design choices

The parser never guesses silently; it reports ambiguity. Paths in the report are relative to the working directory. Defaults are strict; flags relax them.

## Changelog

- 0.1.0: added a baseline file.
- 0.1.0: initial version.

## Notes

Line-ending conversion changes the hash of a text file, so garal treats that case explicitly. Hex digests may be upper or lower case for the same value; the report says which rule fired.

## Testing

The tests run every fixture through the same entry point the command line uses, so a passing suite means the CLI behaves the same way. Add a fixture for every bug you fix.

## Output format

Each finding is one line: the tool name, `path:line`, a status (ok, warn, error, fix) and a short reason. With `--json` the same fields come out as `{"path", "line", "status", "reason"}`, one object per line, which is easy to filter with jq.

## Common mistakes

- Line-ending conversion changes the hash of a text file; garal flags it as `warn`.

## When not to use it

For one-off checks an editor plugin may be faster; garal is built for scripts and CI.
