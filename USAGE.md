# decat Usage Reference

`decat` unpacks code embedded in a Markdown file into real files on disk. It looks for headings whose text is a file path, and writes the code that follows each heading to that path. The Python package is named `decatenator` and installs a console command called `decat`.

## Quick Start

Create `article.md`:

````markdown
# Notes

## src/hello.py
```python
print("Hello, world!")
```
````

Run:

```bash
decat article.md -o ./extracted
```

`./extracted/src/hello.py` is created and contains `print("Hello, world!")`. For each file written, `decat` prints `Wrote <absolute path>` to stderr.

## Installation

Requires Python 3.9 or newer. There are no third-party runtime dependencies (only the standard library is imported).

From a checkout of the repository:

```bash
pip install .
# or, for development
pip install -e .
```

This installs the `decat` command (entry point `decatenator.cli:main`) and the `decatenator` package. The tests in `tests/` use `pytest`, which is not declared in the package metadata and must be installed separately.

## Command Reference

```
decat [-o OUTPUT_DIR] [--version] markdown
```

| Argument | Description |
|---|---|
| `markdown` (positional, required) | Path of the Markdown file to unpack. Use `-` to read from stdin. |
| `-o DIR`, `--output-dir DIR` | Directory under which files are written. Default: the current directory. The path is resolved to an absolute path. |
| `--version` | Print `decat <version>` and exit. The version comes from the installed package metadata, or `0.0.0` if that cannot be read. |

The input file is read as UTF-8; output files are written as UTF-8.

### Examples

```bash
# write into the current directory
decat article.md

# write into a different root
decat article.md -o ./extracted

# read from stdin
cat article.md | decat - -o ./out

# print the version
decat --version
```

## Input Format

### Which headings count

A heading is recognised when its whole line matches `^#{2,3}\s+([^\s]+)\s*$`:

- it starts with `##` or `###` (level 2 or 3),
- it is followed by whitespace and then exactly one whitespace-free token, which is taken as the relative file path,
- nothing else is on the line except trailing whitespace.

So `## main.py` and `### src/utils/helpers.js` are file headings. `## My Heading` (contains a space), `# Title` (level 1) and `#### deep.py` (level 4) are ignored. The path is joined onto the output directory, and parent directories are created as needed. Existing files are overwritten.

### Where the content comes from

After a file heading, blank lines are skipped. Then:

1. **Fenced block.** If the next line starts with three backticks (any language tag is allowed on the opening fence), everything up to the closing fence becomes the file content. The closing fence must be a line that is exactly three backticks (trailing whitespace is allowed; a language tag or indentation is not). Fence lines are not included in the output.
2. **Unfenced content.** Otherwise, every line from the first non-blank line after the heading (the leading blank lines are dropped) up to the next valid file heading, or end of file, becomes the file content.

Lines are kept exactly as they are, including their line endings.

### Fenced example

````markdown
### src/hello.py
```python
print("Hello, world!")
```
````

Result: `src/hello.py` contains the single line `print("Hello, world!")`.

### Unfenced example

````markdown
## scripts/build.sh
#!/usr/bin/env bash
echo "building"
````

Result: `scripts/build.sh` contains the two lines shown. Because unfenced content runs until the next valid file heading, a line like `## notes` (a valid single-token heading) inside it would start a new file, while `## My notes` would be kept as content.

### Mixed files

Fenced and unfenced sections can be mixed in one Markdown file. Duplicate paths are written in order, so a later section overwrites an earlier one.

## Python API

```python
from pathlib import Path
from decatenator import extract_files, write_files

with open("notes.md", "r", encoding="utf-8") as f:
    lines = f.readlines()

pairs = extract_files(lines)          # iterator of (relative_path, code)
write_files(pairs, Path("out"))       # writes out/<relative_path>
```

### `extract_files(lines: Iterable[str]) -> Iterator[Tuple[str, str]]`

Parses the lines and yields `(relative_path, code)` tuples, where `code` is the joined content as a single string. The input is consumed into a list first, and the lines should keep their trailing newlines (as produced by `readlines()` or `splitlines(keepends=True)`). Raises `SyntaxError` if a fenced block is never closed, with a message of the form `Unterminated code block for <path> (began line <n>)`. Because it is a generator, the error is raised when the iterator reaches that block, not when the function is called.

### `write_files(file_iter: Iterable[Tuple[str, str]], base_dir: Path) -> None`

Writes each `(relative_path, code)` pair to `base_dir / relative_path`, creating parent directories and overwriting existing files. Prints `Wrote <destination>` to stderr per file.

The package also exposes `__version__` (a string).

## Behaviour Notes

- Files are written as they are extracted. If a later fenced block is unterminated, earlier files have already been written before the error is reported.
- Paths are not sanitised: a heading such as `## ../outside.txt` or an absolute path will be joined onto the output directory as written and can point outside it. Only unpack Markdown you trust.
- Content is not stripped: leading and trailing blank lines inside a fence are preserved.

## Troubleshooting

- **`decat: error: Unterminated code block for <path> (began line <n>)`** - a file heading was followed by an opening fence but no closing line consisting of exactly three backticks was found. Check that the closing fence has no language tag and no leading indentation. The exit status is non-zero (argparse error).
- **A section produced no file** - the heading did not match the rule: it must be level 2 or 3 and contain a single path token with no spaces.
- **A fenced file contains more than expected, or is cut short** - a nested fence line that is exactly three backticks ends the block early; opening fences with a language tag do not.

## Known issues

- `README.md` refers to the package as `decat` (`from decat import ...`, `src/decat/`), but the code is in `src/decatenator/`; import from `decatenator`.
