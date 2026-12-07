# GCC and GNU binutils: design specification

Status: **implemented** (2026-12-07); accepted 2026-12-06 with the user's answers (§8).
Item 1 of v0.3.0 (`ROADMAP.md` §3.2).

The key words MUST, MUST NOT, SHOULD, SHOULD NOT and MAY are to be interpreted as described in
RFC 2119.

## 1. Motivation

OxideBSD's system compiler is Clang. GCC is the other compiler much C and C++ software expects,
and v0.4.0's glibc port needs it to build at all.

## 2. Sources

| Package | Version | Tree | Verification |
|---|---|---|---|
| GCC | 16.2.0 | `external/gpl3/gcc` (fork of `gcc-mirror/gcc`, shallow) | the tag's signature (Richard Guenther); every file identical to the signed tarball |
| binutils | 2.47 | `external/gpl3/binutils` (import of the tarball) | tarball signature (Nick Clifton) |
| GMP, MPFR, MPC | 6.3.0, 4.2.2, 1.3.1 | `external/lgpl3/*` (imports, unpatched) | SHA-512 against `contrib/prerequisites.sha512` of the signed GCC tree |

Patches are on each fork's `oxidebsd` branch. Between OxideBSD major releases only point releases
are taken.

## 3. The target

The triple is `x86_64-unknown-oxidebsd`.

3.1. binutils: `bfd`, `gas` and `ld` know the OS; `ld`'s emulation is `elf_x86_64_oxidebsd`, the
name `lld` uses, with RELRO, separate code segments, the text relocation check and non-executable
stacks on by default. `-z wxneeded` adds `PT_OXIDEBSD_WXNEEDED` (`0x6f780001`,
`THREAT_MODEL.md` §3.3). Objects stay `ELFOSABI_NONE`.

3.2. GCC: the x86-64 GNU userland definitions with musl's `<stdint.h>` types. The predefined
macros are Clang's: `__OxideBSD__` and `__oxidebsd__`, with `__linux__`, since the C library and
headers are musl's. Headers are not "fixed".

3.3. Defaults: PIE, the strong stack protector, `-march=x86-64` (the permanent baseline,
`README`'s minimum requirements). The compiler's own programs are PIEs bound at load.

## 4. The C++ runtime

`libstdc++` and `libgcc` are **static** (`--disable-shared`): each program carries what it uses,
and only `libc` is shared. **Rationale.** `/lib/libgcc_s.so.1` is LLVM's libunwind, which the
system's Rust programs use; GCC's library of the same name cannot sit beside it without renaming
one. A shared `libstdc++` is listed in `CLEANUP.md`.

Not built: LTO, plugins, OpenMP, the sanitizers, `libatomic`, `libquadmath`, precompiled headers.

## 5. Build

`scripts/build_gcc_toolchain.sh`, run by `build_gcc.rs`:

1. **cross**: binutils and GCC that run on the build host, into `toolchain/gcc`, against musl's
   sysroot.
2. **native**: binutils, then static GMP, MPFR and MPC, then GCC, all running on OxideBSD (build
   and host differ: a Canadian cross), staged into `target/gcc/stage` as `/usr`.

A stage reruns, from empty build directories, when a stamped input (versions, the patched target
files, the script) changes. A fresh checkout's time stamps are in no order, so autotools output is
never regenerated.

## 6. Installation

Everything installs in `/usr`. Dist sets (`distrib/sets/lists`):

| Set | Holds |
|---|---|
| `comp` | headers, C start files and libraries |
| `clang` | Clang, `lld`, libc++ |
| `gcc` | GCC, binutils, `libstdc++` |

`gcc` and `clang` need `comp`; the installer MUST add it when either is chosen. GNU `ar` and
`strings` take the names BusyBox's applets had, so a system without the `gcc` set has neither
until OxideBSD has its own.

## 7. Verification

`tests/gcc_syscall_smoke.rs`, on OxideBSD: C as a PIE, `-static` and `-static-pie`; the C++ checks
of `/usr/share/examples/clang/hello.cpp` under `g++`; ninja rebuilt from `/usr/src/ninja` with
`g++`, and run.

GCC rebuilding itself on OxideBSD is not part of this design.

## 8. Decisions

- 2026-12-06 (user): GCC stays in v0.3.0; full binutils with GNU `ld` (not `lld`); done means C
  and C++ and rebuilding ninja; `/usr`, in a set of its own (licence culture is no reason to keep
  GPL code out: OxideBSD is about security, Rust, writing things from scratch and fun); public
  forks; GMP, MPFR and MPC as small repositories; static `libstdc++` for now; GNU takes `ar` and
  `strings` until OxideBSD writes its own.
- 2026-12-06 (Claude, while the user slept; open to change): the `comp` set, following NetBSD
  and OpenBSD; the hardened defaults of §3.3; the predefined macros of §3.2.
