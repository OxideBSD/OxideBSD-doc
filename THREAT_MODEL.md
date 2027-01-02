# OxideBSD threat model: design specification

Status: **draft** (2026-10-07; refreshed 2026-12-28).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as described in
RFC 2119.

## 1. Scope

This document lists the tools an attacker has against OxideBSD, what defends against each one
today, and what does not yet. It is the reference new code is checked against: a change that
hands an attacker a new tool, or takes away a defence, says so here.

The project's name for this attacker is a **determination beast**: an adversary who will find and
use *every* reachable bug, however obscure, and chain them. The model never assumes a bug is too
unlikely to be found.

## 2. The adversary

2.1. **Local, unprivileged.** The primary adversary: a process running arbitrary native code as an
ordinary user (`user` in the default install), able to make any system call with any arguments,
from any number of processes and threads. Goals: run code as root or in ring 0, read or change
other users' data or kernel memory, or take the system down.

2.2. **Local, through a privileged program.** The same user, attacking a set-user-ID program
(`sudo`, `su`, `passwd`) through its arguments, environment, open descriptors, signals, resource
limits and terminal.

2.3. **Remote.** A host on the same network, sending arbitrary Ethernet frames to the `rl0`
interface: ARP, IPv4, ICMP, UDP, TCP, and replies to the system's own DNS queries.

2.4. **Physical access to a machine that is off** (the "evil maid"): someone with the machine
alone for a while, able to read the disk, change what boots, and leave. In scope as a model;
almost nothing defends against it yet (§3.11).

