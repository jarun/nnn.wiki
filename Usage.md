<img align="left" src="https://github.com/jarun/nnn/blob/master/misc/logo/logo-128x128.png">

Welcome to the `nnn` Wiki! It's editable. Feel free to add to the knowledge base.

`nnn` (or `n³`) is a recursive acronym from _Nnn's Not Noice!_

Looking for a list of features or quickstart guide? Visit the [project home](https://github.com/jarun/nnn).

## Installation

**TL;DR:** Can't install packages? Get the statically linked binary from the [latest release](https://github.com/jarun/nnn/releases/latest).

#### Library dependencies

A curses library with wide char support (e.g. ncursesw), libc and libreadline (optional).

#### Utility dependencies

| Dependency | Install? | Operation |
| --- | --- | --- |
| xdg-open (Linux), open(1) (macOS), cygstart (Cygwin), open (Haiku) | base | desktop opener |
| file, coreutils (cp, mv, rm), xargs | base | file type, copy, (re)move |
| tar, (un)zip [atool/bsdtar for more formats] | base | create, list, extract bzip2, (g)zip, tar |
| archivemount, fusermount(3)/umount (macOS) | optional | (un)mount archives |
| sshfs, [rclone](https://rclone.org/), fusermount(3)/umount (macOS) | optional | (un)mount remotes |
| trash-cli | optional | trash files (default: rm) |
| vlock (Linux), bashlock (macOS), lock(1) (BSD), peaclock (Haiku), `$NNN_LOCKER` | optional | lock terminal |
| advcpmv (Linux) ([integration](https://github.com/jarun/nnn/wiki/Advanced-use-cases#cp-mv-progress)) | optional | copy, move progress |
| fortune | optional | random quotes in help |
| `$VISUAL` (else `$EDITOR`), `$PAGER`, `$SHELL` | optional | fallback vi, less, sh |

#### From a package manager

Install `nnn` from your package manager. If the version available is dated try an alternative installation method.

<details><summary>Packaging status (expand)
<sub>
      <a href="https://repology.org/metapackage/nnn/versions">
        <img src="https://repology.org/badge/tiny-repos/nnn.svg" alt="Packaging status">
      </a>
    </sub>
</summary>
<p>
<br>
<a href="https://repology.org/project/nnn/versions"><img src="https://repology.org/badge/vertical-allrepos/nnn.svg" alt="Packaging status"></a>
</p>
Unlisted packagers:
<p>
<br>
● CentOS (<code>yum --enablerepo=epel install nnn</code>)<br>
● <a href="https://notabug.org/milislinux/milis/src/master/talimatname/genel/n/nnn/talimat">Milis Linux</a> (<code>mps kur nnn</code>)<br>
● <a href="https://www.nutyx.org/en/?type=pkg&branch=rolling&arch=x86_64&searchpkg=nnn">NuTyX</a> (<code>cards install nnn</code>)<br>
● <a href="http://codex.sourcemage.org/test/shell-term-fm/nnn/">Source Mage</a> (<code>cast nnn</code>)<br>
</p>
</details>

#### Release packages

Packages for Arch Linux, CentOS, Debian, Fedora, Ubuntu and a static binary are generated with the [latest release](https://github.com/jarun/nnn/releases/latest).

#### From source

Download the [latest release](https://github.com/jarun/nnn/releases/latest) or clone this repository (*risky*), install deps and compile. On Ubuntu 18.04:

```sh
sudo apt-get install pkg-config libncursesw5-dev libreadline-dev
sudo make strip install
```

`PREFIX` is supported, in case you want to install to a different location.

See the [developer guides](https://github.com/jarun/nnn/wiki/Developer-guides) for source verification, compilation notes on the Pi, Cygwin and other tips.

#### Shell completion

Completion scripts for Bash, Fish and Zsh are [available](misc/auto-completion). Refer to your shell's manual for installation instructions.

## Configuration

There is no config file. Associated files are at

    ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/

`nnn` supports a few optional (set if you need) environment variables.

| Example `export` | Description |
| --- | --- |
| `NNN_OPTS="cEnrx"` | binary options to `nnn` |
| `NNN_OPENER="/path/to/custom/opener"` | custom opener (see plugin `nuke`) |
| `NNN_BMS='d:~/Documents;D:~/Docs archive/'` <sup>1</sup> | key-bookmark pairs |
| `NNN_PLUG='o:fzopen;m:nmount;x:_chmod +x $nnn'` <sup>1</sup> | key-plugin (or cmd) pairs |
| `NNN_COLORS='1234'` <sup>3</sup> | context colors [default: '4444' (blue)] |
| `NNN_ARCHIVE="\\.(7z\|bz2\|gz\|tar\|tgz\|zip)$"` <sup>2</sup> | archives [default: bzip2, (g)zip, tar]
| `NNN_SSHFS='sshfs -o reconnect,idmap=user'` <sup>3</sup> | custom SSHFS cmd |
| `NNN_RCLONE='rclone mount --read-only'` <sup>3</sup> | custom rclone cmd |
| `NNN_TRASH=1` | use desktop Trash [default: delete] |
| `NNN_LOCKER='saidar -c'` | terminal locker |
| `NNN_MCLICK='^R'` <sup>4</sup> | key emulated by middle mouse click |
| `NNN_SEL=/tmp/.sel` | custom selection file |
| `NO_COLOR=1` <sup>5</sup> | disable ANSI color output |

1. Key-bookmark and key-plugin pairs are listed in the help and config screen (key <kbd>?</kbd>).
2. With `atool` or `bsdtar` installed you can have:

       export NNN_ARCHIVE="\\.(7z|a|ace|alz|arc|arj|bz|bz2|cab|cpio|deb|gz|jar|lha|lz|lzh|lzma|lzo|rar|rpm|rz|t7z|tar|tbz|tbz2|tgz|tlz|txz|tZ|tzo|war|xpi|xz|Z|zip)$"

3. `nnn` v2.9 and below have `NNN_CONTEXT_COLORS`, `NNN_SSHFS_OPTS` and `NNN_RCLONE_OPTS`.
4. Only the first character is considered if _not_ a `Ctrl-key` combo.
5. Overridden by `NNN_COLORS`.

## Program options

```
usage: nnn [OPTIONS] [PATH]

The missing terminal file manager for X.

positional args:
  PATH   start dir [default: .]

optional args:
 -A      no dir auto-select
 -b key  open bookmark key
 -c      cli-only opener (overrides -e)
 -d      detail mode
 -e      text in $VISUAL/$EDITOR/vi
 -E      use EDITOR for undetached edits
 -f      use readline history file
 -F      show fortune
 -g      regex filters [default: string]
 -H      show hidden files
 -K      detect key collision
 -n      type-to-nav mode
 -o      open files only on Enter
 -p file selection file [stdout if '-']
 -Q      no quit confirmation
 -r      use advcpmv patched cp, mv
 -R      no rollover at edges
 -s name load session by name
 -S      persistent session
 -t secs timeout to lock
 -T key  sort order [a/d/e/r/s/t/v]
 -V      show version
 -x      notis, sel to system clipboard
 -h      show help
```

## Keyboard, mouse

The list below is from the **dev branch**. Press <kbd>?</kbd> in `nnn` to see the keybinds in your installed version.

```
 NAVIGATION
         Up k  Up                PgUp ^U  Scroll up
         Dn j  Down              PgDn ^D  Scroll down
         Lt h  Parent            ~ ` @ -  HOME, /, start, last
     Ret Rt l  Open                    '  First file/match
         g ^A  Top                  . F5  Toggle hidden
         G ^E  End                     0  Lock terminal
         b ^/  Bookmark key            ,  Pin CWD
          1-4  Context 1-4       (Sh)Tab  Cycle context
            /  Filter                 ^N  Toggle type-to-nav
          Esc  Exit prompt            ^L  Redraw/clear prompt
            ?  Help, conf              +  Toggle auto-advance
            q  Quit context           ^G  QuitCD
           ^Q  Quit                    Q  Quit with err
 FILES
         o ^O  Open with...            n  Create new/link
         f ^F  File details            d  Detail mode toggle
           ^R  Rename/dup              r  Batch rename
            z  Archive                 e  Edit in EDITOR
     Space ^J  (Un)select           m ^K  Mark range/clear
         p ^P  Copy sel here           a  Select all
         v ^V  Move sel here        w ^W  Copy/move sel as
         x ^X  Delete                  E  Edit sel
            *  Toggle exe              >  Export list
 MISC
         ; ^S  Select plugin           =  Launch app
         ! ^]  Shell                   ]  Cmd prompt
            c  Connect remote          u  Unmount
         t ^T  Sort toggles            s  Manage session
            T  Set time type
```

Notes:

1. Help & settings, file details and archive listing are shown in the `$PAGER`.
2. To change shortcuts modify key bindings in `nnn.h` and compile. Option `-K` detects collisions.

#### Graphical map

[![nnn QWERTY map](http://vgx.fr/nnn-cheatsheet.png)](https://camo.githubusercontent.com/4e48642e051960d7e05b8eb44a3dd355c2e3d28f/687474703a2f2f7667782e66722f6e6e6e2d636865617473686565742e706e67)

([![CC BY-SA](https://i.creativecommons.org/l/by-sa/3.0/80x15.png)](https://creativecommons.org/licenses/by-sa/3.0/)
Léo Villeveygoux, based on [Qwerty.svg](https://commons.wikimedia.org/wiki/File:Qwerty.svg))

[SVG version](http://vgx.fr/nnn-cheatsheet.svg)

#### Mouse

| Mouse click | Function |
|---| --- |
| Left single on context number | Visit context |
| Left single on current path | Visit parent |
| Left single/double on last 2 rows | Toggle type-to-nav |
| Left single | Select context or entry |
| Left double | Select context or open entry |
| Right single | Add entry to selection |
| Middle single | User configured |

#### Broken control keybind

Some control keybinds may not work if they are mapped by `stty`. To confirm, run `stty -a` and look for keybind conflicts. Some common ones are: `^Q` (start), `^S` (stop), `^V` (lnext).

To remove the `stty` mapping:

```
stty start undef
stty stop undef
stty lnext undef
```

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
| `[(s):(n/*)]` | selection mode on:selected count/range selection on |
| `M` | modification time sorted |
| `A` | access time sorted |
| `C` | change time sorted |
| `S` | size sorted |
| `E` | file extension sorted |
| `V` | version sorted |
| `R` | reverse sorted |
| `du` | disk usage |
| `au` | apparent disk usage |

## File size

The minimum file size unit is byte (B). The rest are K, M, G, T, P, E, Z, Y (powers of 1024), same as the default units in `ls`.

## Help

```sh
nnn -h
man nnn
```

To lookup keyboard shortcuts at runtime, press <kbd>?</kbd>.

    user1: How it compares to Midnight Commander ?
    user2: It works in daylight too.
             - from a reddit conversation