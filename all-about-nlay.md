## nlay

`nlay` (*NnnpLAY*) is the highly customizable text file or action handler for `nnn`

### nnn integration

`nlay` is conditionally invoked if `NNN_OPENER` is not set. Before calling `nlay` `nnn` tries to recognize a text file by extension from the filename. If it's of a known type, `nnn` calls `nlay` as:

    nlay file type
    file: absolute path to file
    type: type of media or action
It's also possible to use a custom `nlay` file using the `-p` option of `nnn`. However, care should be taken to keep the custom `nlay` file up to date with mainline `nlay` on upgrades.

### Default apps

* vim - plain text
* gnome-search-tool, catfish - file search
* vlock - terminal screensaver (alternatives - cmatrix, termsaver)

### Perks

- simple to modify (extensive in-file notes, comments and indicative code)
- handle files by category (e.g. plaintext, search, screensaver)
- support for multiple apps by order of preference
- run app in the foreground or silently detached in the background
- optionally add app arguments

### Tips to modify

- set `app=` in any category to change the player
- set `opts=` to use app options
- toggle `bg=` to enable or disable running app silently (`stdout` and `stderr` redirected to `/dev/null`) in background. E.g., vim (CLI) should be verbose and in the foreground while Sublime Text (GUI) can be started silently in the background.
- enable commented out code under `ENABLE_FILE_TYPE_HANDLING` to handle specific file extensions e.g. use a different app than the one used for the category. The extension should be recognized by `nnn`. Please raise an issue if you think the extension should be recognized.

### Limitations

- a file extension must be added to nnn to get nlay invoked
- nlay is overwritten on nnn upgrade, save a copy of your modifications