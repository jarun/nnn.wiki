## Release checklist

1. Run tests with generated `outdir` files
2. Update program options and help in Wiki, if required
3. Update auto-completion scripts, if required
4. Update `VERSION` in source
5. Update date in man page
6. Review list of auto-generated packages
7. Update `CHANGELOG`
8. Create signed tag and push to GitHub
9. Create a GitHub release and populate the release notes from `CHANGELOG`
10. Run `make upload-local` to upload source package signature and static binary

## Verify sources

The sources tarball is signed with PGP key, which you can verify as following:

```
$ gpg --verify nnn-<VERSION>.tar.gz.sig nnn-<VERSION>.tar.gz
gpg: Signature made ...
gpg:                using RSA key BBAD0B2F3093A7C3377A8F6BA75979F35C080412
gpg: Good signature from "Arun Prakash Jana <...>"
Primary key fingerprint: BBAD 0B2F 3093 A7C3 377A  8F6B A759 79F3 5C08 0412
```

## make options

#### Compile with PCRE

Install the PCRE development library and set the Makefile variable `O_PCRE`.

On Ubuntu 18.04:

    sudo apt install libpcre3-dev
    make O_PCRE=1 strip

On macOS:

    brew install pcre  # if you're using Homebrew
    sudo port install pcre  # if you're using MacPorts
    make O_PCRE=1 strip

#### Compile out readline

    make O_NORL=1 strip

#### Compile out mouse

    make O_NOMOUSE=1 strip

#### Compile out batch renamer

    make O_NOBATCH=1 strip

Use it if you have plugin `.nmv` (bash script).

#### Compile out FIFO

    make O_NOFIFO=1 strip

#### Compile statically

Install the GPM development library and set the Makefile variable `O_STATIC`.

On Ubuntu 16.04:

    sudo apt install libgpm-dev
    make O_STATIC=1 strip

On macOS: It's not possible to compile with `-static` on macOS at the moment. So please ignore this option if you're on macOS.
> This option will not work on Mac OS X unless all libraries (including libgcc.a) have also been compiled with -static. Since neither a static version of libSystem.dylib nor crt0.o are provided, this option is not useful to most people.

Verify the binary.

    file nnn
    nnn: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, for GNU/Linux 2.6.32, BuildID[sha1]=1be54d27687f83cf42393dd59dba2723798956de, stripped

#### Compile out locale

    make O_NOLOC=1 strip

This option may truncate file names with unsupported character(s). Operations on files work.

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

Install the packages `libncurses-devel` and `libreadline-devel` and compile `nnn`:

    make strip install

#### Copy to Windows clipboard from Cygwin

Use the program option `-x`.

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