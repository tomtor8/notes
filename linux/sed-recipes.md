# Anatomy of a sed command

```
sed [options] '[address] action' file
                └where┘  └what┘
```

sed reads the file line by line. If a line matches the **address**, sed runs the **action** on it. Without an address, the action runs on every line.

## Example file (`layout.toml`)

```toml
[layout]
mode = "stacking"
gap = 6
[input]
repeat = 25
```

## Address: where

| Address               | Selects                                            |
| --------------------- | -------------------------------------------------- |
| `2`                   | line 2                                             |
| `$`                   | last line                                          |
| `2,4`                 | lines 2 to 4                                       |
| `/gap/`               | lines matching a regex                             |
| `/^\[layout\]/,/^\[/` | from `[layout]` to the next line starting with `[` |
| `/gap/!`              | all lines **except** matching ones                 |

## Action: what

| Action        | Effect                                 |
| ------------- | -------------------------------------- |
| `p`           | print (use with `-n`)                  |
| `d`           | delete                                 |
| `s/old/new/`  | substitute the first match on the line |
| `s/old/new/g` | substitute all matches on the line     |

## Together

```sh
sed -n '2p' layout.toml                  # print line 2
sed '/gap/d' layout.toml                 # delete lines containing "gap"
sed '/gap/ s/6/8/' layout.toml           # change 6 to 8 on the gap line
sed -n '/^\[layout\]/,/^\[/p' layout.toml  # print the range
sed '1!s/=/:/' layout.toml               # every line but the first
```

## Useful options

- `-n`: no automatic printing
- `-E`: extended regex
- `-i`: edit the file in place (test without it first)

## Storing the address in a variable (Fish)

```fish
set -l file layout.toml
set -l range '/^\[layout\]/,/^\[/'

sed -n "$range p" $file           # print the range
sed "$range"' s/6/8/' $file       # substitute only inside it
```

With a variable section name:

```fish
set -l section input
set -l range "/^\[$section\]/,/^\[/"

sed -n "$range p" $file
```

- Single quotes keep a fixed address literal.
- Double quotes are needed wherever `$range` or `$section` must expand.
- `"$range"' s/…/…/'` joins both parts into **one** argument, so there is no space between the quotes.

### Single-line range

```fish
set -l file layout.toml
set -l line 3

sed -n "$line p" $file            # gap = 6
sed "$line"' s/6/8/' $file        # change only line 3
```

`3` is enough to select one line; `3,3` does the same. To select by content, so that the line may move:

```fish
set -l line '/^gap[[:space:]]*=/'
sed -n "$line p" $file            # gap = 6
```

A regex address matches **every** line that fits, so it selects one line only if the pattern is unique.

# Extracting a single value with sed

## Example file (`layout.toml`)

```toml
[layout]
mode = "stacking"  # "scrolling", "dwindle", "master", "stacking"
gap = 6
```

## Command

```sh
sed -nE '/^\[layout\]/,/^\[/ s/^\s*mode\s*=\s*"([^"]*)".*/\1/p' layout.toml
# stacking
```

## The idea

**Match the whole line, capture the wanted part, replace the line with the capture, print only on success.**

| Part                  | Meaning                                                          |
| --------------------- | ---------------------------------------------------------------- |
| `-n`                  | do not print lines automatically                                 |
| `-E`                  | extended regex: `( )` without backslashes                        |
| `/^\[layout\]/,/^\[/` | only from `[layout]` to the next section header (or end of file) |
| `^\s*mode\s*=\s*"`    | start of line up to the opening quote                            |
| `([^"]*)`             | group 1: everything up to the closing quote                      |
| `".*`                 | closing quote and the rest of the line, including the comment    |
| `\1`                  | keep only group 1                                                |
| `p`                   | print the line if the substitution succeeded                     |

## General pattern

```sh
sed -nE 's/.*BEFORE(WANTED)AFTER.*/\1/p' file
```

## Watch out

- The trailing `.*` matters: without it, the comment stays in the output.
- `.*` is greedy, so anchor it with something specific right before the group.
- Exit status is 0 even with no match, so check for empty output.
- `\s` is a GNU sed extension; the portable form is `[[:space:]]`.

## Storing the result (Fish)

```fish
set -l mode (sed -nE '/^\[layout\]/,/^\[/ s/^\s*mode\s*=\s*"([^"]*)".*/\1/p' layout.toml)
test -n "$mode"; or echo "mode not found" >&2
```

## Using a comment as a marker

A unique comment at the end of a line can serve as its address, so no section range is needed.

```toml
[layout]
mode = "stacking"  # @layout-mode
gap = 6
```

```sh
# read
sed -nE 's/^[^"]*"([^"]*)".*# @layout-mode$/\1/p' layout.toml
# stacking

# write
sed -i -E '/# @layout-mode$/ s/"[^"]*"/"scrolling"/' layout.toml
```

- TOML has only single-line comments, starting with `#`.
- The marker must be unique and stay at the end of its line.
- `$` prevents partial matches (`@layout-mode` vs. `@layout-mode-2`).
- Programs that rewrite the file may drop comments.
- Check that the marker exists, because sed fails silently:

```sh
grep -q '# @layout-mode$' layout.toml || echo "marker missing" >&2
```

## Marker in a variable (Bash)

```bash
file=layout.toml
marker='# @layout-mode'
mode=dwindle

# check
grep -q "$marker\$" "$file" || echo "marker missing" >&2

# read
sed -nE "s/^[^\"]*\"([^\"]*)\".*$marker\$/\1/p" "$file"

# write
sed -i -E "/$marker\$/ s/\"[^\"]*\"/\"$mode\"/" "$file"
```

- Use **double quotes** so that the shell expands `$marker`; single quotes keep it literal.
- Inner `"` must then be escaped as `\"`, and the end anchor is safest as `\$`.
- The marker is used as a regex, so avoid `/`, `.`, `*` or `[` in its name.
