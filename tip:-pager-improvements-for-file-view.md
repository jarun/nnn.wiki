**Note: This is severe abuse of your pager, but it makes your life richer.**

It would be convenient to have your pager choose how to view non-text files.

You could make your own customized pager handler or you could start by downloading: 

`$ wget https://github.com/0xACE/lesspipe/raw/personal/lesspipe.sh`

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