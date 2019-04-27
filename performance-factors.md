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
~/G/nnn$ time strace -c nnn /usr/bin | wc -l
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 82.70    0.008177           4      2083           newfstatat
 10.90    0.001078         270         4           getdents
  0.91    0.000090           6        14           openat
  0.74    0.000073           5        14           mmap
  0.71    0.000070           3        22         2 ioctl
  0.69    0.000068           7        10           mprotect
  0.54    0.000053           4        15           close
  0.53    0.000052           5        10           brk
  0.52    0.000051           6         9         7 access
  0.43    0.000043           3        15           fstat
  0.26    0.000026           3         9           rt_sigaction
  0.24    0.000024           3         8           read
  0.21    0.000021           0        57         1 stat
  0.19    0.000019          19         1           munmap
  0.14    0.000014           4         4           write
  0.11    0.000011           6         2           lstat
  0.06    0.000006           6         1           inotify_init1
  0.05    0.000005           5         1           execve
  0.04    0.000004           4         1           sysinfo
  0.03    0.000003           3         1           arch_prctl
  0.00    0.000000           0         1           lseek
  0.00    0.000000           0         1         1 unlink
  0.00    0.000000           0         1           inotify_add_watch
  0.00    0.000000           0         1           inotify_rm_watch
------ ----------- ----------- --------- --------- ----------------
100.00    0.009888                  2285        11 total
0.00user 0.04system 0:00.04elapsed 97%CPU (0avgtext+0avgdata 3588maxresident)k
0inputs+0outputs (0major+544minor)pagefaults 0swaps


~/G/nnn$ time strace -c ls -l /usr/bin | wc -l
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 33.63    0.006839           3      2084           lstat
 32.78    0.006666           3      2084      2084 lgetxattr
 22.99    0.004675           3      1595      1595 getxattr
  7.07    0.001437           3       490           readlink
  1.91    0.000389          97         4           getdents
  0.44    0.000090           2        40           mmap
  0.37    0.000075           7        11           munmap
  0.21    0.000042           1        34           close
  0.19    0.000038           2        17           lseek
  0.15    0.000030           1        33         5 openat
  0.11    0.000022           1        30           fstat
  0.09    0.000018           4         5           brk
  0.06    0.000013          13         1           mremap
  0.00    0.000000           0        17           read
  0.00    0.000000           0        33           write
  0.00    0.000000           0        20           mprotect
  0.00    0.000000           0         2           rt_sigaction
  0.00    0.000000           0         1           rt_sigprocmask
  0.00    0.000000           0         2         2 ioctl
  0.00    0.000000           0        12        12 access
  0.00    0.000000           0         4           socket
  0.00    0.000000           0         4         4 connect
  0.00    0.000000           0         1           execve
  0.00    0.000000           0         2         2 statfs
  0.00    0.000000           0         1           arch_prctl
  0.00    0.000000           0         1           futex
  0.00    0.000000           0         1           set_tid_address
  0.00    0.000000           0         1           set_robust_list
  0.00    0.000000           0         1           prlimit64
------ ----------- ----------- --------- --------- ----------------
100.00    0.020334                  6531      3704 total
0.02user 0.08system 0:00.09elapsed 117%CPU (0avgtext+0avgdata 3696maxresident)k
0inputs+0outputs (0major+527minor)pagefaults 0swaps
```