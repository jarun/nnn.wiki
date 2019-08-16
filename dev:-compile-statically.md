The following procedure is tested on Ubuntu 16.04 amd64 for the `norl` target.

1. Install the GPM development library.

       sudo apt install libgpm-dev
2. Change the Makefile target `norl` to enable static compilation.

       $(CC) -DNORL $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $(BIN) $^ $(LDLIBS)
       to
       $(CC) -DNORL $(CPPFLAGS) $(CFLAGS) $(LDFLAGS) -o $(BIN) -static $^ $(LDLIBS) -lgpm
3. Compile the package.

       make norl strip
4. Verify the binary.

        ldd nnn
        not a dynamic executable