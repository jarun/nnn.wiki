## Add bookmarks

Set environment variable `NNN_BMS` as a string of `key_char:location` pairs (max 10) separated by semicolons (`;`):

    export NNN_BMS='d:~/Documents;u:/home/user/Cam Uploads;D:~/Downloads/'

**Note:** To jump back and forth a specific directory during a session, you can pin the directory and visit it as you need.

## Configure cd on quit

Pick the appropriate file for your shell from [`misc/quitcd`](https://github.com/jarun/nnn/tree/master/misc/quitcd) and add the contents to your shell's rc file. You'll need to spawn a new shell for the change to take effect. You should start `nnn` as `n` (or your preferred function name/alias).

If opted, `nnn` writes the last working directory to

    ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.lastd

Post v2.7, by default `nnn` will cd on quit if `NNN_TMPFILE` is set. To cd on quit only when <kbd>^G</kbd> is pressed (and return to start directory using other quit options), move the `NNN_TMPFILE` export below the call to `nnn` in the function/alias.

**Note:** The extra key <kbd>^G</kbd> to _cd on quit_ is to avoid writing to a file every time `nnn` quits. This also gives the user the flexibility to choose which directory (s)he wants to land into after starting `nnn` rather than having it decided beforehand.

## Hot-plugged drives

Mount status external storage devices can be toggled in a REPL using the plugin [`nmount`](https://github.com/jarun/nnn/blob/master/plugins/nmount).

For auto-mounting external storage drives use udev rules or udisks wrappers.

## Preview image, video

![](https://i.imgur.com/14iPDIq.png)

There are several plugins to preview images and videos in the terminal:

- `imgthumb` - show image thumbnails in the terminal
- `vidthumb` - show video thumbnails in the terminal
- `imgviu` - browse images in the terminal

In addition, the plugin `imgsxiv` (opens its own window) is particularly useful to browse images in a directory, set the wallpaper or copy image path to clipboard ([instructions](https://wiki.archlinux.org/index.php/Sxiv#Assigning_keyboard_shortcuts)).

## Browse, rename images

The following procedure uses `imgsxiv` plugin and `dmenu` (`zenity` can replace `dmenu`).

Add the `sxiv` key-handler with the following content script at `~/.config/sxiv/exec/key-handler`:

```
#!/usr/bin/env sh

# ^X-^R: prompt for new image name (needs `dmenu`) and `mv`
# ^X-^C: copy the image path to X clipboard (needs `xclip`)

# Example zenity prompt:
#   name="$(zenity --entry --display=:0.0 --text "rename $file to")" 2> /dev/null

while read -r file
do
    case "$1" in
        "C-r")
                name="$(dmenu -p "rename $file to: ")" 2> /dev/null
                if ! [ -z "$name" ]; then
                    mv "$file" "$name"
                fi
                ;;
        "C-c")
                printf "%s" "$file" | xclip -selection clipboard ;;
        *)
                printf "Sorry, I don't understand"
                exit 1
                ;;
    esac
done
```

Now hover on an image or directory and open it with the `imgsxiv` plugin. Browse images and press `^X` followed by `^R` to rename an image.

For file operations visit [sxiv issue #228](https://github.com/muennich/sxiv/issues/228#issuecomment-260261751).

## Read pdf as text

The plugin `pdfview` can convert and render PDF files as text in the terminal.

It has 2 methods to convert PDF to text. Please go through the script for the details.

## Text file in new tab/window

    export NNN_USE_EDITOR=1

Set up a script (say `ewrap`) to open the editor in a new `xfce4-terminal` tab (you may want to change the terminal and the editor in the sample snippet below):

```
#!/usr/bin/env sh

# Remove option --tab for new window
xfce4-terminal --tab -e "vim '$*'"
```

Make `ewrap` executable and drop it somewhere in your `$PATH`.

Set `$VISUAL` (or `$EDITOR` if you don't have `$VISUAL) to `ewrap`:

    export VISUAL=ewrap

It's _**important**_ to use the program option `-E` with detached editing enabled. `nnn` internal operations which need to wait for the editor (like batch rename, copy/move as) wouldn't work as usual because the control returns to `nnn` after the terminal emulator is spawned. To avoid this, set `$VISUAL` as above and `$EDITOR` to a CLI editor (like `vim`). The program option forces `$EDITOR` to be used for internal operations (overriding `$VISUAL` which takes precedence otherwise).

**Note:** If you are using a tiling window manager, the new terminal window with the editor would open beside your current window. In case of traditional window managers, the new window will be placed as per the window manager's placement configuration e.g. smart or centered on XFCE4.

An alternative approach is to combine and use `nnn` with a multiplexer like `dvtm`:

![](https://i.imgur.com/gLCuaqX.png)

## Run commands

There are several ways to run commands from `nnn`:

1. Launch a shell within the current directory. This is your regular shell.
2. Use the prompt key to show the prompt and enter your command. The commands are invoked using the `$SHELL` so use can use commands, aliases, environment variables, pipes, redirections.
3. If you use the _navigate-as-you-type_ mode, you can type a command at the filter prompt (ensure auto-cd doesn't happen due to a matching filter) and press the prompt key to invoke the command using the `$SHELL`. You have to use the relevant program option to be able to do that.
4. You can also assign keys to arbitrary non-background cli commands (non-shell-interpreted) you use frequently and invoke like plugins. ([instructions](https://github.com/jarun/nnn/tree/master/plugins#running-commands-as-plugin)).

## Launch applications

GUI applications can be launched using a drop-down menu using plugin `launch`. `nnn` picks it up from the plugin location. If `launch` is not found, `nnn` shows a regular prompt for the application executable name.

To configure `launch` as an independent app launcher add a keybind to open launch in a terminal e.g.,

    xfce4-terminal -e "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/plugins/launch

GUI applications can also be launched from the prompt. Use `&` to launch in background so `nnn` isn't blocked.

**Note:** You can also launch an instance of your favorite terminal in the current directory (_**open terminal here...**_) this way.

## Open as root

If you are a sudoer, open a new instance of `nnn` from the built-in prompt with `sudo nnn`.

You can also have a short and sweet (but powerful) alias (which also works at the `nnn` prompt):

    alias N='sudo nnn -dHi'

## File picker

To use `nnn` as a file picker and redirect the output to other programs, use [`picker`](https://github.com/jarun/nnn/blob/master/plugins/picker).

Ways to pick files:

- use selection and press <kbd>q</kbd> to quit
- press <kbd>Enter</kbd> to pick any earlier selection and the current entry (to avoid selecting the last file in the selection twice, press <kbd>q</kbd> instead).

**Notes:**

1. pressing <kbd>Enter</kbd> on a directory enters it; when trying to pick a directory, e.g. to pipe to `cd`, use single file selection and press <kbd>q</kbd>
2. to discard selection and quit, press <kbd>^G</kbd>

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

## Remote mounts

#### SSHFS

Example primary setup: [connect to Termux from Ubuntu](https://gist.github.com/jarun/660fd1d5e79e1a4038de8ba5f2e1a513).

To connect to and mount remote shares using SSHFS, `nnn` requires the ssh configuration file `~/.ssh/config` to have the host entries. sshfs reads this file.

Example host entry for a Termux environment on Android device:

```
Host *
    ServerAliveInterval 300
    ServerAliveCountMax 2

Host mobile
    HostName 192.168.43.1
    User u0_a117
    Port 8022
    Compression no
    Ciphers chacha20-poly1305@openssh.com
```

The above host `phone` will be mounted at `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/phone`. `nnn` creates the directory `phone` if it doesn't exist.

If you need to pass options to the `sshfs` command, you can do so:

    export NNN_SSHFS_OPTS='sshfs -o reconnect,idmap=user,cache_timeout=3600'

The options must be preceded by `sshfs` and comma-separated without any space between them.

#### rclone

The remote needs to be [configured and authenticated](https://rclone.org/docs/) beforehand. The name used to configure is all `nnn` needs to connect and mount (as well as unmount) the remote service locally.

Like SSHFS, if you need to pass options, use the dedicated environment variable:

    export NNN_RCLONE_OPTS='rclone mount --read-only --no-checksum'

A maximum of 5 flags can be passed.

#### Unmount remotes

The unmount option (which also unmounts mounted archives BTW) works in 2 ways:

1. hover on the mountpoint, press the key to unmount (this works for both remotes and archives)
2. if the current entry is not a mount point, it prompts for the remote host name

**Notes:**

1. `nnn` takes you to the mount point after successful mounts. To jump back to the last directory, press the usual <kbd>-</kbd>.
2. `nnn` doesn't delete the mount point on unmount to prevent accidental data loss. **Please ensure the mount point is not mounted if you are deleting it manually.**
3. More information on [SSHFS](https://wiki.archlinux.org/index.php/SSHFS).

## Take quick notes

Add the path to your note file OR directory (if your editor supports opening a dir like `vim`) to the plugin `notes`.

Tip: To keep the file synced across systems you may want to specify a file synced by a cloud storage service or stored in a network share.

## Reverse sort

`nnn` rolls over at edges, making it very easy to jump to the last file and move up to view the files reverse sorted.

## Drag and drop

Use the plugin `dragdrop`.

## Shell depth indicator

If you use `!` to spawn a shell in the current directory, it could be nice to add: 

    [ -n "$NNNLVL" ] && PS1="N$NNNLVL $PS1"

To your shells rc. This will have your prompt indicate that you are within a shell that will return you to nnn when you are done.

This together with [cd on quit](#configure-cd-on-quit) becomes a powerful combination.

## Copy paths in selection

#### to clipboard

Along with default copy, `nnn` can pipe the absolute path of the current file or multiple files to a copier script. For example, you can use `xsel` on Linux or `pbcopy` on macOS. There's a sample [`copier`](https://github.com/jarun/nnn/blob/master/misc/clipboard-copier/copier) you can edit for your OS.

To inform `nnn` of the executable copier script location:

    export NNN_COPIER="/absolute/path/to/copier"

#### grab selection manually

The file paths are `NUL`-terminated, so additional processing is required to make them usable.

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

## Duplicate file

To duplicate the current entry:

- press <kbd>^R</kbd>
- keep the name unchanged in the prompt and press <kbd>Enter</kbd>
- in the next prompt ("copy name"), provide the preferred name for the duplicate and press <kbd>Enter</kbd>

NOTE: To cancel the rename or duplicate operations, press <kdb>Enter</kbd> in both prompts without changing the file name.

## Create batch links

To create symbolic or hard links in batch:

- select the file(s) you want to link
- go to the target directory
- press <kbd>n</kbd>
- press `s` for symbolic link or `h` for hard link
- enter the link suffix (or `@` for no suffix)

## Hidden files on top

To show all files starting with dot (`.`, hidden files on Linux):

    export LC_COLLATE="C"

## Disable bold fonts

Most modern terminal emulators have the option to disable bold fonts.