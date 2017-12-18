`nnn` uses highly optimized algorithms. However, we had been most careful not to obfuscate the code. Some of the significant factors are listed below:

- quicksort to sort files based on filename, modification time, size etc.
- no byte loss while saving file name of directory entries (0 fragmentation)
- no copying of filename strings for sorting and filtering
- non-matching entries are moved to the lowest slots in filter mode so they aren't encountered again
- optimized home-grown routines to manipulate strings (e.g. U64 copy if string length permits)
- increased number of open file descriptors
- fast routines to calculate file size
- shifts instead of divisions and multiplications
- optimized memory usage everywhere
- controlled binary size (< 40KB)
- O2 level compiler optimization