# The `nnn` magic!

`nnn` unfolds on use. Some exquisite stuff you can do:

- [x] Instantly load, sort, filter thousands of files
- [x] Type to navigate with automatic dir selection
- [x] List input stream and pick entries to stdout or file as list
- [x] Write a plugin in any language and _talk_ to `nnn`
- [x] `find`/`fd`/`grep`/`ripgrep`/`fzf` from `nnn` and list in `nnn`
- [x] Never lose context - start where you quit
- [x] Mount any cloud storage service in a few keypresses
- [x] Select files from anywhere (not just a single dir)
- [x] Unlimited bookmarks, plugins, cmds with custom hotkeys
- [x] Edit and preview markdown, man page, HTML
- [x] Open a file and auto-advance to the next
- [x] Filter filtered entries, export list of visible files
- [x] Configure the middle mouse click to do anything
- [x] Multi-location (or subtree) fuzzy search and visit a file
- [x] Load four dirs with custom settings at once
- [x] Notifications on `cp`, `mv`, `rm` completion
- [x] Auto-sync selection to system clipboard
- [x] Access selection from another instance of `nnn`
- [x] Open text files detached in another pane/tab/window
- [x] Mount and modify archives
- [x] Create files/dirs/duplicates with parents (like `mkdir -p`)
- [x] Toggle hidden with <kbd>.</kbd>, visit `$HOME` with <kbd>~</kbd>, last dir with <kbd>-</kbd>
- [x] Mark a frequently visited dir at runtime
- [x] Sort by modification, access and inode change time
- [x] Compile out/in features with make variables
- [x] Watch matrix text fly or read fortune messages
- [x] Configure in 5 minutes!

## Add bookmarks

There are 2 ways (can be used together) to manage bookmarks.

#### Environment variable `NNN_BMS`

Set environment variable `NNN_BMS` as a string of `key_char:location` pairs separated by semicolons (`;`):

```sh
export NNN_BMS="d:$HOME/Documents;u:/home/user/Cam Uploads;D:$HOME/Downloads/"
```

The bookmarks are listed in the help and config screen (key <kbd>?</kbd>).

#### Symlinked bookmarks

Create symlinks to bookmarked locations within the `bookmarks` directory in the `nnn` config directory.

<kbd>Enter</kbd> at the bookmarks prompt takes to this directory. If `NNN_BMS` is not set, it happens directly on bookmarks key.

To add a new bookmark, visit the directory and press <kbd>B</kbd>. Note that <kbd>,</kbd> only remembers a location in memory.

#### Mark directory

To jump back and forth a specific directory during a session, you can ***mark*** the directory (key <kbd>,</kbd>). Visit it anytime using the Bookmark key followed by <kbd>,</kbd>. If a directory is marked, the Bookmark key lists `,` as well.

## Configure cd on quit