2.5. **Out of scope** (for now): physical access to a running machine (the console is
`insecure`: single-user mode asks for root's password, `INIT.md`), a malicious firmware, crafted
disk images, and side channels other than §3.10.

## 3. The tools

Each tool is listed with what defends against it. **Gap** means no defence yet; **Target** is the
release that closes it (`ROADMAP.md`, `CLEANUP.md`).

### 3.1. System call arguments

| Tool | Defence | Gap / Target |
|---|---|---|
| A pointer argument aimed at kernel memory, an unmapped page, a read-only page, page zero or a non-canonical address | `copyin`/`copyout` bounds-check against `[VM_MINUSER, VM_MAXUSER)` and recover from faults with `EFAULT` (`USERMEM.md`) | Done across the kernel and its modules (`b4d94a7`, 2026-10-08) |
| Reading a value twice from user memory while another thread changes it | Every value is copied in once and used from the kernel copy (`USERMEM.md` §3.5) | — |
| A huge length or count, to make the kernel allocate | Bounded before allocating: `IOV_MAX` (iovecs), `kern.maxfiles` (`poll`), `PATH_MAX` (paths), `MAX_EXEC_ARG_BYTES` (`execve`), message size limits (message queues, `msgsnd`), 1 MiB chunks (`sendmsg`), 256 bytes (socket addresses), 4 KiB (socket options, `sysctl` values) | Every new length MUST be bounded the same way |
| An unregistered system call number | `ENOSYS` | — |
| Flags or values out of range | Checked per call (`EINVAL`) | Fuzzed, not audited: `syscall_fuzz_smoke` makes structure-aware calls with fixed seeds and sweeps every call number with hostile pointers; each finding is fixed. Calls it doesn't yet generate arguments for are unexamined |

### 3.2. CPU state at kernel entry

| Tool | Defence | Gap / Target |
|---|---|---|
| `RFLAGS` set before `SYSCALL` (direction, trap, alignment-check, nested-task flags) | `SFMASK` clears IF, DF, TF, AC and NT on entry (`0af78c0`) | — |
| The user stack pointer at entry | The kernel switches to the process's own kernel stack (`gdt::CURRENT_RSP0`); kernel stacks have guard gaps (`memory::kstack`) | — |
| FPU/SSE state | Saved and restored per process (`FXSAVE`/`FXRSTOR`) | — |
| A signal frame on a bad stack, or a broken `ucontext` at `sigreturn` | Written and read through `copyout`/`copyin`; failure kills the process with `SIGSEGV` (`5a30fda`) | — |

### 3.3. Memory

| Tool | Defence | Gap / Target |
|---|---|---|
| Mapping over kernel memory (`MAP_FIXED`, `brk`, ELF segments) | User mappings are confined to the user range; `munmap` skips kernel-only pages (`2e9a34f`) | — |
| Executing data: injected code on the stack, heap, `.data`, an `mmap` page | `EFER.NXE` (`cpu::nx`): every user page is `NO_EXECUTE` unless it is an ELF `PF_X` segment or mapped `PROT_EXEC` | **Gap:** a CPU without NX, or with it disabled in firmware, boots with a warning and no defence |
| A page writable and executable at once (W^X) | `mmap`/`mprotect` asking for `PROT_WRITE \| PROT_EXEC` fail with `ENOTSUP` and are logged (`kern.wxabort=1` adds `SIGABRT`), as on OpenBSD. Code must be written, then `mprotect`ed to `PROT_READ \| PROT_EXEC`. Escape hatch: a program linked `-z wxneeded` (`PT_OXIDEBSD_WXNEEDED`) run from a `wxallowed` mount | **Gap:** a program whose `PT_GNU_STACK` has `PF_X` gets a writable and executable stack, without the escape hatch (a deliberate choice, logged). ELF segments sharing a page get the union of their permissions; a page that ends up W+X is mapped and logged (none in the build as of `606e5b1`) |
| Writing to code or read-only data | `.text` and `.rodata` are mapped read-only; `CR0.WP` binds the kernel too | — |
| The kernel's own pages writable and executable | No kernel page is both (`memory::wx`, an audit at boot and after the modules load, like Linux's `CONFIG_DEBUG_WX`): the direct map, heap, kernel stacks, MMIO and module data are `NO_EXECUTE`; module text is read-only; the GOT read-only after relocation; under Multiboot2 the image's 2 MiB pages are split per section | — |
| The kernel executing or reading user pages by mistake | SMEP and SMAP where the CPU has them; AC cleared at every kernel entry (`046a164`) | **Gap** on CPUs without them (pre-Haswell SMEP, pre-Broadwell SMAP): they boot unprotected |
| Guessing addresses | PIE executables get a randomised load bias (`process::aslr`) | **Gap:** fixed-address executables (BusyBox, the C ports) and the kernel itself are at fixed addresses: no KASLR |
| `mprotect` to change protections | Enforced across the user range, all or nothing; `EACCES` for `PROT_WRITE` on a shared page its owner doesn't allow writing (`MAY_WRITE_LEAF`: a `MAP_SHARED` mapping of a file open read-only, an `SHM_RDONLY` attachment) | Found and fixed (2026-10-11): such a page could be made writable, changing every other mapping's frames |
| A `PROT_NONE` page across `fork` | `PROT_NONE` is a non-present leaf that keeps its frame (`PROT_NONE_LEAF`), copied by `fork` and freed by teardown | Found and fixed (2026-10-11): it was a present leaf without `USER_ACCESSIBLE`, which `fork` aliased into the child; the child could free the frame while the parent still mapped it (`d838d47`) |
| A null dereference reaching mapped memory | Page zero is never mapped (`VM_MINUSER = 0x1000`) | — |

### 3.4. Kernel information leaks

