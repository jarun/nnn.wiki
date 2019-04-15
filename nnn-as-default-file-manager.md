`nnn` can be setup as your default file manager. The following procedure is tested on the XFCE4 desktop.

#### Create a script name `nwrap` with the necessary exports:

```
$ cat /usr/local/bin/nwrap
#! /bin/sh

export NNN_USE_EDITOR=1
export NNN_BMS="D:~/Downloads;v:~/Videos;s:~/Downloads/packages/user-scripts/"
export NNN_CONTEXT_COLORS="5236"
export NNN_IDLE_TIMEOUT=900
export NNN_SCRIPT_DIR=/home/vaio/Downloads/packages/user-scripts
export NNN_PLAIN_FILTER=1
export NNN_NOTE='/home/vaio/.note'
export NNN_OPS_PROG=1
alias ncp="cat ~/.nnncp | tr '\0' '\n'"

# Start nnn with your preferred options
nnn -isl
```

Drop `nwrap` in your `PATH`.

#### Create a script `nnnfm` to invoke `nwrap` in xfce4-terminal

```
$ cat /usr/local/bin/nnnfm
#! /bin/sh

xfce4-terminal -e nwrap
```

Drop `nnnfm` in your `PATH`.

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