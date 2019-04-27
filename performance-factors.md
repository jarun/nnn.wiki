#### OPTIMIZATION

`nnn` uses highly optimized algorithms. Some of the significant factors are listed below:

- quicksort with pre-filters to sort files based on filename, modification time, size etc.
- 0 fragmentation - no byte loss while saving file name of directory entries
- no copying of filename strings while sorting/filtering
- non-matching entries are moved to the lowest slots in filter mode to ignore them in later comparisons
- increased number of open file descriptors
- all the large buffers are aligned
- frequently used structures optimized to facilitate SSE quad-instruction support
- extremely fast routines to calculate and render file size
- no floating point arithmetic
- shifts instead of divisions and multiplications (probably done by most modern compilers already)
- optimized memory usage everywhere, buffer re-use, restricted dynamic memory (de)allocation
- static routines
- controlled binary size (~50KB)
- `O3` level compiler optimization
- 0-warning statically-analyzed code (forced `-Wall -Wextra -Werror` in Travis CI)

However, we had been most careful not to obfuscate the code. It's reasonably well-documented too!

#### COMPARISON

Stripped binary (or script) size and memory usage of `nnn` and some other popular FMs (which existed before `nnn`) while viewing a directory with 13.5K files (0 directories), sorted by size/du:

<pre>
<b>BINSZ</b>    VIRT  <b>  RES</b>    SHR S  %MEM   COMMAND
<b> 650K</b>  139720  <b>91220</b>   8460 S   1.1   ranger
<b>   1M</b>   50496  <b>15328</b>   4076 S   0.2   vifm
<b>   1M</b>   72152  <b>12468</b>   7336 S   0.2   mc
<b>  55K</b>   15740  <b> 4348</b>   2460 S   0.1   nnn -S
</pre>

Performance comparison with `ls` when listing a directory with 2083 files (listing in `nnn` takes less than 50% time):

```
$ time nnn /usr/bin
0.00user 0.04system 0:00.04elapsed 97%CPU (0avgtext+0avgdata 3588maxresident)k
0inputs+0outputs (0major+544minor)pagefaults 0swaps

$ time ls -l /usr/bin
0.02user 0.08system 0:00.09elapsed 117%CPU (0avgtext+0avgdata 3696maxresident)k
0inputs+0outputs (0major+527minor)pagefaults 0swaps
```