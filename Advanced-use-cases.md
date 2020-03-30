## Custom keybinds

The keybinds are defined in the `bindings` structure in `nnn.h`. Users can modify these to set their preferred shortcuts. After modifying, `nnn` needs to be compiled ([instructions](https://github.com/jarun/nnn#from-source)).

While it's easy to compile because of few library dependencies, customizing shortcuts can be tricky because of the number of features. To make the process simpler, `nnn` has an option to detect key collisions. After changing the keys, compile `nnn` and run:

    nnn -K

**Note:** There's one alternative keybind with the CONTROL (`^`) modifier for many operations. Those are for users who prefer to run `nnn` in the _navigate-as-you-type_ mode.

## CLI-only opener

If you have a custom opener (like [`nuke`](https://github.com/jarun/nnn/blob/master/plugins/nuke)) that invokes only CLI utilities, you can indicate the same to `nnn`:

    export NNN_OPENER=/absolute/path/to/nuke
    # Otherwise, if nuke is in $PATH
    # export NNN_OPENER=nuke
    nnn -c

## Set as default FM

It's possible to configure `nnn` as your default file manager and set a keybind to launch it. The procedure is tested on the XFCE4 desktop.

#### Create a script `nwrap` with the necessary exports

```
$ cat /usr/local/bin/nwrap
#!/bin/sh

# If you use pywal, you need to restore the scheme here
# (cat ~/.cache/wal/sequences &)

export NNN_BMS="D:~/Downloads;v:~/Videos"
export NNN_CONTEXT_COLORS="5236"
alias nsel="cat ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection | tr '\0' '\n'"

# To use a CLI opener, specify the `-c` option to `nnn`
# export NNN_OPENER="${XDG_CONFIG_HOME:-$HOME/.config}/nnn/plugins/nuke"

# Unmask ^Q (if required, see `stty -a`) to Quit nnn
stty start undef
stty stop undef

# Start nnn with your preferred options
nnn -n "$@"
```

Make the script executable with `chmod +x nwrap` and drop `nwrap` in your `PATH`.

#### Create a script `nnnfm` to invoke `nwrap` in xfce4-terminal

```
$ cat /usr/local/bin/nnnfm
#!/bin/sh

xfce4-terminal -e "nwrap \"$*\""
```

Make the script executable and drop `nnnfm` in your `PATH`.

You can now optionally **_set a keybind to launch_** `nnnfm` from your DE settings.

#### Create the nnn.desktop file

```
$ cat /usr/share/applications/nnn.desktop
[Desktop Entry]
Type=Application
Name=nnn
Comment=Launches the nnn file manager
Icon=utilities-terminal
Terminal=true
Exec=nnnfm
Categories=ConsoleOnly;System;FileTools;FileManager
MimeType=inode/directory;
```

Now got to the preferred applications menu from Settings (or run `exo-preferred-applications -c`) and select `nnnfm` as your default file manager.

#### GNOME-specific nnn.desktop file

GNOME users can launch `nnn` using `gnome-terminal`. Sample `nnn.desktop` file:

```
$ cat /usr/share/applications/nnn.desktop
[Desktop Entry]
Name=NNN for gnome
GenericName=NNN
Comment=Supercute cli
Keywords=shell;prompt;command;commandline;cmd;nnn;
Exec=gnome-terminal --class "NNN" -- bash -ilc nnn
Icon=org.gnome.Terminal
Type=Application
Categories=GNOME;GTK;System;TerminalEmulator;
StartupNotify=true
X-GNOME-SingleWindow=false
OnlyShowIn=GNOME;Unity;
StartupWMClass=NNN
```

Details:
1. `--class "NNN"` used to group all nnn instances together and `StartupWMClass=NNN` to tell launcher which windows should be associated with this icon
2. `bash -ilc nnn` used to force bash to read `~/.profile`, `~/.bashrc` and so on, so all your env vars and functions work in nnn too. Same applies to xfce variant - just use `Exec=xfce4-terminal -e 'bash -ilc nnn'`
3. placing `nnn.desktop` in `$HOME/.local/share/applications` allows you to create launcher icon in case you haven't access to sudo (and let it survive during system reinstall)

#### On a Tiling Window Manager

If you are using a Tiling Window Manager like `i3wm`, `bspwm` or `awesomewm` you can launch `nnn` with a keyboard shortcut.

1. Create a `nwrap` script.
2. Drop the script in your `PATH`.
3. On the keyboard shortcuts section of your WM config file, you need to add a shortcut to launch `nwrap`. Here's is an example for `sxhkd`, you need to change `xfce4-terminal` to the terminal you want to use:

```
## File Manager
super + n
       xfce4-terminal -e "nwrap $*"
```

## cp mv progress

**Note:** BSD and macOS users can press <kbd>^T</kbd> to check the progress.

[advcpmv](https://github.com/jarun/advcpmv) is used to show cp and mv progress on Linux.

To enable the feature, copy the avdcpmv-patched binaries in your PATH. Note that it's important to rename the binaries as `cpg` and `mvg`.

    sudo cp src/cp /usr/local/bin/cpg
    sudo cp src/mv /usr/local/bin/mvg

Use the relevant program option to show the progress of the operations.

## Control active dir

You can control `nnn`'s active directory from a plugin. Find the instructions [here](https://github.com/jarun/nnn/tree/master/plugins#controlling-nnns-active-directory).

## Termux tips

#### Copy to clipboard

- Install the [Termux:API](https://play.google.com/store/apps/details?id=com.termux.api) app from Google Play
- On Android 7 you have to "protect" Termux:API by going into the settings / protected apps menu otherwise calls to the API like termux-battery-status will hang forever
- Install the `termux-api` package

      pkg in termux-api
- Edit (for Termux) and save the [copier script](https://github.com/jarun/nnn/blob/master/misc/clipboard-copier/copier).
- Make the script executable:

      chmod +x /path/to/copier
- export `NNN_COPIER`:

      export NNN_COPIER="/path/to/copier"

#### Access internal and external storage

Official [instructions](https://wiki.termux.com/wiki/Internal_and_external_storage).

## Pager as opener

**Note: This is severe abuse of your pager, but it makes your life richer.**

It would be convenient to have your pager choose how to view non-text files.

You could make your own customized pager handler or you could start by downloading: 

`$ curl -O https://github.com/0xACE/lesspipe/raw/personal/lesspipe.sh`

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
    mediainfo - support for some metadata for media files
    viu - support for some image file
    imagemagick - support for some image file
    p7zip - support for 7za files
    perl 
    rpmextract - support for rpm files
    unrar - support for rar files
    unrtf - support for rtf file
    unzip - support for zip files
    source-highlight - support syntax highlighting

In the future that `lesspipe.sh` link might change to using `atool` rather than these separate archive handlers.

## Working with lftp

Broadly speaking, any terminal utility can be integrated with `nnn` easily. For remote file transfers, `lftp` is the preferred tool. Let's discuss how the workflow can be simplified with `nnn`'s capabilities and `lftp` combined together.

#### automation using an lftp script

Use the `open with` key and type `lftp -f` to connect and transfer files to/from a remote system using a lftp script file. Note that you need to press <kbd>c</kbd> at the `press 'c' for cli mode` prompt.

Sample file:

```
# lftp script_file to transfer files to/from a server
# server has sshd service running and support scp

# open connection
open -u user,password -p port sftp://server_ip_address

# list files on server
ls

# create a directory
mkdir uploads

# upload some files to the directory uploads
put -O uploads file1 file2

# download some files to the current directory
pget -O downloads file3 file4
```

#### connect to server and and copy selection manually

We will use a generic lftp setup example using lftp aliases which you can follow to connect to a SSH server and transfer your `nnn` selection to it.

1. Create an alias for this server in `~/.lftprc`:

       alias mob open -u username,password sftp://server_ip_address:port

2. Create aliases in `~/.lftprc` to transfer files:

       # get nnn selection and write the `put` command in a file
       alias lst "!cat ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection | xargs -0 -I fname echo "put" \'fname\' > files.lftp"

       # upload the files to the directory uploads
       alias mv "source files.lftp; !rm files.lftp"

3. Use the `command prompt` key and type `lftp` to connect to this server.

4. Use the aliases to get the selection list and transfer the files. Sample operation:

       lftp :~> mob
       lftp :~> lst
       lftp :~> mv
       lftp :~> bye

#### more help at lftp prompt

list of supported commands:

    lftp :~> ?

help on a particular command:

    lftp :~> help put