Pick the appropriate file for your shell from [`misc/quitcd`](https://github.com/jarun/nnn/tree/master/misc/quitcd) and add the contents to your shell's rc file. You'll need to spawn a new shell for the change to take effect. You should start `nnn` as `n` (or your preferred function name/alias).

By default, when <kbd>^G</kbd> is pressed, `nnn` writes the last working directory to

    ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.lastd

To _cd on quit_ **always**, export the environment variable `NNN_TMPFILE` set to your preferred file path.

The extra key <kbd>^G</kbd> to _cd on quit_ is to avoid writing to a file every time `nnn` quits and allows on-demand _cd on quit_.

## Sync subshell `$PWD`

To configure `nnn` to cd to the `$PWD` of the exited `bash` subshell, add the following in `.bashrc`:

```bash
nnn_cd()                                                                                                   
{
    if ! [ -z "$NNN_PIPE" ]; then
        printf "%s\0" "0c${PWD}" > "${NNN_PIPE}" !&
    fi  
}

trap nnn_cd EXIT
```

Add a plugin with the following contents:

```sh
#!/usr/bin/env bash

# Description: Start an interactive bash shell.

export nnn="$1"

bash -i
```

You can also use the _run cmd as plugin_ method:

`s:!bash -i*`

## Hot-plugged drives

Mount status external storage devices can be toggled in a REPL using the plugin [`nmount`](https://github.com/jarun/nnn/blob/master/plugins/nmount).

For auto-mounting external storage drives use udev rules or udisks wrappers.

## Image, video, pdf

![](https://i.imgur.com/14iPDIq.png)

In addition to [Live Previews](https://github.com/jarun/nnn/wiki/Live-previews), there is an independent plugin `imgview` to browse images/thumbnails of image, video or audio files in the terminal. Among other viewer utilities, it supports `sxiv` (opens its own window) which is particularly useful to browse images in a directory, set the wallpaper or copy image path to clipboard ([instructions](https://wiki.archlinux.org/index.php/Sxiv#Assigning_keyboard_shortcuts)).

#### Browse, rename images

While the user can preview the hovered image in `preview-tabbed` and rename it, the following procedure is an alternative approach. It requires the `imgview` plugin (with `sxiv`) and `dmenu` (`zenity` can replace `dmenu`).

Save `sxiv` key-handler `~/.config/sxiv/exec/key-handler` with the following content:

```sh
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
                if [ -n "$name" ]; then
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

#### Read pdf as text

The plugin `pdfview` can convert and render PDF files as text in the terminal.

It has 2 methods to convert PDF to text. Please go through the script for the details.

## Detached text

1. Set up a script (say `ewrap`) to open the editor in a new `tmux` split-pane or a new `xfce4-terminal` tab/window (you may want to change the terminal and the editor in the sample snippet below):
    ```sh
    #!/usr/bin/env sh

    if [ -n "$TMUX" ] ; then
        # tmux session running
        tmux split-window -h "vim \"$*\""
    else
        # Remove option --tab for new window
        xfce4-terminal --tab -e "vim \"$*\""
    fi
    ```
2. Make `ewrap` executable and drop it somewhere in your `$PATH`.

3. Set `$VISUAL` (or `$EDITOR` if you don't have `$VISUAL`) to `ewrap`:
    ```sh
    export VISUAL=ewrap
    ```
4. Start `nnn` with the program option `-e`.

Notes:

1. **IMPORTANT:** Use the program option `-E` with detached text editing enabled. `nnn` internal operations which need to wait for the editor (like batch rename, copy/move as) wouldn't work as usual because the control returns to `nnn` after the terminal emulator is spawned. To avoid this, set `$VISUAL` as above and `$EDITOR` to a CLI editor (like `vim`). The program option forces `$EDITOR` to be used for internal operations (overriding `$VISUAL` which takes precedence otherwise).
2. If you are already using `nuke` as opener modify it to use `ewrap` for text files. You can also enhance `ewrap` (re-use code from `nuke`) to handle text files by file type and use the right program (e.g. w3m for html, man for man pages). That way you don't have to change the opener.
3. If you are using a tiling window manager, the new terminal window with the editor would open beside your current window. In case of traditional window managers, the new window will be placed as per the window manager's placement configuration e.g. smart or centered on XFCE4.

Another options is to combine and use `nnn` with a multiplexer like `dvtm`:

![](https://i.imgur.com/gLCuaqX.png)

## Run commands

There are several ways to run commands from `nnn`:

1. Launch a shell within the current directory. This is your regular shell.
2. Use the prompt key to show the prompt and enter your command. The commands are invoked using the `$SHELL` so you can use commands, aliases (in `~/.zshenv` for zsh), environment variables, pipes, redirections.
3. You can also assign keys to arbitrary non-background cli commands (non-shell-interpreted) you use frequently and invoke like plugins. ([instructions](https://github.com/jarun/nnn/tree/master/plugins#running-commands-as-plugin)).

#### Copy command from spawned shell to prompt

The prompt (non-readline `nnn`-internal one) can remember the last executed command. Sometimes it may be desirable copy a command from shell history to the prompt. Keybinds can be configured to copy a command from bash/zsh prompt to the system clipboard. You can use these at the subshell prompt and paste the command at the prompt with <kbd>Ctrl-Shift-V</kbd>.

```bash
# bash: add in ~/.bashrc
# copy current line to clipboard with ^]

if [[ -n $DISPLAY ]]; then
    copy_line_to_x_clipboard () {
        printf %s "$READLINE_LINE" | xsel -ib
    }
    bind -x '"\C-]": copy_line_to_x_clipboard'
fi
```

```zsh
# zsh: add in ~/.zshrc
# copy current line to clipboard with ^U

if [[ -n $DISPLAY ]]; then                                                                                    
    x-kill-whole-line () {                                                                                    
      zle kill-whole-line                                                                                     
      print -rn -- "$CUTBUFFER" | xsel -ib                                                                    
    }                                                                                                         
    zle -N x-kill-whole-line                                                                                  
    bindkey '\C-u' x-kill-whole-line                                                                          
fi 
```

#### Executing a command for each file in selection

While in the prompt you are able to execute a command with each item from the selection as its arguments. Etiher one by one or all at once.

To execute a command on a per file basis place `%j` where the file path should be placed. The following example searches for a string in each file.

```sh
printf "Searching for string in %s\n" "%j"; grep "string" "%j"
```

To execute a command with the entire selection as arguments place `%J` where the file paths should be placed. The following example updates a tar archive with the entire selection.

```sh
tar uvf archive.tar %J
```

There are some limitations when using `%j` and `%J`:
* You can use multiple `%j` inside a single command. 
* You can only use one `%J` inside a single command. If multiple `%J` are used only the last one will be replaced with the selection.
* You can only use either `%j` or `%J` inside a single command. If both are encountered the prompt will close. No command will be executed.
* When using `%J` `nnn` won't quote the file paths from selection. Quoting `%J` will just place quotes around the entire selection, it won't quote each item individually.

#### Shell depth indicator

If you use `!` to spawn a shell in the current directory and your shell is bash or zsh, it could be nice to add: 

```sh
[ -n "$NNNLVL" ] && PS1="N$NNNLVL $PS1"
```

To your shell's rc. This will have your prompt indicate that you are within a shell that will return you to `nnn` when you are done.

This together with [cd on quit](#configure-cd-on-quit) becomes a powerful combination. In addition, the quitcd scripts check `$NNNLVL` to guard against nesting.

## Launch applications

GUI applications can be launched using a drop-down menu using plugin [`launch`](https://github.com/jarun/nnn/blob/master/plugins/launch). `nnn` picks it up from the plugin location. If `launch` is not found, `nnn` shows a regular prompt for the application executable name.

To configure `launch` as an independent app launcher add a keybind to open launch in a terminal e.g.,

    xfce4-terminal -e "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/plugins/launch

GUI applications can also be launched from the prompt. Use `&` to launch in background so `nnn` isn't blocked.

Note:

- You can also launch an instance of your favorite terminal in the current directory (_**open terminal here...**_) this way.

## Open as root

If you are a sudoer, open a new instance of `nnn` from the built-in prompt with `sudo nnn`.

You can also have a short and sweet (but powerful) alias (which also works at the `nnn` prompt):

```sh
alias N='sudo -E nnn -dH'
```

## File picker

To use `nnn` as a file picker and redirect the output to other programs, use [`picker`](https://github.com/jarun/nnn/blob/master/plugins/picker).

Ways to pick files:

- to pick a single file and quit, hover on it and press <kbd>Enter</kbd>
- to pick selection and quit, select file(s) and press <kbd>Enter</kbd> or <kbd>q</kbd>

Notes:

1. pressing <kbd>Enter</kbd> on a directory enters it; when trying to pick a directory, e.g. to pipe to `cd`, use single file selection
2. to discard selection and quit, press <kbd>^G</kbd>

Example picker mode use cases:

```sh
// list some files
ls -l $(nnn -p -)
-rw-rw-r-- 1 vaio vaio 14722 Jul 10 07:24 /home/vaio/GitHub/nnn/CHANGELOG
-rw-rw-r-- 1 vaio vaio  1472 Jul  7 21:49 /home/vaio/GitHub/nnn/LICENSE
-rw-rw-r-- 1 vaio vaio  1697 Jul 10 07:24 /home/vaio/GitHub/nnn/Makefile
```

```sh
// Attach some files and send a mail
neomutt -a $(nnn -p -) ...
```

```sh
// append some files to MOC playlist
mocp -a $(nnn -p -)
```

## Remote mounts

`nnn` integrates with SSHFS and rclone to support remote mounts. The mount points (for remotes as well as archives) are created within:

    ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/mounts

Upon successful unmount, the mount points are removed.

#### SSHFS

Example primary setup: [connect to SSH sever from desktop](https://gist.github.com/jarun/660fd1d5e79e1a4038de8ba5f2e1a513).

To connect to and mount remote shares using SSHFS, `nnn` requires the ssh configuration file `~/.ssh/config` to have the host entries. sshfs reads this file.

Example host entry for a Termux environment on Android device:

```
Host *
    ServerAliveInterval 300
    ServerAliveCountMax 2

Host phone
    HostName 192.168.43.1
    User u0_a117
    Port 8022
    Compression no
    Ciphers chacha20-poly1305@openssh.com
    ProxyJump jumphost
```

Host `phone` will be mounted at `${XDG_CONFIG_HOME:-$HOME/.config}/nnn/mounts/phone`.

If you need to pass options to the `sshfs` command, you can do so:

```sh
export NNN_SSHFS='sshfs -o reconnect,idmap=user,cache_timeout=3600'
```

Options must be preceded by `sshfs` and comma-separated without any space between them.

#### rclone

The remote needs to be [configured and authenticated](https://rclone.org/docs/) beforehand (one-time activity). The name used to configure is all `nnn` needs to connect and mount (as well as unmount) the remote service locally.

Like SSHFS, if you need to pass options, use the dedicated environment variable:

```sh
export NNN_RCLONE='rclone mount --read-only --no-checksum'
```

A maximum of 5 flags can be passed.

Tip: To list all the remotes in the rclone config file: `rclone listremotes`

#### Unmount remotes

The unmount option (which also unmounts mounted archives BTW) works in 2 ways:

1. hover on the mount point, press <kbd>u</kbd> (this works for both remotes and archives)
2. if the current entry is not a mount point, `nnn` prompts for the remote host name

Notes:

1. `nnn` opens the mount point in a smart context after successful mounts.
2. More information on [SSHFS](https://wiki.archlinux.org/index.php/SSHFS).

## Synced quick notes
Open your note file OR directory (if your editor supports opening a dir like `vim`) in your favourite editor like a plugin (see plugin docs for more info):

```sh
export NNN_PLUG=n:-!vim /home/vaio/Dropbox/Public/Docs/Notes/note*
```

To keep the file synced across systems you may want to specify a file synced by a cloud storage service or stored in a network share.

## Drag and drop

Use the plugin `dragdrop`.

## Duplicate file

To duplicate the current entry:

- press <kbd>^R</kbd>
- keep the name unchanged in the prompt and press <kbd>Enter</kbd>
- in the next prompt ("copy name"), provide the preferred name (and optionally the path to the duplicate file) for the duplicate and press <kbd>Enter</kbd>

Note:

- To cancel the rename or duplicate operations, press <kdb>Enter</kbd> in both prompts without changing the file name.

## Create batch links

To create symbolic or hard links in batch:

- select the file(s) you want to link
- go to the target directory
- press <kbd>n</kbd>
- press `s` for symbolic link or `h` for hard link
- enter the link prefix (or `@` for no prefix)

The reasons only prefix is allowed (and not full name):

- avoid prompting for link names one by one for a selection
- having the same prefix groups the newly created links together

## Hidden files on top

To show all files starting with dot (`.`, hidden files on Linux):

```sh
export LC_COLLATE="C"
```

Further [reading](https://unix.stackexchange.com/questions/288333/how-can-i-make-ls-show-dotfiles-first-while-staying-case-insensitive).

## Disable bold fonts

Most modern terminal emulators have the option to disable bold fonts.