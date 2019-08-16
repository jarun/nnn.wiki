`nnn` (the core C utility) is, generally speaking, _feature-restricted_. If you are looking for a file manager with tons of fancy features notwithstanding memory consumption and performance, you should look somewhere else. `nnn` includes features which you _really_ need so it can remain light enough to finish your workflow accurately before your train of thought is lost. And the workflows should remain simple enough so you don't even notice the involvement of the file manager.

`nnn` supports [plugins](https://github.com/jarun/nnn/tree/master/plugins) to extend capabilities for specific use cases.

Here's a list of the design decisions driving the core `nnn` program:

- Clean and clutter-free single-window view focused on content
- One utility instead of multiple utilities for related tasks e.g.
  - file management, disk usage analysis, launching apps etc.
- Zero-config comfort-zone for GUI users _out of the box_
- No configuration file and few environment variables
- Easily portable - very limited library dependencies
- Use a standard desktop opener to handle file associations
- Analyze disk usage within the same filesystem, do not follow symbolic links
- Case-insensitive alphabetic content listing instead of all uppercase first
- Directories first in all modes (even in disk usage analyzer mode)
- Case-insensitive version sort as default
- File size in binary format (base 2 IEC standard)
- No navigation restriction with relative paths (let permissions handle it)
- Directory updates are disabled in the following modes:
  - disk usage: re-scans are issued on every change in dir
  - filter mode: content refresh is very disruptive in the workflow
- Limited (4) number of contexts; for more, use another instance
  - Note: [dvtm](http://www.brain-dump.org/projects/dvtm/)/tmux/GNU screen/terminator/tilix/AltYo/byobu support split views
  - file paths copy-paste should work seamlessly between contexts and instances of `nnn`
  - no child directory panes as at one point only one pane is actively used (parent or child)
  - select child directory when parent dir is visited from child dir
- No file previews (in core `nnn`)
  - Mostly boils down to image previews, `sxiv` integrates very well with `nnn`. Please refer to the section [assigning keyboard shortcuts](https://wiki.archlinux.org/index.php/Sxiv#Assigning_keyboard_shortcuts) in the `sxiv` ArchWiki page to copy the current images' names to the clipboard or to set it as the desktop wallpaper.
  - 2 additional plugins to view images and image thumbnails in the terminal.
  - Text preview of PDF files is supported through plugin.
  - Previewing large files on selection is a wastage of processing power and time. A slow/faulty disk or over the network access makes the experience very painful.
  - It's also a risk to privacy and confidentiality. Users should see only what they *explicitly* want to see.
  - It's not a image viewer or pager or editor. There are excellent utilities which specialize in those areas and can be integrated easily.
- Only directories in color, no icons
- Scan each directory on visit (even in disk usage analyzer mode) rather than storing all the information from the first scan. This keeps the information up to date. To compensate, use fast re-scan with highly optimized algorithms.
- No feature bloat