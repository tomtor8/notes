# Fish completions

Fish completions are just a file of `complete` commands, autoloaded the first time you press Tab after the command name.

## Where to put the file

```fish
~/.config/fish/completions/mytool.fish
```

The filename must match the command name. If your script is a function, it lives separately in `~/.config/fish/functions/mytool.fish`. If it’s an executable script, put it somewhere in `$PATH`.

## The basics of `complete`

| Flag               | Meaning                                                 |
| ------------------ | ------------------------------------------------------- |
| `-c cmd`           | command the completion belongs to                       |
| `-s x` / `-l name` | short option `-x` / long option `--name`                |
| `-o name`          | old-style single-dash long option (`-name`)             |
| `-a 'a b c'`       | candidate arguments (can be a `(command substitution)`) |
| `-d 'text'`        | description shown next to the candidate                 |
| `-f`               | don’t complete file names                               |
| `-r`               | option requires an argument                             |
| `-x`               | shorthand for `-r -f` (exclusive)                       |
| `-n 'cond'`        | only offer this completion when the condition is true   |

## A starter example with subcommands

```fish
# ~/.config/fish/completions/mytool.fish

# Disable file completion by default
complete -c mytool -f

# Global options
complete -c mytool -s h -l help    -d 'Show help'
complete -c mytool -s v -l verbose -d 'Verbose output'
complete -c mytool -l config -r -F -d 'Config file'

# Subcommands, only offered before one has been typed
complete -c mytool -n __fish_use_subcommand -a start  -d 'Start the service'
complete -c mytool -n __fish_use_subcommand -a stop   -d 'Stop the service'
complete -c mytool -n __fish_use_subcommand -a status -d 'Show status'

# Options specific to one subcommand
complete -c mytool -n '__fish_seen_subcommand_from start' -l port -x -d 'Port number'

# Dynamic arguments from a command
complete -c mytool -n '__fish_seen_subcommand_from stop' \
    -a '(mytool status --names)' -d 'Running instance'
```

`-F` forces file completion for that option even though `-f` was set globally.

## Useful helpers

- `__fish_use_subcommand`: true if no subcommand has been given yet
- `__fish_seen_subcommand_from a b`: true if one of those words is already on the line
- `__fish_complete_directories`, `__fish_print_hostnames`, `__fish_complete_users`: ready-made sources
- `commandline -opc`: tokens before the cursor, handy for custom conditions
- `commandline -ct`: the token currently being typed

A custom condition function:

```fish
function __mytool_needs_name
    set -l tokens (commandline -opc)
    test (count $tokens) -eq 2; and test $tokens[2] = stop
end
complete -c mytool -n __mytool_needs_name -a '(mytool status --names)'
```

## Descriptions for dynamic candidates

Output `candidate<TAB>description` per line:

```fish
complete -c mytool -n '__fish_seen_subcommand_from stop' -a '(printf "%s\t%s\n" web "Web server" db "Database")'
```

## Testing and reloading

```fish
complete -C 'mytool '          # print what would be completed
complete -C 'mytool start --'
source ~/.config/fish/completions/mytool.fish   # reload after editing
complete -c mytool -e          # erase all completions for mytool
complete -c mytool             # list the current ones
```

## Tips

- Have the script itself provide the dynamic lists (like a `--names` flag) so completion logic stays in one place.
- If the script uses `argparse`, keep the option definitions in sync with the `complete` lines. It helps to write them side by side.
- Look at Fish’s own completions for patterns, e.g. `/usr/share/fish/completions/git.fish` or the smaller `systemctl.fish`.
- `man fish-completions` and `complete --help` cover everything else.
