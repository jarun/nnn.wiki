`nnn` uses highly optimized algorithms. Some of the significant factors are listed below:

- quicksort to sort files based on filename, modification time, size etc.
- no byte loss while saving file name of directory entries (0 fragmentation)
- no copying of filename strings while sorting/filtering
- non-matching entries are moved to the lowest slots in filter mode to ignore them in later comparisons
- optimized (and sometimes simplified) home-grown routines to manipulate strings
- increased number of open file descriptors
- all the large buffers are aligned
- frequently used structures optimized to facilitate SSE quad-instruction support
- extremely fast routines to calculate and render file size
- no floating point arithmetic other than human-readable file size calculation
- shifts instead of divisions and multiplications (probably done by most modern compilers already)
- optimized memory usage everywhere, buffer reuse, restricted dynamic memory (de)allocation
- ALL static routines
- controlled binary size (< 50KB)
- `O3` level compiler optimization
- 0-warning code (forced `-Wall -Wextra -Werror` in Travis CI)

However, we had been most careful not to obfuscate the code. It's reasonably well-documented too!