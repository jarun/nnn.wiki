## Index

- [quickstart](#quickstart)
- [add bookmarks](#add-bookmarks)
- [cd on quit](#cd-on-quit)
- [open text files in separate window](#open-text-files-in-separate-window)
- [shell depth indicator](#shell-depth-indicator)
- [open as root](#open-as-root)
- [use as default file manager](#use-as-default-file-manager)
- [adjust your pager to view files better](#adjust-your-pager-to-view-files-better)
- [browse images](#browse-images)
- [take quick notes](#take-quick-notes)
- [launch applications](#launch-applications)
- [create your own plugins](#create-your-own-plugins)
- [prompt shortcuts](#prompt-shortcuts)
- [copy file paths](#copy-file-paths)
  - [to clipboard](#to-clipboard)
  - [grab selection manually](#grab-selection-manually)
- [file picker](#file-picker)
- [SSHFS mounts](#sshfs-mounts)
- [show cp mv progress](#show-cp-mv-progress)
- [integrate patool](#integrate-patool)
- [creating batch links](#creating-batch-links)
- [remote transfers](#remote-transfers)
- [dot files on top](#dot-files-on-top)
- [disable bold fonts](#disable-bold-fonts)

## quickstart

1. Install the [utilities you may need](#utility-dependencies) based on your regular workflows.
2. Configure [cd on quit](#cd-on-quit).
3. Optionally open all text files in `$EDITOR` (fallback vi): `export NNN_USE_EDITOR=1`
4. For additional functionality [install plugins](https://github.com/jarun/nnn/tree/master/plugins#installing-plugins) and the GUI app launcher [`nlaunch`](https://github.com/jarun/nnn/tree/master/misc/nlaunch).

- Don't memorize keys. Arrows, <kbd>/</kbd> and <kbd>q</kbd> suffice. Press <kbd>?</kbd> for help on keyboard shortcuts anytime.
- To set `nnn` as the default file manager, follow these [instructions](#use-as-default-file-manager).

## add bookmarks

Set environment variable `NNN_BMS` as a string of `key_char:location` pairs (max 10) separated by semicolons (`;`):

    export NNN_BMS='d:~/Documents;u:/home/user/Cam Uploads;D:~/Downloads/'

NOTE: Bookmark keys should be **single-character** to use them in combination with the Leader key.

## cd on quit

To quit `nnn` and switch to the directory last opened follow the instructions below.

Pick the appropriate file for your shell from [`misc/quitcd`](https://github.com/jarun/nnn/tree/master/misc/quitcd) and add the contents to your shell's rc file. You'll need to spawn a new shell for the change to take effect. You should start `nnn` as `n` (or modify the function name to something else). To change directory on quit press `^G` while exiting.

If opted, `nnn` writes the last working directory to

    ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.lastd

Note: The extra key to _cd on quit_ is to avoid writing to a file every time `nnn` quits. This also gives the user the flexibility to choose which directory (s)he wants to land into after starting `nnn` rather than having it decided beforehand.

## open text files in separate window

    export NNN_USE_EDITOR=1

Set up a script (say `ewrap`) to open the editor in a new terminal window. You may want to change the terminal and the editor in the sample snippet below:

```
#!/usr/bin/env sh

xfce4-terminal -e "vim $@"
```

Make `ewrap` executable and drop it somewhere in your `$PATH`.

Set `$VISUAL` (or `$EDITOR` if you don't have `$VISUAL) to `ewrap`:

    export VISUAL=ewrap

NOTE: If you are using a tiling window manager, the new terminal window with the editor would open beside your current window. In case of traditional window managers, the new window will be placed as per the window manager's placement configuration e.g. smart or centered on XFCE4.

## shell depth indicator

If you use `!` to spawn a shell in the current directory, it could be nice to add: 

    [ -n "$NNNLVL" ] && PS1="N$NNNLVL $PS1"

To your shells rc. This will have your prompt indicate that you are within a shell that will return you to nnn when you are done.

This together with [cd on quit](#cd-on-quit) becomes a powerful combination. 

## open as root

If you are a sudoer, open a new instance of `nnn` from the prompt with `sudo nnn`.

You can also have a short and sweet (but powerful) alias (which also works at the `nnn` prompt):

    alias N='sudo nnn -dHi'

## use as default file manager

Configuration details to set up `nnn` as the default file manager or a keybind to launch `nnn` are [here](https://github.com/jarun/nnn/wiki/nnn-as-default-file-manager).

## adjust your pager to view files better

**Note: This that this is severe abuse of your pager, but it makes your life richer.**

It would be convenient to have your pager choose how to view non-text files.

You could make your own customized pager handler or you could start by downloading: 

`$ wget https://github.com/0xACE/lesspipe/raw/personal/lesspipe.sh`

or `git clone https://github.com/0xACE/lesspipe` and then make sure you switch to the `personal` branch where some updates has been made.

and then have the file on some path, say:

`~/git/lesspipe/lesspipe.sh`

And then add:

    export PAGER=less
    [ -r "$HOME/git/lesspipe/lesspipe.sh" ] && export LESSOPEN="| $HOME/git/lesspipe/lesspipe.sh %s"
    export LESS='-Ri '

To your `~/.bashrc` or your shell rc.

This will now allow you to view files in `nnn` by hitting the `Open in PAGER` key `p`. This will then open your file piped through `lesspipe.sh` which has piped the file to other interpreters.

Note that you might want to install the following packages:

    antiword - support for word file
    cabextract - support for cab files
    cdrkit (cdrtools) - support for iso files
    fastjar - support for jar files
    html2text (python-html2text, python2-html2text) - support for html files
    mediainfo - support for some metadata for mediafiles
    viu - support for some image file
    imagemagick - support for some image file
    p7zip - support for 7za files
    perl 
    rpmextract - support for rpm files
    unrar - support for rar files
    unrtf - support for rtf file
    unzip - support for zip files
    source-highlight - support syntax highlighting

In the future that `lesspipe.sh` link might change to using `atool` rather than these seperate archive handlers.

## browse images

The plugin `sxiv` (needs `sxiv`) is particularly useful to browse mages in a directory, set wallpaper or copy image path to clipboard ([instructions](https://wiki.archlinux.org/index.php/Sxiv#Assigning_keyboard_shortcuts)).

There are 2 additional plugins - `viuimg` (browse images directly in the terminal) and `thumb` (show image thumbnails in the terminal (needs `lsix`) to cater to images.

## take quick notes

Set the **_absolute_** path of a file to take quick notes and reminders anytime:

    export NNN_NOTE='/home/user/.mynotes'

Tip: To keep the file synced across systems you may want to specify a file synced by a cloud storage service or stored in a network share.

## launch applications

GUI applications can be launched using a drop-down menu if you have [`nlaunch`](https://github.com/jarun/nnn/tree/master/misc/nlaunch) in your `$PATH`.

If you are not using `nlaunch`, applications can be launched from the prompt. Use `&` to launch GUI applications in the background so you can continue using `nnn`.

Note that you can also launch an instance of your favorite terminal in the current directory (_**open terminal here...**_) this way.

## create your own plugins

You can create your own plugins by putting them in `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/plugins`. For example you could create a executable shell script `git-changes`:

    #!/usr/bin/env sh
    git log -p -- "$@"

And then trigger it by hitting the key `R` and selecting `git-changes` which will conveniently show the git log of changes to the particular file along with the code for a quick and easy review. 

## prompt shortcuts

The prompts (expect the filter prompt) support some bash-like command-line shortcuts - <kbd>^A</kbd> (or <kbd>Home</kbd>), <kbd>^E</kbd> (or <kbd>End</kbd>), <kbd>^U</kbd>.

Key <kbd>^L</kbd> clears and <kbd>Esc</kbd> exits all prompts (except the command prompt).

To exit the command prompt (uses libreadline), clear the input and press <kbd>Enter</kbd> or <kbd>^D</kbd>.

## copy file paths

#### to clipboard

Along with default copy, `nnn` can pipe the absolute path of the current file or multiple files to a copier script. For example, you can use `xsel` on Linux or `pbcopy` on macOS. There's a sample [copier script](https://github.com/jarun/nnn/blob/master/misc/clipboard-copier/copier) you can edit for your OS.

To inform `nnn` of the executable copier script location:

    export NNN_COPIER="/absolute/path/to/copier"

#### grab selection manually

The file paths are `NUL`-terminated, so additional processing is required to make them usable.

To get a space-separated list of the file paths in selection:

    cat ~/.config/nnn/.selection | xargs -0 echo

To get a newline-separated list of the file paths in selection:

    # bash/zsh
    ls -ltr `cat ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection | tr '\0' '\n'`
    ls -ltr $(cat ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection | tr '\0' '\n')

    # fish
    ls -ltr (cat ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection | tr '\0' '\n')

An alias may be handy, e.g. when you want to copy selection at the _run a command_ prompt:

    alias ncp="cat ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection | tr '\0' '\n'"

so you can easily handle files together (**even at the `nnn` command prompt!**):

    # bash/zsh
    ls -ltr `ncp`
    ls -ltr $(ncp)
    vimdiff $(ncp) // compare 2 selected files

    # fish
    ls -ltr (ncp)
    vimdiff (ncp) // compare 2 selected files

To get the list in a file:

    ncp > out.txt

## file picker

To use `nnn` as a file picker and redirect the output to other programs, use [picker](https://github.com/jarun/nnn/blob/master/plugins/picker).

Ways to pick files:

- use selection and press <kbd>q</kbd> to quit
- press <kbd>Enter</kbd> to pick any earlier selection and the current entry (to avoid selecting the last file in the selection twice, press <kbd>q</kbd> instead).

Notes:

- pressing <kbd>Enter</kbd> on a directory enters it; when trying to pick a directory, e.g. to pipe to `cd`, use single file selection and press <kbd>q</kbd>
- to discard selection and quit, press <kbd>^G</kbd>

Example picker mode use cases:

```
// list some files
$ ls -l $(nnn -p -)
-rw-rw-r-- 1 vaio vaio 14722 Jul 10 07:24 /home/vaio/GitHub/nnn/CHANGELOG
-rw-rw-r-- 1 vaio vaio  1472 Jul  7 21:49 /home/vaio/GitHub/nnn/LICENSE
-rw-rw-r-- 1 vaio vaio  1697 Jul 10 07:24 /home/vaio/GitHub/nnn/Makefile
```

```
// Attach some files and send a mail
$ neomutt -a $(nnn -p -) ...
```

```
// append some files to MOC playlist
$ mocp -a $(nnn -p -)
```

## SSHFS mounts

To connect to and mount remote shares using SSHFS, `nnn` requires the ssh configuration file `~/.ssh/config` to have the host entries. sshfs reads this file.

Example host entry for a Termux environment on Android device:

```
Host phone
    HostName 192.168.0.102
    User u0_a117
    Port 8022
```

The above host `phone` will be mounted at `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/phone`. `nnn` creates the directory `phone` if it doesn't exist.

If you need to pass options to the `sshfs` command, you can do so:

    export NNN_SSHFS_OPTS='sshfs -o reconnect,idmap=user,cache_timeout=3600'

The options must be preceded by `sshfs` and comma-separated without any space between them.

Notes:

1. `nnn` takes you to the mount point after successful mounts. To jump back to the last directory, press the usual <kbd>-</kbd>.
2. `nnn` doesn't delete the mount point on unmount to prevent accidental data loss. **Please ensure the mount point is not mounted if you are deleting it manually.**
3. More information on [SSHFS](https://wiki.archlinux.org/index.php/SSHFS).

## show cp mv progress

**Note:** BSD and macOS users can press <kbd>^T</kbd> to check the progress.

[advcpmv](https://github.com/jarun/advcpmv) is used to show cp and mv progress on Linux.

To enable the feature, copy the avdcpmv-patched binaries in your PATH. Note that it's important to rename the binaries as `cpg` and `mvg`.

    sudo cp src/cp /usr/local/bin/cpg
    sudo cp src/mv /usr/local/bin/mvg

Then export the required variable.

    export NNN_CP_MV_PROG=1

## integrate patool

On systems where `atool` is not available but `patool` is, drop a copy of the Python3 script [natool](https://github.com/jarun/nnn/tree/master/misc/natool) as `atool` somewhere in `$PATH`.

#### creating batch links

To create symbolic or hard links in batch:

- select the file(s) you want to link
- go to the target directory
- press <kbd>n</kbd>
- enter the link suffix (or `@` for no suffix)
- press `s` for symbolic link or `h` for hard link

## remote transfers

`nnn` can mount remotes over SSHFS. For servers you connect to regularly it's a super simple solution to transfer files.

For infrequent servers, lftp can be used with `nnn` for automated remote transfers or copying a selection to a server. Visit the [wiki page](https://github.com/jarun/nnn/wiki/remote-transfers-simplified) for more details on the integration.

## dot files on top

To show all files starting with dot (`.`, hidden files on Linux):

    export LC_COLLATE="C"

## disable bold fonts

Most modern terminal emulators have the option to disable bold fonts.