# mend

A single-file command-line tool that applies AI-written edits to a tree of files. It runs on Node 22 and uses only the standard library.

## Usage

```bash
node main.ts [options] [PATCH]
```

- `PATCH` is a path to a patch file. Use `-` or omit it to read the patch from standard input.
- `--format=auto|json|unified|search-replace|v4a` — override format detection (default `auto`).
- `--check` — show the files that would change, but write nothing.
- `--strict` — strict mode, reserved by the specification.
- `--` — treat the remaining arguments as paths.

## Formats

| Format | Status |
| --- | --- |
| JSON edit objects | Supported |
| Unified diff | Detected, not applied yet |
| SEARCH/REPLACE blocks | Detected, not applied yet |
| V4A patches | Detected, not applied yet |

Today `main.ts` executes JSON edit commands. A patch in one of the other three formats is detected and then rejected with `error: parse 1`.

### JSON edit format

A patch is either a JSON array of edit objects or a stream with one JSON edit object per line.

```json
[
  {"command": "create", "path": "hello.txt", "file_text": "Hello\n"},
  {"command": "str_replace", "path": "hello.txt", "old_str": "Hello", "new_str": "Hi"},
  {"command": "insert", "path": "hello.txt", "insert_line": 1, "new_str": "World\n"}
]
```

| Command | Fields | Effect |
| --- | --- | --- |
| `create` | `path`, `file_text` | Create a new file; an existing file is an error |
| `str_replace` | `path`, `old_str`, optional `new_str` | Replace exactly one match of `old_str` |
| `insert` | `path`, `insert_line`, `new_str` | Insert lines before the given zero-based line |

### Safety

- Paths must be relative, use `/` as a separator, and must not contain empty segments, `.`, or `..`.
- Writes are all-or-nothing: if any edit fails, the tool reports the failures and changes no files.
- Line endings (LF or CRLF) of the original file are preserved.

## Output and exit codes

On success the tool prints one status line per changed file, sorted by path, and a summary:

```
M src/app.py
A README.md
ok: 2 files
```

Status letters are `A` (added), `M` (modified) and `D` (deleted).

If edits fail, the tool prints each error and a summary, and exits with code 1:

```
error: no-match src/app.py
failed: 1 of 3 edits
```

| Exit code | Meaning |
| --- | --- |
| 0 | Success |
| 1 | One or more edits failed; no files were changed |
| 2 | Usage error, missing or unreadable patch, unknown format, or parse error |

## Files

- `main.ts` — the CLI (`node main.ts [options] [PATCH]`);
- `SPEC.md` — the full specification;
- `check.ts` — practice checks for local development;
- `runner.ts` — trial runner, kept unchanged from the starter kit;
- `LICENSE` — MIT.

When `MAKEFUN_ENV_URL` is set, `main.ts` hands over to `runner.ts`, as the trial kit expects.
