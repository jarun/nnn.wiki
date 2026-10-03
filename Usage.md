## Dependencies

A curses library with wide char support (e.g. ncursesw), libc and libreadline (optional).

| Utility deps | Install? | Operation |
| --- | --- | --- |
| xdg-open (Linux)/open(1) (macOS)/cygstart (Cygwin)/open (Haiku) | base | default opener |
| file, coreutils (cp, mv, rm), xargs, sed | base | file type, copy, (re)move |
| GNU sed (non-Linux) | required | copy, (re)move |
| tar, (un)zip [bsdtar/atool/(un)rar for more formats] | base | manage archives |
| archivemount, fusermount(3)/umount (macOS) | optional | (un)mount archives |
| sshfs/[rclone](https://rclone.org/), fusermount(3)/umount (macOS) | optional | (un)mount remotes |
| gio trash/trash-cli | optional | trash [default: `rm -rf`] |
| vlock (Linux)/bashlock (macOS)/lock(1) (BSD)/peaclock (Haiku) | optional | lock terminal |
| advcpmv (Linux) ([integration](https://github.com/jarun/nnn/wiki/Advanced-use-cases#cp-mv-progress)) | optional | copy, move progress |
| `$VISUAL`/`$EDITOR`, `$PAGER`, `$SHELL` | optional | fallback vi, less, sh |

## Installation

_**TL;DR:** Can't install packages? Get the statically linked binary from the [latest release](https://github.com/jarun/nnn/releases/latest)._

#### Release packages

Officially maintained RPM distribution + an Arch package is available in [Openbuildservice](https://software.opensuse.org//download.html?project=home%3Astig124%3Annn&package=nnn)  
Packages for Debian and Ubuntu and a static binary are generated with the [latest release](https://github.com/jarun/nnn/releases/latest).

#### From a package manager

<details><summary>Packaging status (<i><b>expand</b></i>)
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
● iSH (<code>apk add nnn</code>)<br>
● <a href="https://notabug.org/milislinux/milis/src/master/talimatname/genel/n/nnn/talimat">Milis Linux</a> (<code>mps kur nnn</code>)<br>
● <a href="https://www.nutyx.org/en/?type=pkg&branch=rolling&arch=x86_64&searchpkg=nnn">NuTyX</a> (<code>cards install nnn</code>)<br>
● <a href="https://openrepos.net/content/kabouik/nnn">Sailfish OS</a> (<code>devel-su zypper install nnn</code>)<br>
● <a href="http://codex.sourcemage.org/test/shell-term-fm/nnn/">Source Mage</a> (<code>cast nnn</code>)<br>
</p>
</details>

#### From source

Download the [latest release](https://github.com/jarun/nnn/releases/latest) or clone this repo (*risky*), install deps and compile. On Ubuntu 18.04:

```sh
sudo apt-get install pkg-config libncursesw5-dev libreadline-dev
sudo make strip install
```

`PREFIX` is supported, in case you want to install to a different location.

See the [developer guides](https://github.com/jarun/nnn/wiki/Developer-guides) for source verification, platform-specific notes and other tips.

#### Shell completion

Completion scripts for Bash, Fish and Zsh are [available](https://github.com/jarun/nnn/tree/master/misc/auto-completion). Refer to your shell's manual to install.

#### Plugins

Visit the [plugins](https://github.com/jarun/nnn/tree/master/plugins) page.

## Configuration

<p align="center"><a href="https://i.imgur.com/1dihy8O.png"><img src="https://i.imgur.com/1dihy8O.png" /></a></p>
<p align="center"><i>The new colorscheme (config NNN_FCOLORS) - a feast for your eyes!</i></p>

There is no config file. Associated files are at

    ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/

Use plugin `nbak` to backup configuration.

`nnn` supports a few optional (set if you need) environment variables.

| Example `export` | Description |
| --- | --- |
| `NNN_OPTS="cEnrx"` (`"cEnrx -T t"`/`"-HdT t"`) | options to `nnn`, overridden by cmdline options |
| `NNN_OPENER="/path/to/custom/opener"` | custom opener (see plugin `nuke`) |
| `NNN_BMS="d:$HOME/Documents;D:$HOME/Docs archive/"` <sup>1</sup> | key-bookmark pairs |
| `NNN_PLUG='o:fzopen;m:nmount;x:!chmod +x $nnn'` <sup>1</sup> | key-plugin (or cmd) pairs |
| `NNN_ORDER='t:/home/user/Downloads;S:/usr/bin'` <sup>2</sup> | directory-specific ordering |
| `NNN_ARCHIVE="\\.(7z\|bz2\|gz\|tar\|tgz\|zip)$"` <sup>3</sup> | archives [default: bzip2, (g)zip, tar] |
| `NNN_ARCHMNT='fuse-archive'` | archive mounter [default: archivemount] |
| `NNN_COLORS='1234'` (`'#0a1b2c3d'`/`'#0a1b2c3d;1234'`) <sup>4</sup> <sup>6</sup>| context colors [default: '4444'] |
| `NNN_FCOLORS='c1e2272e006033f7c6d6abc4'` <sup>5</sup> | file-specific colors |
| `NNN_SSHFS='sshfs -o reconnect,idmap=user'` <sup>6</sup> | custom SSHFS cmd |
| `NNN_RCLONE='rclone mount --read-only'` <sup>6</sup> | custom rclone cmd |
| `NNN_TRASH=cmd` <sup>10</sup> | custom command to trash files  [default: `rm -rf`] |
| `NNN_SEL='/tmp/.sel'` | custom selection file |
| `NNN_FIFO='/tmp/nnn.fifo'` <sup>7</sup> | FIFO to write hovered file path to |
| `NNN_LOCKER='saidar -c'` | terminal locker |
| `NNN_TMPFILE='/tmp/.lastd'` | always _cd on quit_ |
| `NNN_HELP='pwy paris'` | run cmd, show o/p on help page |
| `NNN_MCLICK='^R'` (/`'m'`) <sup>8</sup> | key emulated by middle mouse click |
| `NO_COLOR=1` <sup>9</sup> | disable ANSI color output |

1. Key-bookmark and key-plugin pairs are listed in the help and config screen (key <kbd>?</kbd>).
2. Sort keys can be `a`/`d`/`e`/`r`/`s`/`t`/`v` (see program option `-T`). Capitalise to reverse (except `r`). Path must be absolute.

   Sorting options:

   - `a`  apparent disk usage, how large the file appears to be, can be bigger than actual disk usage in sparse files.
   - `d`  disk usage, amount of data taken on disk, a multiple of the block size.
   - `e`  extension of the file.
   - `r`  reverse the current order (not available with -T).
   - `s`  size of file, amount of data stored in the file.
   - `t`  time, this depends on the currently selected time type which can be changed using the T key. Options are:
      - `a`  access, last time the file was accessed.
      - `c`  change, last time the metadata of the file was changed (e.g. permissions).
      - `m`  modified, last time the content of the file was changed (default).
   - `v`  version, sorts by filename while treating digit characters numerically.  For example: j1.png, j02.png, j3.png.
   - `c`  clear, revert to filename order (not available with -T).
   - `^T`  cycle between filename/size/time order (not available with -T).

   Timestamps for entries created/modified within 5 minutes are shown in reverse.
3. With `atool` or `bsdtar` and `(un)rar` installed you can have:

       export NNN_ARCHIVE="\\.(7z|a|ace|alz|arc|arj|bz|bz2|cab|cpio|deb|gz|jar|lha|lz|lzh|lzma|lzo|rar|rpm|rz|t7z|tar|tbz|tbz2|tgz|tlz|txz|tZ|tzo|war|xpi|xz|Z|zip)$"

   `bsdtar` can extract, list and `archivemount` can mount ISO 9660 cdrom images (extn: iso).
4. Understands 8 color, xterm 256 color or both.

<p align="center"><img src="https://user-images.githubusercontent.com/1482942/93023823-46a6ba80-f5e1-11ea-9ea3-6a3c757704f4.png" /></p>
<p align="center"><i>Hexadecimal numbers representing xterm 256 colors, note that the width has to be 2, e.g. "5" becomes "05"</i></p>

   - 8 colors numbers: 0-black, 1-red, 2-green, 3-yellow, 4-blue (default), 5-magenta, 6-cyan, 7-white.
   - To specify xterm 256 color hex numbers, prefix with `#` (2 symbols per context e.g. 0b).
   - To specify both, export 256 color hex numbers followed by 8 color number as fallback, separated by `;`.
5. Specify file-specific colors in xterm 256 color hex numbers (2 hex symbols per color e.g. 0b).

   Order is strict, use `00` to omit/use default terminal color. Defaults:

   | Order | Hex | Color |
   | --- | --- | --- |
   | Block device | `c1` | DarkSeaGreen1 |
   | Char device | `e2` | Yellow1 |
   | Directory |  `27` | DeepSkyBlue1 |
   | Executable | `2e` | Green1 |
   | Regular | `00` | Normal |
   | Hard link | `60` | Plum4 |
   | Symbolic link | `33` | Cyan1 |
   | Missing OR file details | `f7` | Grey62 |
   | Orphaned symbolic link | `c6` | DeepPink1 |
   | FIFO | `d6` | Orange1 |
   | Socket | `ab` | MediumOrchid1 |
   | Unknown OR 0B regular/exe | `c4` | Red1 |

   - If the terminal supports xterm 256 colors or more, file-specific colors will be rendered.
   - To force the 8-color scheme use option `-C`.
   - If xterm 256 colors aren't supported, 8-color scheme will be used.
   - More [Themes](https://github.com/jarun/nnn/wiki/Themes).
6. `nnn` v2.9 and below have `NNN_CONTEXT_COLORS`, `NNN_SSHFS_OPTS` and `NNN_RCLONE_OPTS`.
7. If the FIFO file doesn't exist it will be created, but it will never be removed.
8. Only the first character is considered if _not_ a `Ctrl-key` combo.
9. Overridden by `NNN_COLORS`.
10. For example, to use macOS's native `trash` command, use
    `NNN_TRASH="trash"`. Command "1" and "2" are treated specially to use
    `trash-cli` and `gio trash` respectively for backwards compatibility
    purposes.

## Program options

```
usage: nnn [OPTIONS] [PATH]

The unorthodox terminal file manager.

positional args:
  PATH   start dir/file [default: .]

optional args:
 -a      auto NNN_FIFO
 -A      no dir auto-enter during filter
 -b key  open bookmark key (trumps -s/S)
 -B      use bsdtar for archives
 -c      cli-only NNN_OPENER (trumps -e)
 -C      8-color scheme
 -d      detail mode
 -D      dirs in context color
 -e      text in $VISUAL/$EDITOR/vi
 -E      internal edits in EDITOR
 -f      use readline history file
 -F val  fifo mode [0:preview 1:explore]
 -g      regex filters
 -H      show hidden files
 -i      show current file info
 -J      no auto-advance on selection
 -K      detect key collision
 -l val  set scroll lines
 -n      type-to-nav mode
 -N      use native prompt
 -o      open files only on Enter
 -p file selection file [-:stdout]
 -P key  run plugin key
 -Q      no quit confirmation
 -r      use advcpmv patched cp, mv
 -R      no rollover at edges
 -s name load session by name
 -S      persistent session
 -t secs timeout to lock
 -T key  sort order [a/d/e/r/s/t/v]
 -u      use selection (no prompt)
 -U      show user and group
 -V      show version
 -x      notis, selection sync, xterm title
 -z      in order fuzzy filters
 -0      use null separator in picker mode
 -h      show help
```

Notes:

1. `nnn` opens the current working directory if `PATH` is not specified.
2. If `PATH` is specified and it exists, `nnn` will open it.
3. If the `PATH` doesn't exist and ends with a **/**, `nnn` will attempt to create the directory tree and open it. Otherwise, `PATH` is considered a path to a regular file and `nnn` attempts to create the complete directory tree to the file, open the parent directory and prompt to create the new file in it with the base filename.
4. The keys for option `-T` are **a**pparent disk usage / **d**isk usage / **e**xtension / **r**everse / **s**ize / **t**ime / **v**ersion. Capitalize to reverse (except **r**).

## Keyboard, mouse

The list below is from **master**. Press <kbd>?</kbd> in `nnn` to see the keybinds in your installed version.

```
 NAVIGATION
         Up k  Up                PgUp ^U  Page up
         Dn j  Down              PgDn ^D  Page down
         Lt h  Parent            ~ ` @ -  ~, /, start, prev
     Ret Rt l  Open                    '  First file/match
         g ^A  Top                     J  Jump to entry/offset
         G ^E  End                    ^J  Toggle auto-advance on open
        B (,)  Book(mark)           b ^/  Select bookmark
          1-4  Context           (Sh)Tab  Cycle/new context
      2Esc ^Q  Quit                   ^y  Next young
           ^G  QuitCD                  Q  Pick/err, quit
    q Alt+Esc  Quit context           ^L  Refresh dir
 
 FILTER & PROMPT
            /  Filter                 ^N  Toggle type-to-nav
          Esc  Exit prompt            ^L  Toggle last filter
            .  Toggle hidden
 
 FILES
         o ^O  Open with...            n  Create new/link
         f ^F  File details            d  Detail mode toggle
           ^R  Rename/dup              r  Batch rename
            z  Archive                 e  Edit file
            *  Toggle exe              >  Export list
      Space +  (Un)select            m-m  Select range/clear
            a  Select all              A  Invert sel
         p ^P  Copy here            w ^W  Cp/mv sel as
         v ^V  Move here               E  Edit sel list
         x ^X  Delete or trash         S  Listed sel size
            X  Delete (rm -rf)       Esc  Send to FIFO
 
 MISC
        Alt ;  Select plugin           =  Launch app
         ! ^]  Shell                   ]  Cmd prompt
            c  Connect remote          u  Unmount remote/archive
         t ^T  Sort toggles            s  Manage session
            T  Set time type           0  Lock
           ^L  Redraw                  ?  Help, conf
```

Notes:

1. <kbd>Shift-TAB</kbd> attempts to create a new context, and reverse cycles when all contexts are active.
2. <kbd>B</kbd> adds a new bookmark in the `bookmarks` dir, <kbd>,</kbd> marks a location in-memory
3. At the filter prompt, <kbd>^L</kbd> toggles last filter and unfilter. If no last filter, exits filter mode and redraws.
4. <kbd>Q</kbd> quits with `EXIT_FAILURE` if no selection, else prints the selection to stdout and quits with `EXIT_SUCCESS`.
5. <kbd>S</kbd> shows the total size of non-filtered selected files listed in a directory. For directories, only the size of the directory is added by default. To add the size of the contents of a directory, switch to du mode.
6. Help & settings, file details and archive listing are shown in the `$PAGER`.
7. To change shortcuts modify key bindings in `nnn.h` and compile. Option `-K` detects collisions.
8. Repeat sort order key <kbd>^T</kbd> to apply sort by time, size and default in the same order.
9. There are keymap patches available for the Colemak keyboard layouts in [nnn's User Patch Framework](https://github.com/jarun/nnn/tree/master/patches).

#### Graphical map

[![nnn QWERTY map](http://vgx.fr/nnn-cheatsheet-v4.8.png)](https://camo.githubusercontent.com/20aad978d1f1a38360039d3dc4aadfa54fb29ec9bad196b0d219fd26c2d598e4/687474703a2f2f7667782e66722f6e6e6e2d636865617473686565742d76342e382e706e67)

([![CC BY-SA](https://i.creativecommons.org/l/by-sa/3.0/80x15.png)](https://creativecommons.org/licenses/by-sa/3.0/)
Léo Villeveygoux, based on [Qwerty.svg](https://commons.wikimedia.org/wiki/File:Qwerty.svg))

[SVG version](http://vgx.fr/nnn-cheatsheet-v4.8.svg)

#### Mouse

| Mouse click | Function |
|---| --- |
| Left single on context number | Visit context |
| Left single on current path | Visit parent |
| Left single/double on last 2 rows | Toggle type-to-nav |
| Left single | Select context or entry |
| Left double | Select context or open entry |
| Right single | Add entry to selection |
| Middle single | User configured with `NNN_MCLICK` |

#### Broken control keybind

Some control keybinds may not work if they are mapped by `stty`. To confirm, run `stty -a` and look for keybind conflicts. Some common ones are: `^Q` (start), `^S` (stop), `^V` (lnext).

To remove the `stty` mapping:

```
stty start undef
stty stop undef
stty lnext undef
```

## Symbols

#### File indicators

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

Note:

- All links (hard/sym) are dimmed.

#### Status bar symbols

| Symbol | Meaning |
|:---:| --- |
| `x/y` | current file num / total |
| `+`/`*`(`n`) | selection mode on/range selection on (buffered selected count) [reversed] |
| `H` | hidden files are listed |
| `M` | modification time sorted |
| `A` | access time sorted |
| `C` | change time sorted |
| `S` | size sorted |
| `E` | file extension sorted |
| `V` | version sorted |
| `R` | reverse sorted |
| `du` | disk usage |
| `au` | apparent disk usage |
| `->` | symbolic link target |
| `n-n` | num hard links - inode number |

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
