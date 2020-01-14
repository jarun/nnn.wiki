![](https://i.imgur.com/4XqgxxW.png)
---

<p align="center"><i>contexts, file type indicators, multi-selection, numeric sort in dual-pane (using dvtm)</i></p>

**Welcome to the `nnn` wiki!**

The intention of this wiki is to make the transition to a new utility simpler and keep the learning curve low. It's editable. Feel free to add to the knowledge base.

Visit the [project home](https://github.com/jarun/nnn) for the list of features, installation instructions and general usage.

The name `nnn` is a recursive acronym from _Nnn's Not Noice!_.

## Contexts

Contexts serve the purpose of exploring multiple directories simultaneously. 4 contexts are available. The status of the contexts are shown in the top left corner:

- the current context is in reverse video
- other active contexts are underlined
- rest are inactive

On context creation, the state of the previous context is copied. Each context remembers its last visited directory.

### Context-specific color

Each context can have its own directory color specified in `NNN_CONTEXT_COLORS`.

| Code | Color |
|:---:| --- |
| `0` | Black |
| `1` | Red |
| `2` | Green |
| `3` | Yellow |
| `4` | Blue (default) |
| `5` | Magenta |
| `6` | Cyan |
| `7` | White |

### Dual pane

The `nnn` way is to work with multiple contexts for repetitive workflows. E.g.,
- select files in context 1
- <kbd>Tab</kbd> to context 2 (which also creates a new context if necessary)
- navigate to destination directory in context 2
- move the selection
- continue with other workflows with these 2 contexts.

**Tip:** Set different directory colors to easily distinguish between contexts.

It's possible to simulate dual pane too! Any number of `nnn` instances can be opened simultaneously using a terminal multiplexer. For example, to open 2 instances or a dual pane mode in [`dvtm`](https://github.com/martanne/dvtm), run:

    dvtm -m '\\' n n

You can also have an alias:

    alias n2="dvtm -m '\\\' n n"

or a Bash function to handle arguments:

    n2()
    {
        dvtm -m '\\' "nnn -firs $@" "nnn -firs $@"
    }

**Note:** The `dvtm` MOD key is redefined to <kbd>\\</kbd> as the default one (<kbd>^G</kbd>) is also an `nnn` shortcut.

## Sessions

Sessions are a way to save and restore states of work. A session stores the settings and contexts. All the session files are located in the `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/sessions` directory by the session name.

Sessions can be loaded dynamically from within a running `nnn` instance, or with a [program option](https://github.com/jarun/nnn/wiki/Usage#command-line-options).

**Note:** When a session is loaded dynamically, the last working session is saved automatically to a dedicated -- "last session" -- session file with the name "@".

## Filters

Filters are strings to find matching entries in the current directory instantly (_search-as-you-type_). There is a [program option](https://github.com/jarun/nnn/wiki/Usage#command-line-options) to switch to regex filters. Matches are case-insensitive by default.

To modify match criteria at runtime:
- string to regex: press <kbd>\\</kbd> at empty filter prompt
- regex to string: press <kbd>/</kbd> at empty filter prompt
- toggle case sensitivity: press <kbd>:</kbd> at empty filter prompt

In each context the last filter is persisted at runtime or in saved sessions, and can be accessed with <kbd>^L</kbd> at the empty filter prompt. It's possible to change the match criteria and re-apply the last filter.

Common regex use cases:
- to list all matches starting with the filter expression, start with a `^` (caret)
- type `\.mkv` to list all MKV files
- use `.*` to match any character (_sort of_ fuzzy search)

## Navigate-as-you-type

In this mode directories are opened in filter mode, allowing continuous navigation. Works best with the **arrow keys**.

When there's a unique match and it's a directory, `nnn` auto selects the directory and enters it in this mode. Use the relevant [program option](https://github.com/jarun/nnn/wiki/Usage#command-line-options) to disable this behaviour.

This mode takes navigation to the next level when short, unique keypress sequences are possible. For example, to reach `nnn` development directory (located at `~/GitHub/nnn`) from my `$HOME` (which is the default directory the terminal starts in), I use the sequence <kbd>g</kbd><kbd>n</kbd>.

To start in _nav-as-you-type_ mode, use the relevant [program option](https://github.com/jarun/nnn/wiki/Usage#command-line-options) or press the _nav-as-you-type_ toggle key.

## Selection

There are 3 groups of [keybinds](https://github.com/jarun/nnn/wiki/Usage#keyboard-and-mouse) to add files to selection:

- hovered file selection toggle (deselects if `+` is visible before the entry, else adds to selection)
- add a range of files to selection (repeat the range key on the same entry twice to clear selection completely) 
- add all files in the current directory to selection

A selection can be edited, copied, moved, removed, archived or linked. Example workflow to copy or move some files:

- add files from source dirs (you can select files from multiple dirs in `nnn`) to selection
- navigate to a target directory
- use <kbd>P</kbd> (cp) or <kbd>V</kbd> (mv) to copy or move the selected files

Absolute paths of the selected files are copied to `.selection` file in the config directory.

To edit the selection use the _edit selection_ key. Use this key to remove a file from selection after you navigate away from its directory or remove duplicates. Editing doesn't end the selection mode. You can add more files to the selection and edit the list again. If no file is selected in the current session, this option attempts to list the selection file.

**Notes:**

1. The selection file can be directly edited to remove any entries but it's not recommended.
2. The selection file is shared between multiple instances of `nnn`. The most recent instance writing to the file overwrites the entries from earlier writes.
3. If an already selected file doesn't have the `+` symbol before it (say, on a directory refresh or after navigating away and back to the dir), the selection toggle key will add it again.

### Work with selection

#### File paths to system clipboard

Use the [program option](https://github.com/jarun/nnn/wiki/Usage#command-line-options) `-x` to copy selection to the system clipboard. You must have plugins installed.

#### Grab file paths manually

Many plugins use this method. The file paths are `NUL`-terminated, so additional processing is required to make them usable.

To get a space-separated list of the file paths in selection:

    xargs -0 echo < "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection"

To get a newline-separated list of the file paths in selection:

    # bash/zsh
    ls -ltr "$(tr '\0' '\n' < "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection")"

    # fish
    ls -ltr (tr '\0' '\n' < "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection")

An alias may be handy, e.g. when you want to copy selection at the _run a command_ prompt:

    alias nsel="tr '\0' '\n' < "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection""

so you can easily handle files together (**even at the `nnn` command prompt!**):

    # bash/zsh
    ls -ltr $(nsel)
    vimdiff $(nsel) // compare 2 selected files

    # fish
    ls -ltr (nsel)
    vimdiff (nsel) // compare 2 selected files

To get the list in a file:

    nsel > out.txt

## Prompts

The prompts (except the filter prompt) support some bash-like command-line shortcuts - <kbd>^A</kbd> (or <kbd>Home</kbd>), <kbd>^E</kbd> (or <kbd>End</kbd>), <kbd>^U</kbd>.

Key <kbd>^L</kbd> clears and <kbd>Esc</kbd> exits all prompts (except the command prompt).

To exit the command prompt, clear the input and press <kbd>Enter</kbd>. When compiled with libreadline, <kbd>^D</kbd> works too.

The command prompt understands environment variables (like `$PWD`) and aliases (if your shell supports) (how to set one for the [selection list](https://github.com/jarun/nnn/wiki/Basic-use-cases#grab-selection-manually)). To fuzzy-select commands from your shell history at the command prompt and issue them after editing (like [fc](http://manpages.ubuntu.com/manpages/bionic/man1/fc.1posix.html)), copy the plugin `fzhist` (as `h` maybe?) in your `$PATH`.

The special variable `$nnn` denotes the hovered file name. It is accessible from the command prompt or a spawned shell.

All binary questions are confirmed by <kbd>y</kbd> or <kbd>Y</kbd>.

The filter prompt interprets the following keys specially:

| Key | Function |
|:---:| --- |
| <kbd>^char</kbd> | Usual keybind functionality |
| <kbd>Esc</kbd> | Exit filter prompt, but don't redraw |
| <kbd>^L</kbd> | Clear filter OR apply last filter _(at empty prompt)_ |
| <kbd>\\</kbd> | String to regex filter switch _(at empty prompt)_ |
| <kbd>/</kbd> | Regex to string filter switch _(at empty prompt)_ |
| <kbd>:</kbd> | Toggle filter case-sensitivity _(at empty prompt)_ |
| <kbd>?</kbd> | Show help and config screen _(at empty prompt)_ |
| <kbd>]</kbd> | Show command prompt _(at empty prompt)_ |
| <kbd>=</kbd> | Launch an application _(at empty prompt)_ |
| <kbd>;</kbd> | Run a plugin by its key _(at empty prompt)_ |
| <kbd>,</kbd> | Pin current directory _(at empty prompt)_ |

## File size

The minimum file size unit is byte (B). The rest are K, M, G, T, P, E, Z, Y (powers of 1024), same as the default units in `ls`.

## File indicators

| Indicator | File type |
|:---:| --- |
| `/` | Directory |
| `*` | Executable |
| `\|` | Fifo |
| `=` | Socket |
| `@` | Symbolic link |
| `b` | Block device |
| `c` | Character device |
| `?` | Unknown |

## Status bar symbols

| Symbol | Meaning |
|:---:| --- |
| `x/y` | current file num / total |
| `[0/1:n/*]` | selection mode off/on:selected file count/range selection on |
| `Y` | selection mode |
| `T` | modification time sorted |
| `A` | access time sorted |
| `S` | size sorted |
| `E` | file extension sorted |
| `V` | version sorted |
| `R` | reverse sorted |
| `du` | disk usage |
| `au` | apparent disk usage |