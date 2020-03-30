This is the second part of the power features series ([Part 1](https://github.com/jarun/nnn/wiki/Power-features-1)).

### 11. Full-featured batch file renamer*

Plugin `.nmv` is a full-featured batch renamer utility that `nnn` auto-detects and invokes. If plugins are not installed `nnn` uses the built-in (and feature limited) fallback batch file renaming capability.

### 12. Auto-synced selection for terminal multiplexers

All instances of `nnn` write to the same selection file on the disk when a file is selected. The file paths written by the last instance in which files were selected is available to all other instances. So, if you have 2 instances of `nnn` _open_ in 2 panes of a terminal multiplexer, you can select in one pane and use the selection (e.g. to copy or move) in the other pane.

_Did you know?_ `nnn` can select files across directories and contexts!

### 13. Open text files detached

It's easy to set up a custom text file opener script for `nnn` to open text based files in a new `tmux` split pane or a new terminal tab/window ([instructions with sample script](https://github.com/jarun/nnn/wiki/Basic-use-cases#text-file-in-new-panetabwindow)).

### 14. Run custom commands with fine grained controls

`nnn` can not only run custom commands with configurable keybinds (e.g. `git log` with <kbd>g</kbd>), you can also control several aspects of how the command would be run (like skip dir refresh after running commands which do not change directory entries, skip user confirmation after execution of commands that block, indicate a GUI application etc.). Head [here](https://github.com/jarun/nnn/tree/master/plugins#running-commands-as-plugin) for details. The information is available in the man page as well.

### 15. Export file list*

Use the shortcut <kbd>></kbd> to export the list of (filtered) entries to a temporary file and edit it in your editor.

There's also a plugin `treeview` to list the files in the current directory along with permissions and size as a tree.

### 16. Enhanced X11 integration

In addition to opening all files with the desktop opener by default in a desktop environment, `nnn` comes with an additional option `-x` to show desktop notifications when operations like copy, move or remove complete and to keep selection in sync with the system clipboard.

### 17. Configurable middle mouse click*

If your version of `ncurses` supports it, the middle mouse click can be configured to emulate any key by defining the config option `NNN_MCLICK`.

### 18. Subtree search and open file (or go to directory)

The plugins `fzopen` and `fzcd`are handy to fuzzy search and find a file/directory in a subtree and open it or open the containing directory in the current or a different context in `nnn`.

### 19. Compile out features

Compiling `nnn` from source is super-easy because of minimal library dependencies. And we take complete advantage of this! One of the major implementation aspects of `nnn` is extreme modularity. So you can pick just the pieces you need and make it even leaner and lighter!!! For example, you can compile out libreadline usage [`O_NORL=1`] (and let `nnn` use its own input handler), compile in PCRE and replace POSIX regex calls [`O_PCRE=1`], compile out mouse support [`O_NOMOUSE=1`] or compile out locale support [`O_NOLOC=1`] (risky). You can also compile `nnn` statically [`O_STATIC=1`].

### 20. Access time and inode change time*

In addition to modification time (default), `nnn` can also order files by access time and inode change time.

### 21. Trash files

By default `nnn` deletes files irrecoverably using `rm`. To trash files instead, install `trash-cli`. Then tell `nnn` to use it:

    export NNN_TRASH=1

### 22. Cool goodies!

1. If an idle timeout is set and none of the platform-specific terminal lockers are found, `nnn` invokes `cmatrix` as the fallback. Try the option `-t` for this really cool eye candy!
2. Use option `-F` to show fortune cookies in the help and settings screen (key <kbd>?</kbd>)!*

__*:__ These features are still in master, planned for the next release.