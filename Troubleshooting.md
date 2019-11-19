## Tmux configuration

`nnn` may not handle keypresses correctly when used with tmux (see issue #104 for more details). Set `TERM=xterm-256color` to address it.

## Control (`^`) keybind not working

Some control keybinds may not work if they are mapped by `stty`. To confirm, run `stty -a` and look for keybind conflicts. Some common ones are: `^Q` (start), `^S` (stop), `^V` (lnext).

To remove the `stty` mapping:

```
stty start undef
stty stop undef
stty lnext undef
```

## BSD terminal issue

**TLDR:** On releases previous to v2.7, use the keybind <kbd>K</kbd> to toggle selection if you are having issues with <kbd>^Y</kbd>.

On OpenBSD & FreeBSD (and probably on macOS as well) `stty` maps <kbd>^Y</kbd> to `DSUSP` by default. This means that typing <kbd>^Y</kbd> will suspend `nnn` as if you typed <kbd>^Z</kbd> (you can bring `nnn` back to the foreground by issuing `fg`) instead of entering multi-selection mode. You can check this with `stty -a`. If it includes the text `dsusp = ^Y`, issuing `stty dsusp undef` will disable this `DSUSP` and let `nnn` receive the <kbd>^Y</kbd> instead.