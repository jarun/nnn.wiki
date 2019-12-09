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

#### Context-specific color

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

#### Dual pane

Any number of `nnn` instances can be opened simultaneously using a terminal multiplexer. For example, to open 2 instances or a dual pane mode in [`dvtm`](https://github.com/martanne/dvtm), run:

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

Sessions are a way to save and restore states of work. A session stores the settings and contexts.

Sessions can be loaded dynamically from within a running `nnn` instance, or with a program option.

When a session is loaded dynamically, the last working session is saved automatically to a dedicated -- "last session" -- session file.

All the session files are located in the `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/sessions` directory by the session name.  "@" is the "last session" file.

## Filters

Filters support regexes (default) to instantly (search-as-you-type) list the matching entries in the current directory.

Common use cases:
- to list all matches starting with the filter expression, start with a `^` (caret)
- type `^.*\.mkv` to list all MKV files
- use `.*` to match any character (_sort of_ fuzzy search)

There is a program option to filter entries by substring match instead of regex.

There is a program option to execute the current filter as a command when <kbd>^P</kbd> is pressed.

## Navigate-as-you-type

In this mode directories are opened in filter mode, allowing continuous navigation. Works best with the **arrow keys**.

When there's a unique match and it's a directory, `nnn` auto selects the directory and enters it in this mode. Use the relevant program option to disable this behaviour.

This mode takes navigation to the next level when short, unique keypress sequences are possible. For example, to reach `nnn` development directory (located at `~/GitHub/nnn`) from my `$HOME` (which is the default directory the terminal starts in), I use the sequence <kbd>g</kbd><kbd>n</kbd>.

To start in _nav-as-you-type_ mode, run `nnn -i` or start `nnn` and press any of the _nav-as-you-type_ toggle keys. Use one of the same keys once again to disable this mode.

**Note:** <kbd>/</kbd> acts as an additional Lead key when filter is on.

## Selection

There are 3 groups of shortcuts to add files to selection:

- hovered file selection toggle (deselects if `+` is visible before the entry, else adds to selection)
- add a range of files to selection
- add all files in the current directory to selection

The selection can now be listed, edited, copied, moved, removed, archived or linked. Example workflow to copy or move some files:

- add files from source dirs (you can select files from multiple dirs in `nnn`) to selection
- navigate to a target directory
- use <kbd>P</kbd> (cp) or <kbd>V</kbd> (mv) to copy or move the selected files

Absolute paths of the selected files are copied to `.selection` in the config directory when an operation is run on the current selection. The path is shown in the help and configuration screen. If `$NNN_COPIER` is set the file paths are also copied to the system clipboard.

To flush the selection without running any operation use the _edit, flush selection_ key. The list is flushed even if unchanged. Use this key to remove a file from selection after you navigate away from its directory. Flushing doesn't end the selection mode. You can add more files to the selection and edit/flush the list again.

Repeat range selection on the same entry twice to clear selection completely.

**Notes:**

1. To work with a selection, the paths of the selected files are read from the `.selection` file. The file can be directly edited to remove any entries but it's not recommended.
2. The `.selection` file is shared between multiple instances of `nnn`. The most recent instance writing to the file overwrites the entries from earlier writes.

## Prompts

The prompts (except the filter prompt) support some bash-like command-line shortcuts - <kbd>^A</kbd> (or <kbd>Home</kbd>), <kbd>^E</kbd> (or <kbd>End</kbd>), <kbd>^U</kbd>.

Key <kbd>^L</kbd> clears and <kbd>Esc</kbd> exits all prompts (except the command prompt).

To exit the command prompt, clear the input and press <kbd>Enter</kbd>. When compiled with libreadline, <kbd>^D</kbd> works too.

The command prompt understands environment variables (like `$PWD`) and aliases (if your shell supports) (how to set one for the [selection list](https://github.com/jarun/nnn/wiki/Basic-use-cases#grab-selection-manually)). To fuzzy-select commands from your shell history at the command prompt and issue them after editing (like [fc](http://manpages.ubuntu.com/manpages/bionic/man1/fc.1posix.html)), copy the plugin `fzhist` (as `h` maybe?) in your `$PATH`.

The special variable `$nnn` denotes the current entry. It is accessible from the command prompt or a spawned shell.

All binary questions are confirmed by <kbd>y</kbd> or <kbd>Y</kbd>.

The filter prompt interprets the following keys specially:

| Key | Function |
|:---:| --- |
| <kbd>/</kbd> | Additional Lead key |
| <kbd>^P</kbd> | Run filter as command (if the relevant program option is used)<br>otherwise, shows the built-in prompt |
| <kbd>^char</kbd> | Usual keybind functionality |
| <kbd>Esc</kbd> | Exit filter prompt, but don't redraw |
| <kbd>?</kbd> | Show help and config screen _(if filter is empty)_ |
| <kbd>=</kbd> | Launch an application _(if filter is empty)_ |
| <kbd>]</kbd> | Show built-in prompt _(if filter is empty)_ |
| <kbd>:</kbd> <kbd>;</kbd> | Run a plugin by its key _(if filter is empty)_ |

## File size

The minimum file size unit is byte (B). The rest are K, M, G, T, P, E, Z, Y (powers of 1024), same as the default units in `ls`.

## File indicators

| Indicator | File type |
|:---:| --- |
| `/` | Directory |
| `*` | Executable |
| <code>&#124;</code> | Fifo |
| `=` | Socket |
| `@` | Symbolic link |
| `b` | Block device |
| `c` | Character device |
| `?` | Unknown |

## Status bar symbols

| Symbol | Meaning |
|:---:| --- |
| `x/y` | current file num / total |
| `[0/1:n]` | selection mode off/on:number of selected files |
| `Y` | selection mode |
| `T` | modification time sorted |
| `A` | access time sorted |
| `Z` | size sorted |
| `E` | file extension sorted |
| `du` | disk usage |
| `au` | apparent disk usage |