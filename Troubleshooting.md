## Batch rename limitations

The batch-renamer implemented in `nnn` is a very simplified one. It's single-pass - reads the name/path of files iteratively (from a list of source files) and renames/moves them (as specified in the corresponding line number in a list of renamed/destination files). It doesn't handle deletions or perform any pre-parsing to account for rename loops, swaps, replaces, etc.

If you need a more powerful batch-renamer, please add `vidir` (from `moreutils`) or `qmv` (from `renameutils`) as a plugin. There's [`vim-renamer`](https://github.com/qpkorr/vim-renamer) too!

## Broken control keybind

Some control keybinds may not work if they are mapped by `stty`. To confirm, run `stty -a` and look for keybind conflicts. Some common ones are: `^Q` (start), `^S` (stop), `^V` (lnext).

To remove the `stty` mapping:

```
stty start undef
stty stop undef
stty lnext undef
```

## Tmux configuration

`nnn` may not handle keypresses correctly when used with tmux (see issue #104 for more details). Set `TERM=xterm-256color` to address it.

## BSD terminal issue

**TLDR:** On releases previous to v2.7, use the keybind <kbd>K</kbd> to toggle selection if you are having issues with <kbd>^Y</kbd>.

On OpenBSD & FreeBSD (and probably on macOS as well) `stty` maps <kbd>^Y</kbd> to `DSUSP` by default. This means that typing <kbd>^Y</kbd> will suspend `nnn` as if you typed <kbd>^Z</kbd> (you can bring `nnn` back to the foreground by issuing `fg`) instead of entering multi-selection mode. You can check this with `stty -a`. If it includes the text `dsusp = ^Y`, issuing `stty dsusp undef` will disable this `DSUSP` and let `nnn` receive the <kbd>^Y</kbd> instead.