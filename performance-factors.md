`nnn` uses highly optimized algorithms. Some of the significant factors are listed below:

- quicksort to sort files based on filename, modification time, size etc.
- no byte loss while saving file name of directory entries (0 fragmentation)
- no copying of filename strings while sorting/filtering
- non-matching entries are moved to the lowest slots in filter mode to skip them
- optimized home-grown routines to manipulate strings (e.g. U64 copy if string length permits)
- increased number of open file descriptors
- extremely fast routines to calculate and render file size
- floating point arithmetic limited to size calculations only (using mul instead of div with precomputed constant)
- shifts instead of divisions and multiplications
- optimized memory usage everywhere
- ALL static routines
- controlled binary size (< 45KB)
- O3 level compiler optimization

However, we had been most careful not to obfuscate the code. It's reasonably well-documented too!