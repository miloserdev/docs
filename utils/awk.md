---
aliases:
- awk cheatsheet
- awk command
- gawk
tags:
  - linux
  - cli
  - awk
  - text
  - fields
  - cheatsheet
---

# awk: records, fields and small reports

> `awk` runs a program over records: split each record into fields, test patterns, run actions, and keep state between records

## 1. Program structure

```text
awk [OPTIONS] 'PROGRAM' [FILE...]
awk [OPTIONS] -f program.awk [FILE...]
```

An awk program is a sequence of `pattern { action }` rules. `BEGIN` runs before input, `END` after the last record; a rule with no pattern applies to every record, and a rule with no action prints the record. Input is split into **records** (lines by default) and each record into **fields**.

```mermaid
flowchart TD
  start["BEGIN { ... }"] --> read["read next record into $0"]
  read --> split["split into $1 ... $NF<br/>using FS"]
  split --> rules["evaluate rules in order"]
  rules -->|"pattern true"| action["run action"]
  rules -->|"pattern false"| next{"more records?"}
  action --> next
  next -->|yes| read
  next -->|no| finish["END { ... }"]
```

| Invocation option | Meaning |
|---|---|
| `-F SEP` | Set the input field separator `FS` |
| `-v NAME=VALUE` | Assign a variable before `BEGIN` |
| `-f FILE` | Read the program from a file; repeatable |
| `--` | End options; useful when a program starts with `-` |

Common special variables:

| Variable | Meaning |
|---|---|
| `$0` | The whole current record |
| `$1`..`$NF` | Fields; `$NF` is the last field |
| `NF` | Number of fields in the current record |
| `NR` | Record number across all files |
| `FNR` | Record number within the current file |
| `FS`, `OFS` | Input and output field separators (default: whitespace, space on output) |
| `RS`, `ORS` | Input and output record separators (default newline) |
| `FILENAME` | Current file name (empty in `BEGIN`) |
| `ARGIND` | Index of the current file in `ARGV` (gawk) |
| `NR`, `FNR`, `NF` | Assigning to `$0` or a field rebuilds `$0` and `NF` |

## 2. Patterns and actions

```awk
NR == 1 { print "header:", $0 }              # first record only
/error/ { print NR, $0 }                     # regex match on $0
$3 > 100 { sum += $3 }                       # numeric condition
/start/, /end/ { print }                     # range: start line through end line
NF == 0 { next }                             # skip blank lines; `next` jumps to next record
{ print $1, $NF }                            # every record
END { printf "total=%d\n", sum }             # after the last record
```

Patterns can be regular expressions `/regex/`, boolean expressions, or `pattern1, pattern2` ranges. Actions are enclosed in braces and can contain any awk statements. `next` skips remaining rules for the current record; `exit` jumps to `END` and stops reading.

## 3. Fields, separators and rebuilding

By default, runs of spaces and tabs separate fields. For CSV-like data set `FS` explicitly; awk does not parse quoted CSV commas correctly:

```bash
awk -F, '{ print $1, $3 }' data.csv
awk -F '\t' '{ print $2 }' data.tsv
awk -v OFS=',' '{ print $1, $3 }' file
```

Changing a field or `$0` triggers recalculation of `$0` using `OFS`. To change only the output separator, assign `OFS` before printing. A single-character separator is common; a multi-character or regex `FS` is supported by gawk and modern POSIX-mode awks, with subtle differences.

```awk
BEGIN { FS = ":"; OFS = "\t" }
{ $1 = toupper($1); print $1, $2 }
```

## 4. Variables, arrays and operators

- Variables are uninitialized (empty string / zero) until assigned.
- Arrays are associative: `count[$1]++` or `seen[key] = 1`.
- Membership: `key in array`; delete: `delete array[key]` or `delete array`.
- Arithmetic: `+ - * / % ^`; string concatenation is adjacency (`$1 $2`).
- Comparisons and logical operators: `== != < <= > >= && || !`; regex match `~` and `!~`.
- `length(s)` (or `length` for `$0`), `substr(s, start, len)`, `index(s, t)`, `split(s, a, fs)`, `sub(re, repl)`, `gsub(re, repl)`, `match(s, re)`, `tolower`, `toupper`, `sprintf`, `printf`.

```awk
{ count[$1]++ }
END { for (key in count) printf "%s\t%d\n", key, count[key] }
```

