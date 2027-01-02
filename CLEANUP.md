# OxideBSD shortcuts: cleanup inventory

Status: **working inventory** (started 2026-09-24, verified against `c2595d0` on 2026-10-15).
Target release: v0.3.0 for items marked so.

## 1. Scope

This inventory lists every known shortcut: behaviour good enough for an earlier milestone but not
what a regular Unix system does. v0.3.0 is also a cleanup release whose goal is that OxideBSD acts
like a regular OS (`ROADMAP.md` §3.2). Add a row whenever a new shortcut is found.

**Target** is `v0.3.0`, a later release named in `ROADMAP.md`, or `later` (unscheduled). When a
fix lands, the row moves to §8 with its commit.

## 2. Security

| Shortcut today | A regular OS | Target |
|---|---|---|

## 3. Processes and signals

| Shortcut today | A regular OS | Target |
|---|---|---|
| `setpgid` doesn't give `EACCES` for a child that has already called `exec` (the process records no such fact). | POSIX's `EACCES` | later |
| Saved signal contexts are a kernel list, not frames on the user stack: a handler left by `siglongjmp` leaves its entry until the thread's next delivery or timer tick with a signal pending notices its `rsp` is outside the handler (`prune_stale_signal_frames`; the list is capped at 64, and `SS_ONSTACK` reads stale until the next system call returns). `ucontext_t` has no FPU state. | Signal frames wholly on the user stack | v0.3.0 (the delivery part) |
| A shared file mapping's pages (`MMAP_FILE_CACHE`) were never freed, even after `munmap` and exit (measured 2026-12-28: 256 frames per 1 MiB mapping per run): fixed the same day, the last mapping's eviction returns them. Freeing them needs every mapping counted first. | Freed with the last mapping | v0.3.0 |
| A page cache entry stays in use until the process exits, not until it unmaps: mapping then writing a large file with data repeatedly holds a copy of its old contents each time, charged to no process. The frames a shared mapping held went through the same eviction and leaked; fixed 2026-12-28. | Released at `munmap`, and charged | v0.3.0 |
| The leak check cannot run `sem_open` (needs `/dev/shm`, which only the boot's fstab mounts), so named POSIX semaphores are unchecked. | Every workload runs | v0.3.0 |
| `mmap`'s file offset is 32 bits: nothing past 4 GiB can be mapped. | 64-bit offsets | later |
| `RLIMIT_RSS` is stored and reported, not enforced: with no paging out there is nothing to enforce it with (Linux ignores it too). | Enforced with a pager | later (with swap) |
| A core signal sent to a process blocked in the kernel or stopped kills it without a core (a running one dumps its own). | Every core-signal death dumps | later |
| No kernel-mode preemption, and a syscall runs with interrupts masked for its whole duration: a long disk write freezes the machine. | Preemptible kernel, interruptible I/O | later (with SMP, v0.5.0) |

## 4. Files and descriptors

| Shortcut today | A regular OS | Target |
|---|---|---|
| devfs has no rulesets: every view shows every device. | FreeBSD's `devfs(8)`/`devfs.rules(5)`, per-view hide and unhide | with jails |
| Disk writes from mapping, exec, close and other non-syscall paths into oxfs still poll the disk with interrupts masked (`fslock::Guard::for_call`); only syscall dispatch and descriptor reads and writes sleep. | Every path sleeps | v0.5.0 (SMP rework) |
| One data disk, found once at boot; the memory disk has no `/dev` node. | A block layer with every disk | later |
| A mounted disk never picks up a newer build's files; only a reformat does. | An installer and upgrades | later (v0.10.0, packages) |
| `read`, `pread` and `write` don't see a store through a `MAP_SHARED` file mapping that is still mapped: the mapping's frames (`MMAP_FILE_CACHE`) reach the file at `msync`, `munmap`, a `MAP_FIXED` replacement or exit, and a `pwrite` leaves a live mapping's frame stale (`directed_shared_coherence`). POSIX allows it without `msync`; every BSD is coherent. Writeback also writes every page of a region from its frame, overwriting what `write(2)` put there meanwhile (no per-page dirty tracking). | A unified buffer cache | later |

## 5. Terminals

| Shortcut today | A regular OS | Target |
|---|---|---|

## 6. Networking

| Shortcut today | A regular OS | Target |
|---|---|---|
| A fixed route lookup (loopback, the connected subnet, one default gateway); two interfaces, one address each; `route` sets only the default. | A routing table, aliases, more interfaces | later |
| `dhclient` takes the first offer, sends no `DHCPDECLINE`, doesn't ARP-check the address, and has no configuration file. | ISC/OpenBSD-level client | later |
| TCP segments carry the stack's TTL and TOS whatever the socket's `IP_TTL`/`IP_TOS`. | Per-connection header options | later (real TCP) |
| TCP is stop-and-wait with a fixed 536-byte segment size, no window or congestion control. | Real TCP | later |
| No IPv6. | IPv6 | later |

## 7. Userland and build

| Shortcut today | A regular OS | Target |
|---|---|---|
| GCC's `libstdc++` and `libgcc` are static only: `/lib/libgcc_s.so.1` is LLVM's libunwind (`GCC.md` §4). | A shared `libstdc++` | later |
| GCC is built without LTO, plugins, OpenMP, the sanitizers, `libatomic` and `libquadmath`, and its and binutils' manual pages aren't installed. | A complete GCC | later |
| `mremap(2)` and `membarrier(2)` are not implemented (musl falls back); GCC's programs call them. | Both | later |
| `ar` and `strings` come only with the `gcc` set. | In base | later (our own) |

## 8. History

Removed shortcuts, as `date — item — commit`.

- 2027-01-02 — the rc3 bug hunt: a mapping, `shmat` or ELF segment ending at the top of user space panicked the kernel (`Page::range_inclusive` steps past its last page; now `memory::pages_inclusive`, and exec refuses a segment above `USER_STACK_TOP`); every timeout a program chooses (`select`, `nanosleep`, `clock_nanosleep`, `setitimer`, `timer_settime`, futex, `semtimedop`, `sigtimedwait`, `SO_RCVTIMEO`, the timer interrupt's re-arm) overflowed the kernel's deadline arithmetic (saturating `interrupts::timespec_ticks`); `clock_settime` needed no privilege; `setpgid` could regroup any process (now POSIX's rules); POSIX message queues had no owner or mode; any user could bind a port below 1024; another user's `/proc/<pid>/map(s)` and `fd` were readable. Found by the sweep's hostile buffer contents and blocking-call phase and by the privilege matrix in `cred-smoke` — 0878ae9, 2219215, 408bf33, 126adb3, e8a2a2f, 0b8fc33, 3d7b741
- 2026-12-30 — oxfs trusted the block pointers and the inode count it read from the disk: a pointer past the data area was read, written and freed (freeing one panicked, and oxfs's panic reboots), and a huge `inode_count` made the mount spin with interrupts masked. Pointers are checked where they are read, and mount refuses such an image (the hostile image test)
- 2026-12-29 — a handler left by `siglongjmp` kept the thread's saved-context list non-empty for good: the timer never delivered a signal to a thread making no system calls, and a handler left on the alternate stack kept `SS_ONSTACK` set so later `SA_ONSTACK` handlers ran on the thread's own stack. Stale entries are now dropped by comparing the thread's `rsp` with the handler's region (the leak check's `sigjmp-spin` workload) — 2d02ad0
- 2026-12-29 — a process killed while asleep in a system call never unwound it, losing what the call owned (heap vectors, vnode references, locks): a fatal signal or `exit_group` now dooms a process inside a call (`Process::doomed`) and wakes it, every sleep site returns `EINTR`, and it ends itself at the call's exit (a leader waits for its threads); `doomwatch` ends one that hasn't unwound in 5 s (`sys/process/doom.rs`). The leak check's known-leak list is empty
- 2026-12-29 — an ELF with a writable and executable page, or asking for an executable stack, ran without `wxneeded` on a `wxallowed` mount: `execve` refuses it (`ENOTSUP`; found by the leak check's mutated-ELF workload)
- 2026-12-28 — kernel leaks found by the leak check (`ROADMAP.md` §3.11): a shared file mapping's frames (and the page cache's shared pages) never freed when the last mapping went, a removed SysV segment's frames, a failed `shmget`'s frames, the file name `open(O_CREAT)` forgot, a TCP connection its user had closed left in `Closed` for good, a FIN_WAIT_2 orphan with no timeout, and an error stored for a connection nobody could read — b483d19
- 2026-12-28 — programs, the kernel and the GCC/LLVM toolchains embedded the build machine's `/home/...` (panic locations, `__FILE__`, debug info, `gcc -v`, OpenSSL's compiler): `scripts/rustc-wrapper.sh` and `-ffile-prefix-map` map the tree to `/usr/src/oxidebsd`; `tools/leakscan.sh` checks the install tree — d2bc52a
- 2026-12-07 — `SO_KEEPALIVE` stored and ignored, a peer's probes unanswered, and finished handshakes never `accept`ed held a listener's queue for good: keepalives, and the queue's connections reset after 60 s
- 2026-12-06 — `MAP_SHARED|MAP_ANON` was private memory: shared across `fork` — afdd956
- 2026-10-22 — no mfsroot to install or recover from: the install medium's (`INSTALLER.md` step 6)
- 2026-10-18 — `/proc/<pid>/stat` without rss, faults, thread count or signal masks; no `environ`, `wchan` or `btime`: all reported — f161898
- 2026-10-18 — `RLIMIT_CPU` stored, not enforced: `SIGXCPU`, then `SIGKILL` — f161898
- 2026-10-18 — a core signal from another process killed without a core: a running target dumps its own — b8b9f19
- 2026-10-18 — `IP_TTL`, `IP_TOS` and raw-socket `bind` ignored, no DF: in the headers UDP and raw sockets send — 022ee54
- 2026-10-18 — no `MAP_EXCL`/`MAP_FIXED_NOREPLACE` (`VMMAP.md` §4.3) — f161898
- 2026-10-18 — BusyBox as 96 static fixed-address binaries; bmake, vi, nano, ninja, doom and the POSIX corpus at fixed addresses under a moving floor: one multi-call PIE BusyBox, PIE ports — 4e7df04
- 2026-10-18 — anonymous memory and the heap allocated when mapped: made at first touch (`VMMAP.md` step 3) — 62216c8
- 2026-10-18 — rl0's address and gateway compiled in, no `ifconfig`, no DHCP: interface ioctls, `net.inet.ip.default_gateway`, `ifconfig`/`route`/`dhclient`, `rc.d/netif` from `ifconfig_rl0` — 47aca9a, 3b3a6d4
- 2026-10-18 — packets processed only by processes waiting on sockets, which woke every 50 ms to drive the NIC: `softnet` from the NIC interrupt, the timer and the idle loop — 47aca9a
- 2026-10-18 — BusyBox's `grep sed ed expr gzip tar ps pgrep ping` (and their links): Rust `std` rewrites over `lib/libregex` and `lib/libz`; `ash` removed; nothing BusyBox left in `/bin` or `/sbin` — 5812226
- 2026-10-18 — msdosfs kept out of the name cache: the cache folds case for `VFCF_CASEFOLD` types — ac07e69
- 2026-10-18 — `RLIMIT_CORE` stored, no core dumps, every signal death reporting `WCOREDUMP`: ELF core files (`kern.corefile`, `kern.sugid_coredump`) — 1bb4500
- 2026-10-18 — any user could open a raw ICMP socket: root only, `ping` set-user-ID — 4283e18
- 2026-10-18 — no map of a process's mappings: anonymous `mmap` from one system-wide bump pointer, `munmap`/`MAP_FIXED` blind to part of a mapping, `RLIMIT_AS` unenforced: a per-address-space `vm_map` (`VMMAP.md` steps 1, 2, 4) — d561158
- 2026-10-18 — `/bin`'s oxlibc utilities and BusyBox's `date dd df hostname mknod realpath stty timeout`: Rust `std` rewrites — 9d80771
- 2026-10-18 — the libc crate fork used Linux's `SYS_*` numbers and Linux musl's `struct statvfs`: OxideBSD's own — 2216b96
- 2026-10-18 — no tool but `passwd(1)` could change the account database: `useradd` family, `pw(8)`, `vipw(8)`, `adduser(8)`, `rmuser(8)` — f7579fa
- 2026-10-18 — `touch(1)` took only `-c`: POSIX's `-a -c -m -r -t -d` — e61dbca
- 2026-10-18 — `nice` had no effect on scheduling; `times`/`getrusage` reported no system time (and `getrusage` nothing); `reboot -q -n` synced anyway: the 4BSD scheduler, a user/system split, `RB_NOSYNC` — bc62a1c
- 2026-10-18 — `flock` failed with `EAGAIN` instead of waiting; the kernel reaped orphans adopted by pid 1 instead of init; a restarted pid 1 was read from disk while running as the retired one: `flock` waits (`EINTR` on a signal), init reaps every orphan with `waitpid`, pid 1 reads its program in its own context (FreeBSD's `start_init`) — d486876
- 2026-10-17 — `setrlimit` stored limits without enforcing them and without checking them (a soft limit above the hard one, any user raising a hard one); `SCM_RIGHTS` ignored `RLIMIT_NOFILE`; the lowest free fd was a walk over the open ones: `STACK`, `DATA`, `FSIZE`, `NPROC` and `NOFILE` enforced, POSIX's `EINVAL`/`EPERM`, `EMSGSIZE` with the rights discarded, a two-level fd bitmap — aba24c9
- 2026-10-17 — tmpfs, devfs and `/dev/shm` were oxfs's: one memory pool for every tmpfs mount and devfs (one `st_dev`, `rename` between it and the disk moved the entry instead of `EXDEV`), the memory devices oxfs's descriptors: tmpfs and devfs modules of their own, the devices the kernel's, `/dev/shm` a tmpfs from `fstab` (`VFS.md` steps 3a-3c) — 338d6d0, fe0e363, a27ca0d
- 2026-10-16 — `/proc` was matched by path prefix inside oxfs, `fstat` of FIFOs, terminals and devices answered by oxfs's nodes, oxfs kept its own open-file table: the kernel's VFS (`VFS.md` step 2) — 80ba24b, dcf4f5d

- 2026-10-16 — the descriptor calls (`close`, `lseek`, `fstat`, `ftruncate`, `fsync`, `fdatasync`) were oxfs's and misanswered other descriptors (`lseek`/`ftruncate` on a pipe `EBADF`), `ioctl` and `poll` were hard-coded chains of type checks, each backend checked its own access mode (`ftruncate` through a read-only descriptor truncated): `struct file` with static `FileOps` tables, the kernel keeping the flags and offset (`VFS.md` step 1a) — 0ee960f, 7a0f930, d134d8a
- 2026-10-16 — exec opened the program as a descriptor of the caller, so a process at its `RLIMIT_NOFILE` couldn't exec: a kernel-held file (`fd::kernel_open`) — af2d000
- 2026-10-15 — modules had no heap and no `core::fmt`: `lib/libkern-mod`, charged per module (`kern.module.<name>.alloc`); oxfs's open-file table and `/proc` renders moved to it (`/proc` files were cut at 1 KiB) — 8404fe5, 718bdaf
- 2026-10-15 — `RLIMIT_NOFILE` wasn't enforced and `kern.maxfiles` was a flat 8192: enforced (`EMFILE`), 1024 soft and `kern.maxfilesperproc` hard, `kern.maxfiles` one per 32 KiB of RAM — 8b280ec
- 2026-10-15 — BusyBox's `ipcs` and `ipcrm` replaced by native ones over `kern.ipc` sysctls; `security.bsd.see_other_uids` — 34b5b55
- 2026-10-14 — `vfork` was a plain fork: the child borrows the parent's address space, the parent sleeps until exec or exit (`COW.md` §7) — 9786905, a0f9b73
- 2026-10-14 — file mappings were filled at `mmap`/exec: demand-paged from the disk (`DEMANDPAGE.md`) — 2183878
- 2026-10-13 — fork copied the whole address space eagerly: copy-on-write, with an OOM killer for overcommit (`COW.md`) — 560540e, adfef05
- 2026-10-13 — every file on the system was embedded in the kernel's oxfs module and seeded on format (about 298 MiB of `.rodata`): the system is a separately built disk image, pid 1 is read from it (`RAM_FLOOR.md` piece B) — 26a3646, f7b6fa3
- 2026-10-13 — `fsck_oxfs` freed files that lost their names: reconnected in `/lost+found` as `#<inode>` (made at format, or by fsck when missing) — 61dab9e
- 2026-10-13 — every used disk block loaded into a fixed 1 GiB RAM pool at mount, `NUM_BLOCKS` compile-time: a RAM-sized buffer cache over the whole partition, demand reads, delayed writes in crash-safe order, sleeping disk I/O under a filesystem lock, a read-only root checked by `fsck_oxfs` (`RAM_FLOOR.md` piece A) — c6b3691 … f7bf9c9
- 2026-10-11 — NX and W^X: no page writable and executable, kernel (Limine and Multiboot2) or user, with OpenBSD's `wxneeded`/`wxallowed` escape hatch; `mprotect` across the user range; fixture linker scripts page-aligned — 4f0c6d1, 4e2d6fd, d838d47, 13829d6, 6cc872c, 606e5b1
- 2026-10-11 — test fixtures and samples out of `/` (into `/usr/tests`, `/usr/share/examples`); the borrowed-std spike and `/test_busybox.sh` removed; the `hello` module no longer loaded at boot — 2d65b62, b7ac29d
- 2026-10-08 — system calls copy user memory through `copyin`/`copyout` (`EFAULT` for a bad pointer, never a kernel fault), `read`/`write` through `uio` (`USERMEM.md`) — 10eb730 … b4d94a7
- 2026-10-06 — a PIE's `brk` heap starts after its randomized image, not at its unbiased end — 2e9a34f
- 2026-10-06 — `MAP_FIXED`, `brk` and ELF segments are confined to the user range; the kernel heap moved to the upper half (`USERMEM.md` §5.1) — 9fb6f67, 2e9a34f
- 2026-10-02 — pseudo-terminals: `/dev/ptmx` and `/dev/pts/N` (`PTY.md`) — 63fbf11
- 2026-10-01 — real, effective and saved user and group IDs, supplementary groups, set-user-ID and set-group-ID `execve` with `AT_SECURE`, `access(2)` on the real IDs, the `nosuid` mount option — 282249f
- 2026-09-24 — `AT_RANDOM` is 16 fresh random bytes per `execve` — f97971a (branch `cleanup-easy-shortcuts`)
- 2026-09-24 — `reboot(2)` is root-only — f97971a
- 2026-09-24 — `kill(-1, sig)` signals every permitted process except init and the caller — f97971a
- 2026-09-24 — `umask` applied by `mkdir` and `mknod` (`open` already did); `mkdir` also honours its mode, records its owner and checks parent permission, and `rmdir`/`rename` check permission — f97971a
- 2026-09-24 — `rename` of a directory rewrites `..`, refuses to move into its own subtree, and may replace an empty directory — f97971a
- 2026-09-24 — `poll`/`select` report real `POLLIN`/`POLLOUT`/`POLLHUP`/`POLLERR`, block for pipes and the console, and fail `EINTR` — f97971a
- 2026-09-24 — every errno constant matches musl's — f97971a
- 2026-09-24 — Rust `std`'s `getrandom` reaches `SYS_GETRANDOM` (libc fork, `SYS_getrandom = 526`) — f97971a
- 2026-09-25 — fd numbers are per process and the lowest free one (`open`/`pipe`/`socket`/`dup`/`accept`/`F_DUPFD`) — 124974b (branch `cleanup-fd-fifo-isn-guard`)
- 2026-09-25 — FIFOs: `mkfifo`/`mknod(S_IFIFO)` and blocking named-pipe `open()` — 124974b
- 2026-09-25 — TCP initial sequence numbers per RFC 6528 — 124974b
- 2026-09-25 — kernel stacks have guard pages (`memory::kstack`) — 124974b
- 2026-09-25 — a write that fails `EPIPE` raises `SIGPIPE` — a10bb36
- 2026-09-25 — a process killed while blocked in a FIFO `open()` gives back its reader/writer count — a10bb36
- 2026-09-26 — terminals: a per-device tty layer with its own termios, window size, session and foreground group; the POSIX line discipline (canonical mode, echo, `ISIG`, `VMIN`/`VTIME`) in the kernel; fds 0-2 of the console are one read-write description — 8deb5e2
- 2026-09-26 — `/dev/ttyv0`, `/dev/tty` (the controlling terminal) and `/dev/console` — fde98f6
- 2026-09-26 — disk I/O by DMA (virtio-blk, IDE bus-master), interrupt-driven completion with a polling fallback — 2992d55
- 2026-09-27 — getty, login and `passwd(1)` in the image (OpenPAM, utmpx, `master.passwd`) — 093ec0e
- 2026-09-28 — socket waits block with interrupts enabled instead of spinning; an rtl8139 interrupt wakes them — a73d4a3
- 2026-09-29 — `unlink`/`rmdir`/`rename` over a name/last close free an inode and its blocks once nothing refers to it, in the disk and tmpfs pools; inode tables grow and shrink instead of a fixed `MAX_INODES` — 13113f8, 475e995
- 2026-09-29 — devfs: a kernel device registry (`make_dev`), `/dev` rebuilt every boot — 342fda3
- 2026-09-30 — dynamically linked programs: every `ET_DYN` executable gets an ASLR bias, `PT_INTERP` or not (`execve`, the kernel's `spawn`); one musl build makes `libc.a` and `libc.so` — f9fb253, e40cc9f, a9b8d5b
- 2026-09-30 — a file `mmap` at a nonzero offset (it was `EINVAL`), so `ld.so` loads shared libraries and `dlopen` works — 026e9ba
- 2026-09-30 — Rust `std` programs are PIEs, dynamically linked on `/lib/libc.so` and `/lib/libgcc_s.so.1` (`/bin` and `/sbin` static) — ab98faf, 33a69e6
- 2026-09-30 — a loopback interface, `lo0`, and sockets with real local addresses; `/etc/hosts` — c22d920
- 2026-09-30 — TCP no longer drops data still buffered at `close()`/`shutdown(SHUT_WR)` — c22d920
- 2026-10-01 — pid 1 is `/sbin/init` (`INIT.md`): `/etc/rc`, `/etc/ttys` sessions with getty, signals, syslog, utmpx boot/shutdown records, recovery, `init=`/`init_path=` — 52656de, 3e3241e, 6899d9d, 3295c7c, 946dfa0
