# OxideBSD releases: roadmap

Status: **v0.3.0-rc1 published** (2026-12-29, tag `v0.3.0-rc1` at `642d0af`; master frozen: bug
fixes only until 0.3.0). Latest final release: v0.2.0 (tag `v0.2.0`, 2026-09-16).

Superseded narrative and per-session progress notes from earlier versions of this file are in
`HISTORY.md`. POSIX conformance numbers are recorded only in `POSIX_COMPLIANCE_CHECKLIST.md`.

## 1. Phases

The long-term plan has three phases, each a prerequisite for the next.

| Phase | Goal | Done when | State |
|---|---|---|---|
| 1. Interactive kernel | Boot, stay up, take input in a shell. | The kernel boots into a shell and stays responsive. | Done |
| 2. Rust programs on OxideBSD | Run separate programs the kernel loads; finally `rustc`/`cargo` as userland. | `rustc` runs as an OxideBSD process and compiles a program. | In progress: paging, ring 3, ELF loading, the syscall ABI, oxfs, the musl port and the `x86_64-unknown-oxidebsd` Rust `std` target are done; `rustc` on target is v0.6.0. |
| 3. Self-hosting | An OxideBSD instance builds a bootable OxideBSD image with no host OS. | Boot an image, rebuild OxideBSD from source on it, boot the result. | Not started for the Rust toolchain; C-side toolchain components (Clang/LLVM, C++, bmake, ninja) already run on target. |

Phase 2 took a C libc route first: musl ported to the native syscall ABI, which let BusyBox and
Clang/LLVM run as userland, before the Rust `std` target.

## 2. Release sequence

Decided 2026-09-04: the former single "v0.2.x goals" list is split into sequential releases, each
shipped on its own. v0.5.0 onward added 2026-09-12.

| Release | Theme | State |
|---|---|---|
| v0.2.0 | POSIX pilot conformance | Released 2026-09-16 |
| v0.3.0 | Toolchain maturity, `std`, init, cleanup, sudo | rc1 published 2026-12-29 |
| v0.4.0 | glibc port, oxlibc backing `std` | Not started |
| v0.5.0 | SMP | Not started |
| v0.6.0 | `rustc`/`cargo` self-hosted on target | Not started |
| v0.7.0 | oxlibc | Partly pulled into v0.4.0 |
| v0.8.0 | Graphics | Groundwork only |
| v0.9.0 | Hardware support | Not started |
| v0.10.0 | Package manager | Not started, not designed |
| v0.11.0 | v1.0.0 preparation | Scope not defined |
| v1.0.0 | First stable release | — |

## 3. Releases

### 3.1. v0.2.0: POSIX pilot conformance

Released 2026-09-16.

- Scope: close the gap between OxideBSD's Open POSIX Test Suite pilot run (the full corpus, via
  `scripts/run_posix_pilot_supervised.sh`) and a real Unix baseline.
- Target (set 2026-09-08): >91% raw pass rate and >95% excluding UNTESTED. Closed at the release
  run's 90.3% / 94.7%, as close as was practical (`POSIX_COMPLIANCE_CHECKLIST.md`).
- Retired 2026-10-01: a pass-rate target on the Open POSIX Test Suite was the wrong goal. The suite
  checks a hand-picked set of interface behaviors; it does not measure conformance, so its pass
  rate is a bug-finding signal, not a conformance number.
- The comparison target is UNIX and the BSDs (FreeBSD, NetBSD, OpenBSD). Linux/glibc
  (`scripts/run_posix_pilot_host.sh`) is used only because it is the host available; a BSD-host
  run of the same corpus is not yet scheduled.
- Full POSIX system call coverage (every POSIX-mandated call, on this ABI's own numbers and
  shapes) is part of the same work, not a separate goal.

### 3.2. v0.3.0: toolchain maturity, `std`, init, cleanup, sudo

Scope decided 2026-09-23 (items 1-3), extended 2026-09-24 (items 4-5) and 2026-10-06 (item 6).