`for (key in count)` iterates in unspecified order; pipe through `sort` when order matters. `sub` and `gsub` modify the target string; with no third argument they modify `$0`. `match()` sets `RSTART` and `RLENGTH`.

## 5. Output

`print` writes with `OFS` and `ORS`; `printf` uses C-style formats and does not append a newline by itself.

```awk
{ printf "%-15s %8.2f\n", $1, $2 }
```

For numeric data, `printf` gives predictable column widths. `print` converts numbers with `CONVFMT`/`OFMT`; if precision matters, format explicitly.

## 6. Common programs

```bash
# sum a numeric column (skip a header)
awk 'NR > 1 { sum += $3 } END { printf "%.2f\n", sum }' data.txt

# count records and unique values in field 1
awk '{ seen[$1]++; n++ } END { print "rows:", n; for (k in seen) print k, seen[k] }' file

# print lines where field 2 is at least 100 and field 1 is not a comment
awk '$1 !~ /^#/ && $2 >= 100' file

# average per key, sorted by key
awk '{ sum[$1] += $2; n[$1]++ }
     END { for (k in sum) printf "%s %.3f\n", k, sum[k]/n[k] }' data.txt | sort

# join two files by key: first file loads a map, second looks it up
awk 'NR == FNR { map[$1] = $2; next }
     { print $1, map[$1] }' map.txt data.txt

# print the last field of every line
awk '{ print $NF }' file

# split a line on commas and print a numbered field report
awk -F, '{ for (i = 1; i <= NF; i++) printf "field %d: %s\n", i, $i }' file

# accumulate a paragraph until a blank line, then print its word count
awk 'NF { words += NF; next }
     { print words; words = 0 }
     END { if (words) print words }' file
```

`NR == FNR` is the classic two-file idiom: while reading the first file, `NR` and `FNR` are equal; in the second file, `NR` continues while `FNR` restarts. It assumes the first file is non-empty and that you want one pass over each file.

## 7. Control flow and functions

```awk
{
  if ($2 > 100) {
    high++
  } else if ($2 > 50) {
    medium++
  } else {
    low++
  }

  for (i = 1; i <= NF; i++) {
    if ($i ~ /^#/) next
    total += $i
  }
}
```

User functions are defined at top level:

```awk
function clamp(x, lo, hi) {
  return x < lo ? lo : (x > hi ? hi : x)
}

{ print clamp($1, 0, 100) }
```

Use `getline` carefully; it has its own return codes and can make input handling hard to reason about. Most report tasks are clearer with the record loop alone.

## 8. Pitfalls

- **CSV quoting:** `FS=','` splits commas inside quotes. Use a real CSV parser when quoted fields or embedded newlines exist.
- **`$1 $2` concatenates:** no separator is inserted; use `print $1, $2` or an explicit string.
- **`print` vs `printf`:** `printf` does not add a newline; include `\n`.
- **String vs number comparison:** a field may look numeric; awk compares numerically when both sides look numeric, but leading spaces or empty fields can change the result. Use `+ 0` to force numeric conversion.
- **Uninitialized values:** they behave as zero or empty string depending on context; check `NF` or initialize in `BEGIN`.
- **Field rebuild changes spacing:** assigning to `$1` rebuilds `$0` with `OFS`, collapsing original whitespace.
- **Array order:** `for (k in a)` is unordered; sort output if the result is user-visible.
- **Regex vs string functions:** `/re/` is a pattern; `index()` and `substr()` are literal; quoting a pattern in a variable with `~` works, but escaping differs in older awks.
- **`NR == FNR` with empty first file:** the second file is mistaken for the first; check `ARGIND` or test file sizes when this edge case matters.
- **Portability:** gawk extensions (`gensub`, `asort`, `ARGIND`, `--csv`) are not available in every awk. Use POSIX constructs unless you check the target.

## Sources

- `man 1p awk` — POSIX awk specification: records, fields, patterns, actions and variables.
- `man 1 awk` — gawk 5.4.1 on this system; extension differences noted in the pitfalls.
- `awk --version` — `GNU Awk 5.4.1`.
- `man 1 sed` — comparison of line-oriented editing with record-oriented processing.

## Related

- [[grep]] — line selection before field processing
- [[sed]] — line-oriented substitution and stream editing
- [[xargs]] — run per-file commands over awk input
- [[find]] — select input files for awk pipelines
- [[types_and_operators]] — numeric and string types behind awk's coercion rules
- [[stdio_and_files]] — how awk reads records and writes formatted output
