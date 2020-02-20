`nnn` is a file manager with many powerful features which may not be apparent immediately. However, these can significantly improve your current workflows. Here's the first installment of a 2-part write-up on some of these subtleties and _Easter Eggs_.

### 1. Redirect selection to a command

`nnn` allows users to select a file at a time, a range of files or all files in a directory together. Once you are done selecting, you can run a command on all the files by using the selection file as input:

```sh
xargs -0 ls -l < "${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection"
```

If you are using this frequently, have a shortcut in your rc file:

```sh
export sel=${XDG_CONFIG_HOME:-$HOME/.config}/nnn/.selection
```

and simplify the command as:

```sh
xargs -0 ls -l < $sel
```

Many plugins work this way!

### 2. Pin a frequently visited a directory

If you need to repeat a directory repeatedly, you can pin it during a session using the shortcut <kbd>,</kbd>. When you have a pinned directory, pressing the bookmark key (<kbd>b</kbd> or <kbd>\^/</kbd>) will list `,` as the first key:
  
    bookmark keys: , w t m i d v n
    
Press <kbd>,</kbd> after the bookmark key to visit the pinned directory.

You can pin one directory at a time.

### 3. Filter filtered entries

Filtering is the `nnn` way to search files in a directory. Did you know it's possible to apply a new filter on already filtered results?

- Go to a directory
- Press filter key (<kbd>/</kbd>) and type a filter
- Press <kbd>Esc</kbd> or <kbd>Up</kbd> or <kbd>Down</kbd> (the filter will disappear from the status bar)
- Press filter key again
- Type a new filter to find matches in the earlier filtered results

### 4. Mount and modify archives

`nnn` provides you an option to mount archives when you press <kbd>Enter</kbd> on an archive. Press <kbd>m</kbd> to mount the archive and `nnn` will mount the archive and take you to the mountpoint of the mounted archive.

Add some files in the mounted archive, go back to the `nnn` config directory (`${XDG_CONFIG_HOME:-$HOME/.config}/nnn`) and hover on the archive mountpoint. Press <kbd>u</kbd> to unmount the archive and generate a package with the new files. The original package is saved with the extension `.orig`.

### 5. Hovered file path in `$nnn`

`nnn` exports the hovered file path as `$nnn` when you press the command prompt or spawn shell shortcuts. You can use the variable to run a command on the hovered file:

```sh
ls -l "$nnn"
```

### 6. Preview and edit files

You can easily edit and view the changes to Markdown, man pages etc. in `nnn`. For this you need to use a CLI-based file opener. You can use plugin `nuke`, an example opener which you can customize to use your preferred apps. To set nuke as the default opener:

```sh
export NNN_OPENER=/absolute/path/to/nuke
```
    
and start `nnn` as `nnn -c`.

The option `-c` indicates to `nnn` that the opener is a CLI-only opener (note that `nuke` can open files in GUI apps as well; please read the docuemntation in the file).

Now when you press <kbd>Enter</kbd> on a Markdown file `nuke` will try to open it in `glow` or a man page in `man`.

To edit the file in `$VISUAL` (or `$EDITOR`, or `vi`), hover on the file and press <kbd>e</kbd>.

### 7. Prompt shortcuts

The native input prompts support several readline-like keys - <kbd>\^A</kbd>, <kbd>\^B</kbd>, <kbd>\^D</kbd>, <kbd>\^E</kbd>, <kbd>\^F</kbd>, <kbd>\^K</kbd>, <kbd>\^U</kbd>, <kbd>\^W</kbd>.

### 8. Run custom commands with hotkeys

`nnn` allows you to run custom commands like plugins. For example, to open a log file in `lnav`, add a plugin-ish key:command pair in your `NNN_PLUG` environment variable:

```sh
export NNN_PLUG='l:-_lnav $nnn*'
```
    
Press <kbd>;</kbd> (select plugin shortcut) followed by <kbd>l</kbd> to open a log file in `lnav`.

You can control several aspects while running commands and plugins (e.g., skip dir refresh after running a plugin, skip user confirmation after running a command) and even run GUI apps as a plugin. Visit the plugins documentation page of the project for more details.

`lnav` was taken as an example, you can easily open log files in `lnav` by editing the customizable sample opener [`nuke`](https://github.com/jarun/nnn/blob/master/plugins/nuke).

### 9. Select from multiple locations

Unlike other file managers, `nnn` allows selection from multiple directories and contexts!

### 10. Create dirs or files with tree, duplicate anywhere

When you create a new dir/file in `nnn` (with key <kbd>n</kbd>), you can specify a relative path along with parent directories of the new entry. `nnn` works like `mkdir -p` in this respect (also for files!).

You can also duplicate a file anywhere using a relative path. To duplicate a file:

- Press <kbd>\^R</kbd>, the rename/duplicate key
- Skip the rename prompt by pressing <kbd>Enter</kbd>
- At the duplicate prompt specify the relative path to the copy