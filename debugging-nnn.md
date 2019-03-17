To debug `nnn` compile the program in debug mode:

    make debug

The run the generated binary:

    ./nnn

In debug mode `nnn` generates additional debug information which is logged in the file `nnndbg` located (by priority) at:

    /tmp/nnndbg or,
    the directory in which nnn is run

To log extra information, add the `DPRINTF_*` functions.