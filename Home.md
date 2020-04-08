## Welcome to the `nnn` wiki!

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9f/Noto_Emoji_Oreo_1f34a.svg/96px-Noto_Emoji_Oreo_1f34a.svg.png) The intention of this wiki is to make the transition to a new utility simpler and keep the learning curve low. It's editable. Feel free to add to the knowledge base.

Visit the [project home](https://github.com/jarun/nnn) for the list of features, installation instructions and general usage.

The name `nnn` is a recursive acronym from _Nnn's Not Noice!_.

## Contexts

Contexts serve the purpose of exploring multiple directories simultaneously. 4 contexts are available. The status of the contexts are shown in the top left corner:

- the current context is in reverse video
- other active contexts are underlined
- rest are inactive

Cycle contexts using <kbd>Tab</kbd> or <kbd>Shift+Tab</kbd>. Use context-specific colors (see below) to identify each context easily.

On context creation, the state of the previous context is copied. Each context remembers its last visited directory.

### Context color

Each context can have its own directory color specified in `NNN_COLORS`. The color codes are:

    0: black, 1: red, 2: green, 3: yellow, 4: blue (default), 5: magenta, 6: cyan, 7: white

### Dual pane

The `nnn` way is to work with multiple contexts for repetitive workflows. E.g.,
- select files in context 1
- <kbd>Tab</kbd> to context 2 (which also creates a new context if necessary)
- navigate to destination directory in context 2
- move the selection
- continue with other workflows with these 2 contexts.

**Tip:** Set different directory colors to easily distinguish between contexts.

It's possible to simulate dual pane too! Any number of `nnn` instances can be opened simultaneously using a terminal multiplexer. For example, to open 2 instances or a dual pane mode in [`dvtm`](https://github.com/martanne/dvtm), run:

```sh
dvtm n n
```

You can also have an alias:

```sh
alias n2="dvtm n n"
```

or a Bash function to handle arguments:

```sh
n2()
{
    dvtm "nnn -nr $@" "nnn -nr $@"
}
```

## Sessions

Sessions are a way to save and restore states of work. A session stores the settings and contexts. All the session files are located in the `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/sessions` directory by the session name.

Sessions can be loaded dynamically from within a running `nnn` instance, or with a [program option](https://github.com/jarun/nnn/wiki/Usage#program-options).

**Note:** When a session is loaded dynamically, the last working session is saved automatically to a dedicated -- "last session" -- session file with the name "@".

## Filters

Filters are strings to find matching entries in the current directory instantly (_search-as-you-type_). There is a [program option](https://github.com/jarun/nnn/wiki/Usage#program-options) to switch to regex filters. Matches are case-insensitive by default. In each context the last filter is persisted at runtime or in saved sessions.

#### Special keys at filter prompt

| Key | Function |
|:---:| --- |
| <kbd>^char</kbd> | Usual keybind functionality |
| <kbd>Esc</kbd> | Exit filter prompt but skip dir refresh |

Special keys at **_empty filter prompt_**:

| Key | Function |
|:---:| --- |
| <kbd>?</kbd> | Show help and config screen |
| <kbd>/</kbd> | Toggle between string and regex |
| <kbd>:</kbd> | Toggle case-sensitivity |
| <kbd>^L</kbd> | Clear filter (_if prompt is non-empty_)<br>OR apply last filter |

Additional special keys at **_empty filter prompt_** in **_nav-as-you-type_** mode:

<table>
<tr><th>Listing 1</th><th>Listing 2</th></tr>
<tr><td>

| Key | Function |
|:---:| --- |
| <kbd>'</kbd> | Go to first non-dir file |
| <kbd>+</kbd> | Toggle proceed on open |
| <kbd>,</kbd> | Pin CWD |
| <kbd>-</kbd> | Go to last visited dir |
| <kbd>.</kbd> | Show hidden files |
| <kbd>;</kbd> | Run a plugin by its key |

</td><td>

| Key | Function |
|:---:| --- |
| <kbd>=</kbd> | Launch a GUI application |
| <kbd>></kbd> | Export file list |
| <kbd>@</kbd> | Visit start dir |
| <kbd>]</kbd> | Show command prompt |
| <kbd>`</kbd> | Visit / |
| <kbd>~</kbd> | Go HOME |

</td></tr> </table>

#### Common regex use cases

- to list all matches starting with the filter expression, start with a `^` (caret)
- type `\.mkv` to list all MKV files
- use `.*` to match any character (_sort of_ fuzzy search)
- exclude filenames having `nnn` ([with PCRE](https://github.com/jarun/nnn/wiki/Developer-guides#compile-with-pcre)): `^(?!nnn)`

#### Limitation

Use regex for case-sensitive filtering with wide chars as the function [`strcasestr`](https://manpages.ubuntu.com/manpages/bionic/en/man3/strcasestr.3.html) (used for string filters) does not work with multibyte locales ([ref1](https://www.gnu.org/software/libunistring/manual/libunistring.html#char-_002a-strings), [ref2](https://www.gnu.org/software/gnulib/manual/html_node/c_002dstrcasestr.html)).

## Nav-as-you-type

In this mode directories are opened in filter mode, allowing continuous navigation. Works best with the **arrow keys**.

When there's a unique match and it's a directory, `nnn` auto selects the directory and enters it in this mode. Use the relevant [program option](https://github.com/jarun/nnn/wiki/Usage#program-options) to disable this behaviour.

This mode takes navigation to the next level when short, unique keypress sequences are possible. For example, to reach `nnn` development directory (located at `~/GitHub/nnn`) from my `$HOME` (which is the default directory the terminal starts in), I use the sequence <kbd>g</kbd><kbd>n</kbd>.

To start in _nav-as-you-type_ mode, use the relevant [program option](https://github.com/jarun/nnn/wiki/Usage#program-options) or press the _nav-as-you-type_ toggle key.

## Selection

`nnn` allows file selection across directories and contexts!

There are 3 groups of [keybinds](https://github.com/jarun/nnn/wiki/Usage#keyboard-mouse) to add files to selection:

- hovered file selection toggle (deselects if `+` is visible before the entry, else adds to selection)
- add a range of files to selection (repeat the range key on the same entry twice to clear selection completely) 
- add all files in the current directory to selection

A selection can be edited, copied, moved, removed, archived or linked. Example workflow to copy or move some files:

- add files from source dirs (you can select files from multiple dirs in `nnn`) to selection
- navigate to a target directory
- use <kbd>^P</kbd> (cp) or <kbd>^V</kbd> (mv) to copy or move the selected files

Absolute paths of the selected files are copied to `.selection` file in the config directory.

To edit the selection use the _edit selection_ key. Use this key to remove a file from selection after you navigate away from its directory or remove duplicates. Editing doesn't end the selection mode. You can add more files to the selection and edit the list again. If no file is selected in the current session, this option attempts to list the selection file.

### Access selection outside `nnn`

#### File paths to system clipboard

Use the [program option](https://github.com/jarun/nnn/wiki/Usage#program-options) `-x` to copy selection to the system clipboard. You must have plugins installed.

#### Grab file paths manually

Many plugins use this method. The file paths are `NUL`-terminated, so additional processing is required to make them usable.

To run `ls -l` on the file paths in selection:

```sh
xargs -0 ls -l < "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection"
```

An special variable may be handy:

```sh
export sel=${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection
```

so you can easily handle files together (**even at the `nnn` command prompt!**):

```sh
xargs -0 ls -l < $sel // compare 2 selected files
```

**Notes:**

1. The selection file can be directly edited to remove any entries but it's not recommended.
2. The selection file is shared between multiple instances of `nnn`. The most recent instance writing to the file overwrites the entries from earlier writes.
3. If an already selected file doesn't have the `+` symbol before it (say, on a directory refresh or after navigating away and back to the dir), the selection toggle key will add it again.
4. Window managers like i3/sway re-dimensions window and forces redraw when opening a file. So the `+` symbol disappears. To get rid of this use a CLI opener like `nuke`. For example, when opening and renaming files with `nuke`, the images are opened in the terminal in `viu` and there is no window-manager redraw involved. See issue [#464](https://github.com/jarun/nnn/issues/464).

## List input

`nnn` can receive a list of files as input. The paths should be NUL-separated ('\0') but doesn't need to be NUL-terminated. Paths and can be relative to the current directory or absolute.

Input is limited by 65,536 paths or 256 MiB of input.

Start `nnn` in this mode by writing to its standard input. So the output of another command can be piped to it. For example, to list files in current directory larger than 1M:

```sh
find -maxdepth 1 -size +1M -print0 | nnn
```

or you can redirect a list from a file:

```sh
nnn < files.txt
```

A temporary directory will be created containing symlinks to the given paths. Any action performed on these symlinks will be performed _only_ on their targets, after which they might become invalid.

Though the term "files" is used, any input is valid as long as it's a valid path. **Invalid paths are ignored.**

## Prompts

The prompts (except the filter prompt) support readline-like command-line shortcuts. <kbd>Enter</kbd> or <kbd>^D</kbd> at the empty prompt (except the filter prompt) exits the prompt.

Key <kbd>^L</kbd> clears and <kbd>Esc</kbd> exits all prompts.

The command prompt understands environment variables (like `$PWD`) and aliases (if your shell supports). To fuzzy-select commands from your shell history at the command prompt and issue them after editing (like [fc](http://manpages.ubuntu.com/manpages/bionic/man1/fc.1posix.html)), copy the plugin `fzhist` (as `h` maybe?) in your `$PATH`.

The special variable `$nnn` denotes the hovered file name. It is accessible from the command prompt or a spawned shell.

All binary questions are confirmed by <kbd>y</kbd> or <kbd>Y</kbd>.

## File size

The minimum file size unit is byte (B). The rest are K, M, G, T, P, E, Z, Y (powers of 1024), same as the default units in `ls`.

## Symbols

### File indicators

<table>
<tr><th>Listing 1</th><th>Listing 2</th></tr>
<tr><td>

| Indicator | File type |
|:---:| --- |
| `/` | Directory |
| `*` | Executable |
| `\|` | Fifo |
| `=` | Socket |

</td><td>

| Indicator | File type |
|:---:| --- |
| `@` | Symlink to file |
| `b` | Block device |
| `c` | Character device |
| `?` | Unknown |

</td></tr> </table>

**Note:** All links (hard/sym) are dimmed.

### Status bar symbols

| Symbol | Meaning |
|:---:| --- |
| `x/y` | current file num / total |
| `[(s):n/*]` | selection mode off/on:selected file count/range selection on |
| `M` | modification time sorted |
| `A` | access time sorted |
| `C` | change time sorted |
| `S` | size sorted |
| `E` | file extension sorted |
| `V` | version sorted |
| `R` | reverse sorted |
| `du` | disk usage |
| `au` | apparent disk usage |

## Design factors

`nnn` (the core C utility) is, generally speaking, _feature-restricted_. If you are looking for a file manager with tons of fancy features notwithstanding memory consumption and performance, you should look somewhere else. `nnn` includes features which you _really_ need so it can remain light enough to finish your workflow accurately before your train of thought is lost. And the workflows should remain simple and distraction-free.

`nnn` supports [plugins](https://github.com/jarun/nnn/tree/master/plugins) to extend capabilities for specific use cases.

Here's a list of the design decisions driving the core `nnn` program:

- Clean and clutter-free single-window view focused on content
  - Easily switch context/tabs with (Sh)TAB
- Only directories in color, no icons
  - To search/group by extension, use filter or sort by extension option
- No file previews (in core `nnn`)
  - mostly boils down to image browsing and previews; the `sxiv` plugin integrates very well with `nnn` and can be used to browse images, set wallpaper, copy path, browse and rename etc.
  - 2 additional plugins to view images and image thumbnails in the terminal
  - text preview of PDF files is supported through plugin
  - previewing large files on selection is a wastage of processing power and time. A slow/faulty disk or over the network access makes the experience very painful.
  - it's also a risk to privacy and confidentiality (users should see only what they *explicitly* want to see)
  - `nnn` is not a image viewer or pager or editor, there are excellent utilities which specialize in those areas and can be integrated easily
- One utility instead of multiple utilities for related tasks e.g.
  - file management, disk usage analysis, launching apps etc.
- Zero-config comfort-zone for GUI users _out of the box_
- No configuration file and few environment variables
- Easily portable - very limited library dependencies
- Use a standard desktop opener to handle file associations
- Analyze disk usage within the same filesystem, do not follow symbolic links
- Case-insensitive alphabetic content listing instead of all uppercase first
- Directories first in all modes (even in disk usage analyzer mode)
- Case-insensitive version sort
- No navigation restriction with relative paths (let permissions handle it)
- Directory updates are disabled in the following modes:
  - disk usage: re-scans are issued on every change in dir
  - filter mode: content refresh is very disruptive in the workflow
- Limited (4) number of contexts; for more, use another instance
  - Note: [dvtm](http://www.brain-dump.org/projects/dvtm/)/tmux/GNU screen/terminator/tilix/AltYo/byobu support split views
  - file paths copy-paste should work seamlessly between contexts and instances of `nnn`
  - no child directory panes as at one point only one pane is actively used (parent or child)
  - select child directory when parent dir is visited from child dir
- Scan each directory on visit (even in disk usage analyzer mode) rather than storing all the information from the first scan. This keeps the information up to date. To compensate, use fast re-scan with highly optimized algorithms.
- No floating point calculations
- No feature bloat