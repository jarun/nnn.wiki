# Theming

`nnn` can be themed via the supported [environment variables](https://github.com/jarun/nnn/wiki/Usage#configuration). Below are a couple examples of popular themes.

## Nord
Tested with [nord-dircolors](https://github.com/arcticicestudio/nord-dircolors) and [nord-kitty](https://github.com/connorholyday/nord-kitty)

```sh
BLK="0B" CHR="0B" DIR="04" EXE="06" REG="00" HARDLINK="06" SYMLINK="06" MISSING="00" ORPHAN="09" FIFO="06" SOCK="0B" OTHER="06"
export NNN_FCOLORS="$BLK$CHR$DIR$EXE$REG$HARDLINK$SYMLINK$MISSING$ORPHAN$FIFO$SOCK$OTHER"
```

## OneDark
Tested with [One Dark dircolors](https://github.com/r3tex/one-dark) and [One for GNOME Terminal](https://github.com/denysdovhan/one-gnome-terminal)

```sh
BLK="04" CHR="04" DIR="04" EXE="00" REG="00" HARDLINK="00" SYMLINK="06" MISSING="00" ORPHAN="01" FIFO="0F" SOCK="0F" OTHER="02"
export NNN_FCOLORS="$BLK$CHR$DIR$EXE$REG$HARDLINK$SYMLINK$MISSING$ORPHAN$FIFO$SOCK$OTHER"
```