| # | Item | State |
|---|---|---|
| 1 | GCC as an on-target port. | Done 2026-12-07: GCC 16.2 and binutils 2.47, C and C++ (`GCC.md`) |
| 2 | Finish the Rust `std` target: the surface a `/bin` utility needs, verified by a `std` coverage consumer; `std` binaries are PIEs; the native `bin/` utilities rewritten as `std` apps. | Done 2026-10-18: target landed 2026-09-17 (forks `OxideBSD/rust-oxidebsd` and `OxideBSD/libc-crate-oxidebsd`, branch `oxidebsd`, both public); dynamic PIEs on `/lib/libc.so` and `/lib/libgcc_s.so.1` since 2026-09-30 (`ab98faf`), `/bin` and `/sbin` static (`33a69e6`); every `/bin` and `/sbin` program is a `std` app and nothing BusyBox is left in them (`bc401ba`, `e61dbca`, `9d80771`, `5812226`). BusyBox's 94 applets stay in `/usr` on purpose (`BUSYBOX_APPLETS.md`). Toolchain: one stable Rust per major release (§5). |
| 3 | Native init: `/sbin/init` as a Rust `std` app, `/etc/rc`, `rc.d`, `rcorder`, `rc.conf` (`INIT.md`). | Done (`52656de`, `3e3241e`, `6899d9d`, `3295c7c`, `946dfa0`) |
| 4 | Cleanup: OxideBSD acts like a regular OS instead of taking shortcuts. Inventory: `CLEANUP.md`. | In progress: the open rows are the ones in `CLEANUP.md` marked v0.3.0 (the kernel-side leak suspects in §3 of it among them); the rest are `later`. |
| 5 | `sudo` via sudo-rs, with the kernel credentials, `/dev/tty`, pseudo-terminals and OpenPAM it needs; sudo-rs's `su` replaces BusyBox's (`SUDO.md`). | Done (`093ec0e`, `fde98f6`, `282249f`, `63fbf11`, `ea7b74b`) |
| 6 | A console install runs in 64 MB of RAM (amended 2026-10-14 from 128 MB; never more, forever): the kernel stops embedding the userland (the root filesystem is a separately built disk image, plus a small mfsroot for install and recovery); oxfs reads through a block cache sized from RAM instead of a fixed 1 GiB pool; a regression test boots to login in 64 MB. The console install is the base system, networking and OpenSSL, man pages, the editors and doom; Clang/LLVM is an optional set and is not expected to be usable at 64 MB. | Done 2026-10-22: piece A (the oxfs buffer cache, delayed writes, read-only root, `fsck_oxfs`), piece B (the host image builder; the kernel neither embeds, formats nor seeds the userland; pid 1 from the root file system; set archives; a disk image that boots by itself) and piece C (the mfsroot and the install medium, `80156b1`); boots to login in 64 MB under UEFI and BIOS since `efcec68` (2026-10-14), checked by `ram_floor_boot`. The installer behind it (`INSTALLER.md`) has steps 1-4 and 6-9 done; step 5, USB mass storage, is under way (MSI-X, Bulk-Only Transport over xHCI, hubs and enumeration hardening landed in December; `INSTALLER.md` hasn't caught up). |

Decisions:

- 2026-09-14: `rustrc` (AGPLv3, OpenRC-inspired) dropped in favour of a native BSD-style init and
  `rc.d`. **Rationale.** AGPLv3 conflicts with the project's permissive licensing, and `rustrc` was
  too generic.
- 2026-09-17: `std` links against the musl fork rather than a from-scratch syscall backend, and
  reuses `std::sys::pal::unix`; `target_os = "oxidebsd"` is a real target identity, listed in
  `library/std/build.rs`'s supported platforms (no `restricted_std`). Panics unwind.
- 2026-09-23: Clang rebuilding itself on target is not v0.3.0. **Rationale.** It needs Python
  (LLVM's CMake) and CMake, which come later.

**Release candidates** (§5.1) start at rc1. The gate for v0.3.0-rc1 (2026-12-06): the GCC port
finished (done), a forged-`ucontext` `sigreturn` test (done, `dcb573c`), the unexplained out-of-memory
kill after the syscall fuzzer's sweep fixed (done, `944d716`: sparse-file mappings charged memory to
no process), and the full suite and the POSIX canary green (110 of 110 and 126 / 5 / 1 as of
2026-12-28). Every gate is met; what remains is the owner's call to cut it.
The 1.0.0 criteria (§3.11) do not gate a 0.x release: a hang or leak found meanwhile is a bug to
fix, not a reason to hold an rc.

Landed in this cycle: the C++ stage (libc++, on-target `clang++`), the `*at()` family, `ppoll(2)`,
demand-grown user stacks, ninja on target; terminals with a line discipline (`TTY.md`); devfs
(`DEVFS.md`); oxfs inode and block reclamation; OpenSSL 3.5 LTS with the system trust store
(`certctl(8)`) and the `openssl` crate; dynamic linking and `dlopen`; the loopback interface
(`UNIX.md` §11.4); syslog over TCP and TLS (`SYSLOG.md` §8); cron; time zones; a read-only page
cache (`PAGECACHE.md`); copying user memory through `copyin`/`copyout`, SMEP and SMAP
(`USERMEM.md`); NX and W^X; KPTI with PCID (`THREAT_MODEL.md` §3.3-3.4); copy-on-write fork, the
OOM killer, `procctl(2)` and real `vfork` (`COW.md`); demand-paged file mappings
(`DEMANDPAGE.md`); native `ipcs`/`ipcrm`; serial console input. Placement of every binary:
`HIER.md`.

### 3.3. v0.4.0: glibc and oxlibc

Decided 2026-09-23.

- A full glibc port (a `sysdeps/` port to the native ABI), alongside the musl port, for source
  compatibility with glibc-only software. Chosen over an Alpine-style compatibility layer on musl.
  Needs v0.3.0's GCC, and Python (glibc's build uses it).
