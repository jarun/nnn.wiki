## nlay

`nlay` (*NnnpLAY*) is the highly customizable media type or action handler for `nnn`

### nnn integration

`nlay` is conditionally invoked if `NNN_OPENER` is not set. Before calling `nlay` `nnn` tries to recognize a file by file type extension from the filename. If it's of a known type, `nnn` calls `nlay` as:

    nlay file type
    file: absolute path to file
    type: type of media
It's also possible to use a custom `nlay` file using the `-p` option of `nnn`. However, care should be taken to keep the custom `nlay` file up to date with mainline `nlay` on upgrades.

### Default apps

* mpv - audio, video
* viewnior, fim - image
* zathura - pdf
* vim - plain text
* gnome-search-tool, catfish - file search
* vlock - terminal screensaver (alternatives - cmatrix, termsaver)

### Perks

- tons of [supported file types](https://github.com/jarun/nnn/blob/master/config.def.h#L14)
- simple to modify (extensive in-file notes, comments and indicative code)
- handle files by category (e.g. audio, video, image, pdf, plaintext)
- support for multiple apps by order of preference
- run app in the foreground or silently detached in the background
- kill previous instances of an app started in background (e.g. CLI audio player)
- optionally add app arguments

### Tips to modify

- enable commented out code under `ENABLE_FILE_TYPE_HANDLING` to handle specific file extensions e.g. use a different app than the one used for the category
- set `app=` in any category to change the player
- set `category_opts=` to use app options
- toggle `bg=` to enable or disable running app silently (`stdout` and `stderr` redirected to `/dev/null`) in background. E.g., vim (CLI) should be verbose and in the foreground while Sublime Text (GUI) can be started silently in the background.

### Limitations

- a file extension or new category must be added to nnn to get nlay invoked
- nlay is overwritten on nnn upgrade, save a copy of your modifications
- to stop a detached background CLI app (e.g. audio player) after quitting nnn:
    - lookup `ps` followed by a `kill(1)`
    - or fire `killall(1)` (if it's OK to kill all running instances of the app)