| Tool | Defence | Gap / Target |
|---|---|---|
| The build machine's paths in what we ship (user names, directory layout) | Rust and C map the tree to `/usr/src/oxidebsd` (`scripts/rustc-wrapper.sh`, `-ffile-prefix-map`); `tools/leakscan.sh` checks the install tree and must exit 0 | Compressed images (`target/images`, the ISO) aren't scanned, only the tree they're built from |
| Padding bytes in structures copied out | Copied-out types are `Pod`: no implicit padding, explicit zeroed fields instead. Found and fixed: `sysinfo` (8 bytes), `ipc_perm` (4), `stack_t` (4) | Every new copied-out type MUST be `Pod` with a size assert |
| Reading kernel memory through the CPU (Meltdown-class) | KPTI (`cpu::pti`): ring 3 runs on a second page table that maps only the entry area and the process's own user pages, never the rest of the kernel, so a speculative read of a kernel address has no translation to resolve. On by default for a `GenuineIntel` CPU without `RDCL_NO`, off otherwise; `pti=`/`kpti=`/`meltdown=` on\|off override it, and `vm.pmap.pti`/`machdep.kpti`/`hw.meltdown` report the state. Only the entry stubs, the IDT/GDT/TSS and the trampoline stacks are mapped during a transition; CR3 switches on every entry and exit (NMI/#DF/#MC save and restore CR3 on their IST stacks). PCID, where the CPU has it, keeps the kernel TLB across a syscall and flushes only the user TLB on return. A boot audit (`[kpti]`) confirms the user table maps nothing of the kernel outside the entry area, and `meltdown-poc` checks it from a live process | **Gap:** no KASLR (§3.3), so whatever leaks through some other channel is at a known address. Other speculative classes (Spectre, L1TF, MDS) are not mitigated |

### 3.5. Privilege

| Tool | Defence | Gap / Target |
|---|---|---|
| Set-user-ID executables | Real, effective and saved IDs; `AT_SECURE` for musl; `nosuid` mounts (`282249f`) | — |
| Signalling or rescheduling other users' processes | Permission checks (`kill`, `Cred::may_schedule`) | — |
| Authentication | OpenPAM, `pam_unix` against `master.passwd` (mode `0600`); `sudo` via sudo-rs, `%wheel` | — |
| Running `/sbin/init` | Refuses unless root and pid 1 (`9e1644f`) | — |
| Rust crates calling `libc::syscall` directly | — | **Gap:** the `libc` crate fork's `SYS_*` numbers are Linux's, so such calls reach the wrong system call (v0.3.0) |

### 3.6. Resource exhaustion

| Tool | Defence | Gap / Target |
|---|---|---|
| Opening descriptors | `kern.maxfiles`, scaled to RAM (`ENFILE`), and `kern.maxfilesperproc`; descriptors in flight over `AF_UNIX`: 1024 per user, 4096 total | — |
| `setrlimit` limits | Checked (`EINVAL`/`EPERM`) and enforced: `CPU` (`SIGXCPU`, then `SIGKILL`), `STACK`, `DATA`, `FSIZE`, `NPROC`, `NOFILE`, `AS` (`aba24c9`, `f161898`, `d561158`) | **Gap:** `RSS` is stored only (nothing pages out) |
| A long system call | — | **Gap:** a system call runs with interrupts masked and the kernel isn't preemptible, so one long disk write freezes the machine. Blocks the 1.0.0 criterion that no program can hold up the system (`ROADMAP.md` §3.11; with SMP, v0.5.0) |
| Filling the disk or memory | The OOM killer picks a victim when frames run out (`COW.md`); `procctl`/`oom_adj` | **Gap:** no disk quotas; the kernel heap is a fixed pool. (The fuzzer's sweep once got bystanders OOM-killed: a mapped sparse file's holes were read into memory charged to no process, fixed in `944d716`) |
| Forking repeatedly | Fork is copy-on-write (`COW.md`); `RLIMIT_NPROC`, `kern.maxproc` | — |
| Memory the kernel doesn't give back | Frames are reclaimed at process exit; a page cache entry stays until then | **Gap:** suspected leaks (`CLEANUP.md` §3: shared file mapping frames, the page cache until exit, a `siglongjmp`'s saved signal context) are unmeasured. A kernel leak is a 1.0.0 blocker (`ROADMAP.md` §3.11) |

