## Configuration

There is no config file. Associated files are stored under

    ${XDG_CONFIG_HOME:-$HOME/.config}/nnn/

`nnn` supports a few optional (set if you need) environment variables.

| Example `export` | Description |
| --- | --- |
| `NNN_OPENER="/path/to/custom/opener"` | custom opener (see plugin `nuke`) |
| `NNN_BMS='d:~/Documents;D:~/Docs archive/'` | key-bookmark pairs [max 10] |
| `NNN_PLUG='o:fzopen;m:nmount;x:_chmod +x $nnn'` | key-plugin (or cmd) pairs [max 15] |
| `NNN_USE_EDITOR=1` | text in `$VISUAL` (else `$EDITOR`, vi) |
| `NNN_CONTEXT_COLORS='1234'` | context colors [default: '4444' (blue)] |
| `NNN_SSHFS_OPTS='sshfs -o reconnect,idmap=user'` | custom SSHFS cmd |
| `NNN_RCLONE_OPTS='rclone mount --read-only'` | custom rclone cmd |
| `NNN_IDLE_TIMEOUT=300` | idle secs to lock term [default: off] |
| `NNN_TRASH=1` | use desktop Trash [default: delete] |

## Command-line options

```
usage: nnn [OPTIONS] [PATH]

The missing terminal file manager for X.

positional args:
  PATH   start dir [default: .]

optional args:
 -a      use access time
 -b key  open bookmark key
 -c      cli-only opener
 -d      detail mode
 -E      use EDITOR for undetached edits
 -g      regex filters [default: string]
 -H      show hidden files
 -K      detect key collision
 -n      nav-as-you-type mode
 -o      open files on Enter
 -p file selection file [stdout if '-']
 -Q      no quit confirmation
 -r      use advcpmv patched cp, mv
 -R      no rollover at edges
 -s name load session by name
 -S      du mode
 -t      no dir auto-select
 -v      version sort
 -V      show version
 -x      notis, sel to system clipboard
 -h      show help
```

## Keyboard and mouse

The list below is from the **dev branch**. Press <kbd>?</kbd> in `nnn` to see the keybinds in your installed version.

```
 NAVIGATION
         Up k  Up                PgUp ^U  Scroll up
         Dn j  Down              PgDn ^D  Scroll down
         <- h  Parent            ~ ` @ -  HOME, /, start, last
     Ret -> l  Open                    '  First file
         g ^A  Top                     .  Toggle hidden
         G ^E  End                     b  Pin CWD
         , ^/  Lead key               ^B  Visit pinned
      N LeadN  Context N         (Sh)Tab  Cycle context
            /  Filter             Ins ^N  Nav-as-you-type toggle
          Esc  Exit prompt         ^L F5  Redraw/clear prompt
            ?  Help, conf             ^G  QuitCD
         Q ^Q  Quit                    q  Quit context
 FILES
           ^O  Open with...            n  Create new/link
            D  File details            d  Detail view toggle
            r  Batch rename        ^R F2  Rename/duplicate
     Space ^J  Sel toggle              a  Sel all
         m ^K  Sel range, clear        M  List sel
            P  Copy sel here           K  Edit sel
            V  Move sel here           w  Copy/move sel as
            X  Delete sel             ^X  Delete entry
            f  Archive              o ^F  Archive ops
            e  Edit in EDITOR          p  Open in PAGER
 ORDER TOGGLES
            S  Disk usage              A  Apparent du
            z  Size                    t  Time
            v  version                 E  Extension
 MISC
         ! ^]  Shell                 ; x  Plugin key
            C  Execute file         i ^V  Pick plugin
            s  Manage session          =  Launch app
            c  Connect remote          u  Unmount
         ] ^P  Prompt                  L  Lock
```

Notes:

1. Help & settings, file details and archive listing are shown in the `$PAGER`.
2. To change shortcuts modify key bindings in `nnn.h` and compile. Option `-K` detects collisions.

| Mouse click | Function |
|---| --- |
| Left single on context number | Visit context |
| Left single on current path | Visit parent |
| Left single/double on last 2 rows | Toggle nav-as-you-type |
| Left single | Select context or entry |
| Left double | Select context or open entry |

## Lead key

The Lead/Leader key provides a powerful multi-functional navigation mechanism. It is case-sensitive and understands contexts, bookmarks and location shortcuts.

| Follower key | Function |
|:---:| --- |
| <kbd>1-4</kbd> | Go to/create selected context |
| key | Go to bookmarked location |
| <kbd>~</kbd> <kbd>`</kbd> <kbd>@</kbd> <kbd>-</kbd> | Visit HOME, `/`, start, last visited dir |
| <kbd>.</kbd> | Toggle show hidden files |
| <kbd>'</kbd> | Jump to first file in dir |

## Help

    $ nnn -h
    $ man nnn
To lookup keyboard shortcuts at runtime, press <kbd>?</kbd>.

    user1: How it compares to Midnight Commander ?
    user2: It works in daylight too.
             - from a reddit conversation