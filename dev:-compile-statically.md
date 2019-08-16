The following procedure is tested on Ubuntu 16.04 amd64 for the **`norl`** target.

1. Install the GPM development library.

       sudo apt install libgpm-dev
2. Change the Makefile target `norl` to enable static compilation.

       $(CC) -DNORL $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $(BIN) $^ $(LDLIBS)
       to
       $(CC) -DNORL $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $(BIN) -static $^ $(LDLIBS) -lgpm
3. Compile the package.

       make norl strip
4. Verify the binary.

       file nnn
       nnn: ELF 64-bit LSB executable, x86-64, version 1 (GNU/Linux), statically linked, for GNU/Linux 2.6.32, BuildID[sha1]=1be54d27687f83cf42393dd59dba2723798956de, stripped