### 3.7. Kernel panics

Any `panic!`, failed `expect`, or ring-0 fault reachable from user input or the network is a
denial of service: a ring-0 fault reboots, and a panic in oxfs reboots (`CLAUDE.md`). New code
MUST NOT panic on anything a user or peer controls; the existing `expect`s on the process table
assume invariants the kernel maintains, not inputs, and are not yet audited as such.

### 3.8. Network

| Tool | Defence | Gap / Target |
|---|---|---|
| Binding a service's port | Ports below 1024 are root's to bind (`EACCES`), as on the BSDs | — |
| Malformed frames and packets | Parsed in Rust with bounds checks; the receive path is fuzzed (`net_fuzz_syscall_smoke`, `fd5416f`); IPv4 header, UDP, TCP and ICMP checksums verified, fragments dropped, source addresses validated (`c7d8711`, `a9219ed`) | A reachable panic is still a remote denial of service (§3.7): the fuzzer's seeds are fixed, not exhaustive |
| Spoofed or off-path TCP | Ephemeral ports chosen at random (`e14735d`); a reset is accepted only when the peer could have sent it (`b1e7767`); initial sequence numbers a keyed hash of the connection's 4-tuple plus a clock, with a random boot-time key (`tcp::isn`); half-open connections bounded; an unaccepted connection reset after 60 s; the send buffer bounded at `SO_SNDBUF` | — |
| ARP poisoning | The cache learns only what it should and keeps the gateway (`803e60d`) | — |
| Flooding | — | **Gap:** no firewall or rate limiting; static routes (later) |
| TCP | — | **Gap:** stop-and-wait, fixed segment size, no window or congestion control (later) |

### 3.9. Filesystem

| Tool | Defence | Gap / Target |
|---|---|---|
| Long paths and symlink targets | `PATH_MAX` (4096), `ENAMETOOLONG` | — |
| Permissions | Mode, owner and group checks on access; `master.passwd` `0600`. `cred_syscall_smoke` runs a privilege matrix as uid 1000: the clock, hostname, `reboot`, device nodes, `chroot`, mounts, other processes' priority, scheduling and limits, other users' files, reserved ports, root's SysV and POSIX IPC, every writable sysctl, the `/dev` nodes outside the public set, and another user's `/proc` entries must all be refused | Hard links to another user's files are allowed, as on all three BSDs. `setpgid` doesn't give `EACCES` for a child that has called `exec` |

### 3.10. Timing and side channels

Single core, no SMP: no cross-core channels yet. Meltdown is mitigated by KPTI (§3.4); other
speculative-execution attacks (Spectre, L1TF, MDS) are not modelled.

### 3.11. Physical access (the evil maid)

The attacker has the machine alone while it is off, then leaves, and the owner boots it later. Goals:
read the disk's contents, or plant something that runs before the kernel, in the kernel, or at the
next login and reports back.

| Tool | Defence | Gap / Target |
|---|---|---|
| Reading the disk offline (another OS, a removed drive) | Permissions only: `master.passwd` is `0600`, which another OS ignores | **Gap:** no full-disk or per-file encryption. Not scheduled |
| Replacing the bootloader, its configuration or the kernel on the ESP or the root | — | **Gap:** Limine and the kernel are unsigned, and nothing checks them against a known-good value. Secure Boot (a signed loader and kernel) and measured boot are not designed |
| Booting a removable medium to edit the disk | Firmware settings (a password, boot order) belong to the owner | **Gap:** nothing in OxideBSD stops it |
| Adding a boot argument (`-s`) to get a single-user shell | Single-user mode asks for root's password (`INIT.md`) | **Gap:** nothing locks the bootloader's command line or configuration; whether Limine's editor is reachable as shipped is unchecked |
| Planting a keylogger or a look-alike login | — | **Gap:** nothing proves to the owner that the login screen is ours; an unlocked ESP or an edited `/sbin/login` is only caught by checking by hand |
| Tampering with the install medium | Each release candidate is to carry signed SHA-256 sums (`ROADMAP.md` §5.1) | The sums are only as trustworthy as the channel that carries the key; reproducible builds (`ROADMAP.md` §5.1) would let anyone re-derive the image |