- oxlibc pulled forward from v0.7.0: grown from scratch in `lib/oxlibc` until `std` on
  `x86_64-unknown-oxidebsd` runs on it instead of musl, with no change to the `std`-based
  utilities.
- A batch of userland work (not yet itemized).
- Building larger software projects on OxideBSD (added 2026-10-17).

### 3.4. v0.5.0: SMP

Real multi-core support. Much of the kernel's lock-safety argument is single-core (`SFMASK`
masking interrupts for a whole system call), so this is an architectural change. Scope: per-CPU
GDT/TSS/IDT and kernel stacks, SMP-safe locking, ACPI/MADT parsing to find the other cores, AP
startup, IPI-based scheduling and TLB shootdown.

It is also the prerequisite for the 1.0.0 criterion that no program can hold up the system (§3.11):
today a system call runs with interrupts masked and the kernel is not preemptible, so a long one
holds the whole machine. Bounded system calls or a preemptible kernel come with it.

### 3.5. v0.6.0: self-hosted `rustc`/`cargo`

Phase 3 from the Rust side: `rustc`, `cargo`, a linker and an assembler running as OxideBSD
processes, able to rebuild OxideBSD's kernel and userland on target. Builds on v0.3.0's `std`
target.

Also in v0.6.0 (decided 2026-10-06): a POSIX conformance suite that checks all of POSIX.1-2024,
replacing the Open POSIX Test Suite pilot as the conformance measure.

