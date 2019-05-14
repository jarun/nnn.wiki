#### COMPARISON

Stripped binary (or script) size and memory usage of `nnn` and some other popular FMs (which existed before `nnn`) while viewing a directory with 13.5K files (0 directories), sorted by size/du:

<pre>
<b>BINSZ</b>    VIRT  <b>  RES</b>    SHR S  %MEM   COMMAND
<b> 650K</b>  139720  <b>91220</b>   8460 S   1.1   ranger
<b>   1M</b>   50496  <b>15328</b>   4076 S   0.2   vifm
<b>   1M</b>   72152  <b>12468</b>   7336 S   0.2   mc
<b>  55K</b>   15740  <b> 4348</b>   2460 S   0.1   nnn -S
</pre>

#### NNN VS. LS

In a sample one-shot run, `nnn` took less than 50% time to list a directory with 2083 files:

```
$ time nnn /usr/bin
0.00user 0.01system 0:00.02elapsed 42%CPU (0avgtext+0avgdata 3540maxresident)k
1608inputs+0outputs (3major+325minor)pagefaults 0swaps

$ export LS_COLORS='ex=00:su=00:sg=00:ca=00:'
$ time ls -l /usr/bin
0.01user 0.01system 0:00.05elapsed 47%CPU (0avgtext+0avgdata 3800maxresident)k
784inputs+0outputs (0major+303minor)pagefaults 0swaps
```

`nnn` roughly makes one-third the calls made by `ls`.

```
$ time strace -c nnn /usr/bin | wc -l
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 89.09    0.013479           7      1990           lstat
  7.74    0.001171         293         4           getdents
  0.58    0.000088           6        14           openat
  0.47    0.000071           3        23         3 ioctl
  0.40    0.000061          61         1           munmap
  0.30    0.000046           5        10           brk
  0.30    0.000045           5        10           mprotect
  0.23    0.000035           2        15           close
  0.19    0.000028           3         9           rt_sigaction
  0.17    0.000025           2        15           fstat
  0.12    0.000018           3         6           write
  0.12    0.000018           0        57         1 stat
  0.09    0.000014           2         9         7 access
  0.05    0.000008           1         8           read
  0.05    0.000008           1        14           mmap
  0.04    0.000006           6         1           inotify_init1
  0.03    0.000004           2         2           chdir
  0.03    0.000004           4         1           sysinfo
  0.00    0.000000           0         1           lseek
  0.00    0.000000           0         1           execve
  0.00    0.000000           0         1         1 unlink
  0.00    0.000000           0         1           arch_prctl
  0.00    0.000000           0         1           inotify_add_watch
  0.00    0.000000           0         1           inotify_rm_watch
------ ----------- ----------- --------- --------- ----------------
100.00    0.015129                  2195        12 total
0.01user 0.04system 0:00.07elapsed 74%CPU (0avgtext+0avgdata 3536maxresident)k
4192inputs+0outputs (10major+547minor)pagefaults 0swaps
0

$ time strace -c ls -l /usr/bin | wc -l
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 42.88    0.011274           6      1989           lstat
 27.69    0.007281           4      1989      1989 lgetxattr
 20.74    0.005454           4      1548      1548 getxattr
  5.82    0.001529           3       442           readlink
  1.35    0.000355          89         4           getdents
  0.38    0.000100           3        31           write
  0.24    0.000064           2        33         5 openat
  0.18    0.000048           1        34           close
  0.17    0.000046           3        17           lseek
  0.16    0.000042           1        40           mmap
  0.16    0.000041           4        11           munmap
  0.11    0.000030           1        30           fstat
  0.04    0.000011           2         5           brk
  0.04    0.000011          11         1           mremap
  0.03    0.000007           0        17           read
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
100.00    0.026293                  6244      3562 total
0.02user 0.12system 0:00.13elapsed 106%CPU (0avgtext+0avgdata 3728maxresident)k
3752inputs+0outputs (7major+526minor)pagefaults 0swaps
1989
```

NOTE: Each reading is taken individually at cold boot.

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
- shifts instead of divisions and multiplications (probably done by most modern compilers already)
- optimized memory usage everywhere, buffer re-use, restricted dynamic memory (de)allocation
- static routines
- controlled binary size (~55KB)
- `O3` level compiler optimization
- 0-warning statically-analyzed code (forced `-Wall -Wextra -Werror` in CI)

However, we had been most careful not to obfuscate the code. It's reasonably well-documented too!