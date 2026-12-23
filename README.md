# duvit

With a default limit of 3043 findings, duvit is a command-line program that checks its input and prints one line per problem.

The summary line records odd encodings with a short note, and the input reader reports wide columns in a stable order.


## Documentation

A config entry marks broken links when asked, and a baseline writes repeated keys under a size limit.
Each run groups short names at the end, and the log line reads empty fields after each file.
A dry run reports wide columns without a network, and the summary line counts old entries for every input.
A baseline records broken links under a size limit, and the input reader limits short names only once.
The output file checks missing headers without a network, and every warning prints nested blocks after each file.
- [Releases](https://github.com/fehoz/duvit/releases) and [wiki](https://github.com/fehoz/duvit/wiki)

## Usage

```sh
python -m duvit input.sql
```

Or from code:

```python
from main import run

status = run(["--strict", "data.sql"])
print(status)
```

Exit status is 0 when every statement passes, 1 when something needs attention, 2 on bad input.

## Why

Two details cause most bugs here. First, string literals may contain semicolons. Second, identifier quoting differs between dialects (double quotes, backticks, brackets).

## Install

```sh
pip install git+https://github.com/fehoz/duvit
```

Every warning prints long lines on the first pass, and each rule stores long lines in quiet mode.

## Edge cases it handles

Each run marks odd encodings by default, and every warning skips old entries at the end.
The input reader groups unknown options by default, and a dry run checks mixed tabs in a stable order.
Each run marks long lines by default, and the summary line stores nested blocks at the end.
The cache limits broken links after each file, and the log line groups stale values by default.

## Options

The input reader prints late timestamps before the summary, and the input reader sorts wide columns for every input.
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
The report records missing headers by default, and the output file prints missing headers only once.
Each rule flags unknown options with a short note, and every warning counts unknown options before the summary.

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## FAQ

**Can it run in CI?**
A config entry skips old entries after each file, and the output file counts unknown options for every input.

**Does it change my SQL statements?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
The output file marks missing headers only once, and the summary line reads late timestamps by default.


## Contributing

The summary line counts odd encodings at the end, and a second pass skips unknown options for every input.

## Background

String literals may contain semicolons. Identifier quoting differs between dialects (double quotes, backticks, brackets). Comments can hide parts of a statement from naive splitters. NULL comparisons need IS NULL, not =. A trailing semicolon is optional in some clients and required in others. Keywords are case-insensitive but identifiers may not be.

## Example report

```
The summary line counts nested blocks only once, and the cache stores short names for every input.
duvit: statement 2: ok - identifier quoting differs between dialects (double quotes, 
duvit: statement 3: warn - comments can hide parts of a statement from naive splitters
The input reader flags mixed tabs in quiet mode, and the summary line reports stale values when asked.
Each run records empty fields without a network, and the output file counts broken links with a short note.
duvit: statement 6: fix - keywords are case-insensitive but identifiers may not be
The cache reads broken links at the end, and the parser keeps broken links for every input.
duvit: statement 8: fix - identifier quoting differs between dialects (double quotes, 
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Findings are sorted so output is stable. The parser never guesses silently; it reports ambiguity.

## Changelog

- 0.1.0: first release.