- **Assertion-based, hybrid.** An inventory gives every requirement of the standard (each "shall",
  each RETURN VALUE and ERRORS entry, each option group's additions) an ID tied to its section;
  coverage is reported against the inventory, so untested requirements are visible. Our own tests
  fill it; tests from existing suites (the Open POSIX Test Suite, the FreeBSD and NetBSD ATF
  suites) are linked to the assertions they already cover. The inventory cites and paraphrases
  the standard, never copies it.
- **Its own repository, OS-neutral:** portable C and a runner that work on any Unix. Every test is
  validated on FreeBSD, NetBSD, OpenBSD and Linux; OxideBSD vendors the suite.
- **Order:** XBD headers, then XSH interfaces, then the XCU shell, then the XCU utilities.
- A design specification comes first, for review.

### 3.6. v0.7.0: oxlibc

OxideBSD's own from-scratch libc, BSD-3-Clause, alongside the musl and glibc ports rather than
replacing them. Not a fork of `relibc` or anything else under other terms. Partly pulled into
v0.4.0 (2026-09-23).

### 3.7. v0.8.0: graphics

Grows existing groundwork into a desktop: `/dev/fb0` (`process::mm::do_mmap_fb` maps the
framebuffer into a process) and the raw keyboard-event source (`SYS_GET_KEYEVENT`,
`console::keyevents`), both proven by the Doom port (`external/gpl2/doomgeneric`). Scope: mouse
support (no mouse driver exists, PS/2 or USB), a windowing and compositing model, display-mode
negotiation beyond the boot-time GOP/VBE mode.

### 3.8. v0.9.0: hardware support

Broader real hardware support, porting drivers from Linux and BSD sources with per-driver license
review (GPL and the BSD licenses are not interchangeable with this project's). It is the readiness
gate for running OxideBSD on the owner's Surface Pro as a daily driver: USB keyboard input is done
(the Surface has no PS/2); WiFi/networking and graphics acceleration remain.

### 3.9. v0.10.0: package manager

A package manager. Today every program is built into the image by `build.rs`; nothing is
independently installable. Not designed.

### 3.10. v0.11.0: v1.0.0 preparation

A stabilization and hardening pass before 1.0. Scope not defined beyond §3.11: this is where its
criteria get measured and the leftovers fixed.

### 3.11. v1.0.0: security criteria

Decided 2026-12-28. OxideBSD is not anti-GPL; it is as secure as it can be made. GPL software
(GCC, BusyBox, binutils) is welcome where it is useful. A denial of service is a bug of the same
standing as a crash. The list below is open-ended ("etc."): add to it as the project finds more.

1. **No program can hold up the system.** This covers all of: a process hogging the CPU; a kernel
   hang or deadlock; and an unprivileged user exhausting memory, file descriptors, processes or
   disk. **Root counts**: root must not be able to hold the system up either.
2. **No memory leaks in the kernel, libc or userland.** A leak is a permanent increase in memory
   use that only restarting the machine resolves. Memory that comes back when the process exits
   is not a leak; every kernel resource (frames, heap, descriptors, table entries) must return to
   its baseline once the processes that used it are gone.
3. **Severity.** A leak in an individual process or a daemon is a bug. A leak in the kernel, libc
   or the base userland is a release blocker for 1.0.0.
4. **musl's two accepted stock bugs** (the stale-tid use-after-free in `pthread_*` and the
   async-cancel deadlock) stay accepted: they are not fork-fixed for this criterion. The
   `aio_fsync` hang (a deadlock on `aio_cancel`'s lock in stock musl; nine files in
   `POSIX_KNOWN_HANGS`) is accepted and documented the same way (2026-12-27).

Where each stands (2026-12-28): the syscall fuzzers and the POSIX pilot find hangs and leaks and
what they find is fixed; the leak suspects are listed in `CLEANUP.md` §3 and are unmeasured (an
automatic check that compares the kernel's free frames, heap and descriptors with a baseline
after a workload has fully exited is planned, to confirm or clear them); criterion 1 waits on
v0.5.0. Only criteria that are measured count as met.

Releases from 1.0 on also need one week without a known blocker and an install on real hardware;
a 0.x candidate becomes final when the owner judges it ready (§5.1).

## 4. Unscheduled ideas

Not assigned to a release.

- **uutils.** Replacing some BusyBox utilities with Rust `uutils` was raised and set aside; it is
  not a dependency of the GCC/Clang work.
- **Full `vim`.** `nano` and nvi (OpenVi) are ported; full (non-BusyBox) `vim` is not.
- **`SCHED_SPORADIC`** (POSIX Sporadic Server). Would turn the 13 `_POSIX_SPORADIC_SERVER`-gated
  `sched_setscheduler`/`sched_setparam` conformance files from UNSUPPORTED into tests. Needs an
  extended `struct sched_param` (musl header patch), a per-thread budget and priority state
  machine, and timer-driven replenishment. glibc and upstream musl don't implement it either.
- **OxideBSD/Linux** (raised 2026-10-15, a side project for much later). A Linux distribution
  with OxideBSD's userland instead of GNU's, as Chimera Linux has FreeBSD's: stock musl, the Rust
  `std` programs built for `x86_64-unknown-linux-musl`, Linux back ends for what reads OxideBSD
  kernel interfaces (`kern.ipc`, `procctl`, the msgbuf). It also tests that the userland isn't
  tied to the kernel.
- **OxideBSD's own boot loader** (decided 2026-10-14). Hard requirement: it hands the OS 100% of
  the RAM the firmware lets go -- ACPI-reclaimable memory reclaimed after parsing, and the ~3.7 MB
  missing from OVMF's memory map at 64 MB accounted for. Until then Limine (our fork) stays, with
  `LIMINE_FIRMWARE_RESERVE_MIB` and `memory::reclaim_bootloader_memory` (`RAM_FLOOR.md`).

## 5. Release process

### 5.1. Release candidates

Decided 2026-12-06 and 2026-12-07.

- **The first candidate's gate** is written per release (v0.3.0's is in §3.2). `Cargo.toml`'s
  version becomes `X.Y.Z-rc1`; `uname` and `sysctl` follow it.
- **Master is frozen** from rc1: bug fixes only, no new features. The branch `vX.Y.x` is cut after
  the final release, not before.
- **Each candidate publishes** a GitHub pre-release with the hybrid install ISO, signed SHA-256
  sums, release notes, and a tag on each vendored submodule so the sources of the GPL parts are
  pointed at exactly.
- **When a candidate becomes final.** For a 0.x release, when the owner judges it ready. From 1.0.0
  on, also one week without a known blocker, and an install on real hardware.
- **Official builds** should become verifiably reproducible, so a signed image can be checked
  against its sources. A first step is done: nothing we ship names the build machine's paths
  (`tools/leakscan.sh`, 2026-12-28). Builds are not yet byte-identical.

### 5.2. Toolchain policy

Decided 2026-12-05, in force from the 0.3.0 cycle.

- **Rust:** one stable release per major OxideBSD release, unlocked with `RUSTC_BOOTSTRAP=1` as the
  Linux kernel does (the load-bearing unstable features are `-Z build-std`, `-Z json-target-spec`
  and `-Z panic-abort-tests`). Between majors only that release's point releases are taken. The
  private Rust fork sits on that release's exact commit and rebases at each major. Pinned for
  v0.3.0: 1.101.0. Rust has no LTS of its own; this freeze is ours.
- **Every other dependency** follows the same rule, small ports included (nano, ninja, sudo-rs,
  zstd, OpenVi, Limine, LLVM): one major version per OxideBSD release, point releases between.
  OpenSSL stays on an LTS line (3.5). musl stays on its frozen tag.
- **Why:** toolchain breakage arrives in one planned bump per release, not as drift.
- When a major release is cut, the chosen versions are written down with it.
