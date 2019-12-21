## Verify sources

The sources tarball is signed with PGP key, which you can verify as following:

```
$ gpg --verify nnn-<VERSION>.tar.gz.sig nnn-<VERSION>.tar.gz
gpg: Signature made ...
gpg:                using RSA key BBAD0B2F3093A7C3377A8F6BA75979F35C080412
gpg: Good signature from "Arun Prakash Jana <...>"
Primary key fingerprint: BBAD 0B2F 3093 A7C3 377A  8F6B A759 79F3 5C08 0412
```

## Compile for Pi

`nnn` v2.2-1 package has been tested in **native armhf device - Cortex A15 (kernel 4.14.44)** and **qemu armhf environment (kernel 4.18.6).**

Both of them work well.

Currently, the Debian armhf port requires at least an Armv7 CPU. However, Rasppberry pi Zero uses Armv6 CPU. That means you should use armel instead of armhf with `nnn` or use custom kernel [1].

[1] https://wiki.debian.org/RaspberryPi

In native armhf device:

```
root@arm:/home/debian# cat /etc/debian_version
buster/sid

root@arm:/home/debian#  file /usr/bin/nnn
/usr/bin/nnn: ELF 32-bit LSB shared object, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 3.2.0, BuildID[sha1]=77425b6293dfca9687536a973fc5a75195b65184, stripped

root@arm:/home/debian# nnn -h
usage: nnn [-b key] [-C] [-e] [-i] [-l]
           [-p file] [-S] [-v] [-h] [PATH]

The missing terminal file manager for X.

positional args:
  PATH   start dir [default: current dir]

optional args:
 -b key  bookmark key to open
 -C      disable directory color
 -e      use exiftool instead of mediainfo
 -i      start in navigate-as-you-type mode
 -l      start in light mode
 -p file copy selection to file (stdout if '-')
 -S      start in disk usage analyser mode
 -v      show program version
 -h      show this help

Version: 2.2
License: BSD 2-Clause
Webpage: https://github.com/jarun/nnn
```

In qemu armhf environment:

```
root@szlin-TW:/# cat /etc/debian_version
buster/sid

root@szlin-TW:/# file /usr/bin/nnn
/usr/bin/nnn: ELF 32-bit LSB shared object, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3, for GNU/Linux 3.2.0, BuildID[sha1]=77425b6293dfca9687536a973fc5a75195b65184, stripped

root@szlin-TW:/# nnn -h
usage: nnn [-b key] [-C] [-e] [-i] [-l]
           [-p file] [-S] [-v] [-h] [PATH]

The missing terminal file manager for X.

positional args:
  PATH   start dir [default: current dir]

optional args:
 -b key  bookmark key to open
 -C      disable directory color
 -e      use exiftool instead of mediainfo
 -i      start in navigate-as-you-type mode
 -l      start in light mode
 -p file copy selection to file (stdout if '-')
 -S      start in disk usage analyser mode
 -v      show program version
 -h      show this help

Version: 2.2
License: BSD 2-Clause
Webpage: https://github.com/jarun/nnn
```

## Compile on Cygwin

#### Installation

- Install the packages `libncurses-devel` and `libreadline-devel`
- Get `nnn` source
- Compile the package

      make strip install

#### Copy to Windows clipboard

- Edit (for Cygwin) and save [copier script](https://github.com/jarun/nnn/blob/master/misc/clipboard-copier/copier).
- Make the script executable:

      chmod +x /path/to/copier
- export `NNN_COPIER`:

      export NNN_COPIER="/path/to/copier"

## Compile out locale

Makefile variable `O_NOLOC=1` drops locale support. Use it only if locale support is not required. The binary delivers the most optimal resource usage with `nnn`:

```
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU %MEM     TIME+ COMMAND
 6954 user      20   0   11904   2856   2044 S   0.0  0.0   0:00.03 nnn -firs
```

## Compile statically

The following procedure is tested on Ubuntu 16.04 amd64 for the **`norl`** target.

1. Install the GPM development library.

       sudo apt install libgpm-dev
2. Change the Makefile target `$(BIN)` to enable static compilation.

       $(CC) $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $@ $< $(LDLIBS)
       to
       $(CC) -DNORL $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $@ -static $< $(LDLIBS) -lgpm
3. Compile the package.

       make O_NORL=1 strip
4. Verify the binary.

       file nnn
       nnn: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, for GNU/Linux 2.6.32, BuildID[sha1]=1be54d27687f83cf42393dd59dba2723798956de, stripped

## Cross-compile for Android

This section applies to Linux as host, Android on arm64 target and an xterm-256color terminal.

We are going to link statically against libreadline and libncursesw so we won't need to install them separately on the phone.

For anything else, please adjust accordingly. 

#### Preparation

- Download [ncurses](https://www.gnu.org/software/ncurses/ncurses.html)
- Download [readline](https://tiswww.case.edu/php/chet/readline/rltop.html)
- Extract ncurses and readline
- Setup Android's [NDK](https://developer.android.com/ndk/guides/other_build_systems) and make sure you `export` all the necessary variables for GNU Autoconf.
- `export ANDROID_ENV` to be the location where we install our cross-compiled dependencies

#### Cross-compile ncurses

- `cd` into ncurses' directory
- configure

      ./configure --enable-widec --enable-termcap --with-fallbacks=xterm-256color --disable-stripping --host=aarch64-linux-android --prefix=$ANDROID_ENV

- make and install

      make && make install

#### Cross-compile readline

- `cd` into readline's directory
- configure

      ./configure --enable-multibyte --with-curses --disable-shared --host=aarch64-linux-android --prefix=$ANDROID_ENV
- make and install

      make && make install

#### Cross-compile nnn

- `cd` into nnn's directory
- `export CFLAGS="$CFLAGS -I$ANDROID_ENV/include/ncursesw -I$ANDROID_ENV/include"`
- `export LDFLAGS="$LDFLAGS -L$ANDROID_ENV/lib"`
- run `make`

#### Validate

`file nnn` should yield something like: 

    nnn: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /system/bin/linker64, not stripped

#### Get nnn-ing

Move the binary to your phone and run with your favourite terminal emulator!

## Debugging nnn

To debug `nnn` compile the program in debug mode:

    make O_DEBUG=1

The run the generated binary:

    ./nnn

In debug mode `nnn` generates additional debug information which is logged in the file `nnndbg` located (by priority) at:

    /tmp/nnndbg or,
    the directory in which nnn is run

To log extra information, use the `DPRINTF_*` functions.