Honest summary: on a machine an attacker can touch while it is off, OxideBSD gives no protection
today. Closing this takes at least a verified boot chain from firmware to the kernel and an encrypted
root; neither has a design or a release yet. A change that makes either easier or harder MUST
update this section.

## 4. Rules for new code

4.1. Kernel and module code MUST NOT dereference a user pointer (`USERMEM.md`).

4.2. Every length, count or size from user space MUST be bounded before it sizes an allocation or
a loop.

4.3. Every type copied out to user space MUST have no implicit padding (`Pod`, with a size
assert).

4.4. Code reachable from user input or the network MUST NOT panic on that input.

4.5. Anything acting on another user's resources MUST check credentials.

4.6. A change that adds a tool to §3, or removes a defence, MUST update this document.

4.7. Every new mapping MUST be `NO_EXECUTE` (`cpu::nx::no_execute()`) unless it holds code, and
no mapping may be writable and executable at once. The boot audit (`memory::wx`) MUST report no
writable and executable kernel pages.

4.8. A page-table walk MUST NOT take a non-`USER_ACCESSIBLE` entry in the user range for
kernel-owned: nothing kernel-only is mapped there. Software bits mark what a leaf is
(`SHARED_LEAF`, `CACHED_LEAF`, `PROT_NONE_LEAF`, `MAY_WRITE_LEAF`).

## 5. Verification

5.1. `tests/usermem_syscall_smoke.rs`: bad pointers to every converted call get `EFAULT`; the
direction flag can't make the kernel copy backwards; an unwritable signal frame is `SIGSEGV`.

5.2. The fuzzers (`tests/syscall_fuzz_smoke.rs`, `tests/net_fuzz_syscall_smoke.rs`): fixed seeds,
every call printed before it is made, kernel canaries on writes through user pointers, and a
hostile-pointer sweep of every system call number. The suite (`tools/run_suite.sh`) runs them.

5.3. `tools/leakscan.sh target/destdir` exits 0 (no build-machine paths shipped).

5.4. The POSIX canary, unchanged by each hardening step (127 / 173 as of 2026-10-07; 126 / 173
from 2026-10-11, losing `mmap/5-1.c`, which treats a refused `PROT_READ | PROT_WRITE |
PROT_EXEC` as a failure although POSIX lets `mmap` refuse a combination it doesn't support).

5.5. `tests/wx_syscall_smoke.rs`: calling an `mmap` page, the stack, `.data` and the `brk` heap
is `SIGSEGV`, and so is writing `.text`; W|X from `mmap` and `mprotect` is `ENOTSUP`; written code
`mprotect`ed to RX runs; `PROT_NONE` pages are copied by `fork`; `mprotect` works on `.data`;
an `SHM_RDONLY` attachment can't be made writable; W|X only for a `wxneeded` program on a
`wxallowed` mount. The boot log's `[wx]` lines report the kernel audit.

## 6. Open questions

1. Fuzzing: both a system call fuzzer and a packet fuzzer exist (§5.2); what is open is coverage
   (arguments the system call fuzzer doesn't generate) and longer runs with fresh seeds.
2. Order of the remaining hardware protections (NX and W^X landed 2026-10-11, KPTI 2026-10-12).
3. Whether KASLR is worth it before every executable is a PIE.
4. The evil-maid chain (§3.11): signed boot first or an encrypted root first, and what the
   installer asks the owner to set up.
5. An automatic kernel leak check (free frames, heap and descriptors against a baseline after a
   workload exits), to turn §3.6's suspected leaks into measured facts.
