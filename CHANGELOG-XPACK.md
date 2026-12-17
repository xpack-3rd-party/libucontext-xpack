# Change & release log

Releases in reverse chronological order.

Please check
[GitHub](https://github.com/xpack-3rd-party/libucontext-xpack/issues)
and close existing issues and pull requests.

## 2026-12-17

- 8939b51 update the maintainer notes
- 2a2093e keep the change log in CHANGELOG-XPACK.md
- 39aa609 align the description and the maintainer notes
- ff3a585 top-templates.json: set the permalink name
- 27c9305 regenerate top commons
- d41874d regenerate top commons

## 2026-12-16

- d9d7a2f CHANGELOG: update
- ddfae87 regenerate top commons
- 9c79d2e prepare the next release
- c778942 regenerate top commons
- 2e61064 cmake template: put message() on its own line
- 11f46fd package.json: restore the lost metadata
- 1890484 rename the CMake targets
- b58b170 regenerate top commons

## 2026-12-11

- 581e9ef README-MAINTAINER-XPACK.md: remove a contraction

## 2026-12-08

- 2bcab49 package.json: use npm pack --dry-run

## 2026-11-28

- a3c603c 1.2.0-7
- 33a65dd prepare v1.2.0-7
- e7ea625 makecontext.c: guard -Wpre-c11-compat for Apple clang

## 2026-11-27

- a8a37ab 1.2.0-6
- afbf516 prepare v1.2.0-6
- 6913682 makecontext.c: guard -Wpre-c11-compat with clang 19

## 2026-11-21

- 1edf7bd RAEDMEs update
- dddfd88 empty claude.md
- d890357 cmake copyright cosmetics
- 4d92e8a add #if defined(__GNUC__)

## 2026-09-07

- ace5052 cosmetics xpm packages

## 2026-06-06

- e05e721 copyright update 2026

## 2025-11-20

- be50a6d rename npm-pack

## 2025-10-07

- 7fecfbe update copyright notices

## 2025-08-20

- 402899f 1.2.0-5
- e7d4fbc prepare v1.2.0-5
- e30a5ee silence clang -Wpre-c11-compat for arm64

## 2025-08-19

- 1e375c0 READMEs updates for xpack-development
- 9cc1e4a 1.2.0-4
- 9fc023c prepare v1.2.0-4
- 6d11ff3 package.json add xpm link action
- 4202cfc silence clang -Wpre-c11-compat

## 2023-10-11

- ad67eb0 1.2.0-3
- 69b796a prepare v1.2.0-3
- e2b8151 silence warnings for arm
- 83b70b0 README update
- 4fd8c13 1.2.0-2
- 82bc4f5 prepare v1.2.0-2
- a21bb96 silence warnings

## 2023-07-22

- 137ce2f README updates

## 2023-07-21

- f57b800 README updates
- 58f8f02 README updates

## 2023-07-18

- 62d3579 README update

## 2023-07-14

- 8898226 README updates
- 0548bd2 README update
- e4a4f64 README update
- fe55114 README update
- 2067158 README update
- d1ba044 README update
- ea9f3dc 1.2.0-1
- aafbec5 README update
- add16ee prepare v1.2.0-1
- 3632eb9 package.json: minXpm 0.16.2

## 2023-06-30

- c2a7b91 README update

## 2023-06-26

- d278943 README update

## 2023-06-22

- 301f787 update copyright notice

## 2023-06-16

- dac949b package.json: 1.2.0-1.pre.5
- 83cc621 aarch64: add uc_sigmask_posix
- 1de67ec x86_64: add uc_sigmask_posix
- 4c6e5e4 add libucontext_posix portable support

## 2023-06-13

- 0b4de29 package.json: 1.2.0-1.pre.4
- 3d07c0d x86_64: skip redefining registers
- bcefe7a package.json: 1.2.0-1.pre.3
- 43fec56 common-defs.h: re-enable __clang__ macros
- 163ff4a aarch64: libucontext_sigcontext
- 9c10d8e package.json: 1.2.0-1.pre.2
- 8a8feb2 CMakeLists.txt: arm64 -> aarch64
- e0ff5b7 silence warnings for aarch64
- 86ecdfd package.json: 1.pre.1
- bf56c07 silence warnings on Intel macOS
- 1198810 add CMakeLists.txt for xPack builds

## 2023-06-12

- 41c7305 add CHANGELOG-XPACK.md
- 14aafc7 add README-MAINTAINER-XPACK.md
- 6ec94c5 .vscode/settings.json: ignoreWords
- c171b25 README.md xPack update
- fcebf92 update .gitignore
- 050f8ed add .npmignore
- fef0d1a package.json:  v1.2.0-1.pre

## 2023-05-18

- be80075 meson: support building docs
- 4c2cfc5 libucontext.h: add C++ externs
- 0f625a8 Fix FREESTANDING install target
- 8e1397f Makefile: Make variables Automake-compatible

## 2022-03-24

- 33ff253 Merge pull request 'Fixed empty TYPE(__proc) causing linker issues on 32-bit arm' (#36) from rlcamp/libucontext:arm_linker_fix into master

## 2022-03-23

- 3044c2b Fixed empty TYPE(__proc) causing linker issues on 32-bit arm
- 128e4fd Merge pull request 'arm_hard_float' (#35) from rlcamp/libucontext:arm_hard_float into master

## 2022-03-04

- 5244775 Added note to readme about floating point WIP
- 9abcd8a Added passthrough of FORCE_SOFT_FLOAT and FORCE_HARD_FLOAT Makefile options
- 7bc3e90 Added arm conditional vfp save/restore

## 2022-02-13

- 4dde341 libucontext 1.2
- 6ec3e63 NEWS: mention or1k port
- 69ebc5e README: add or1k
- 0a72eff or1k: add freestanding bits
- 973e614 or1k: add getcontext/setcontext/swapcontext
- 00128f7 or1k: add makecontext and trampoline
- 7fc08a6 or1k: add definitions
- e26a938 build: allow check_libucontext program to be run on its own like the other check steps
- 5d2f30f build: check_libucontext_posix must depend on ${LIBUCONTEXT_SONAME}
- a51dce6 common-trampoline: initialize link pointer to NULL
- a5ed584 build: ensure libucontext_posix.so.1 is cleaned up
- 9943d4f NEWS: prepare for 1.2
- 9403b48 build: use CPPFLAGS instead of CFLAGS for FREESTANDING/EXPORT_UNPREFIXED
- 2c0c0e5 build: only set default CFLAGS if there are none already set
- c8fe721 build: fix linking of libucontext_posix against libucontext
- c50182d build: disable executable stacks

## 2021-12-18

- 55c9142 build: use -shared correctly instead of as linker flag

## 2021-12-01

- 18aa732 CI: also build armv7
- 8215aed add woodpecker pipeline

## 2021-11-14

- 8efa9e8 Merge pull request #34 from Torrekie/master

## 2021-11-13

- 6ddefbb Allow building on Darwin/arm64

## 2021-07-31

- b1b4fe9 Merge pull request #32 from rlcamp/master

## 2021-07-30

- 1e37bf3 Adjusted location within ucontext of saved/restored FP regs for compatibility

## 2021-07-29

- 14d9859 Merge pull request #31 from rlcamp/master
- 06303df Added saving/restoring of bottom 64 bits of d8-d15 per AAPCS64

## 2021-06-04

- ae058b1 add loongarch64 to the supported arch list
- a182fee Add support for Loongarch64

## 2021-05-30

- 0108623 Merge pull request #28 from kraj/master
- a530eed meson: Add option to pass cpu

## 2021-03-09

- 335ee86 libucontext 1.1.
- 4d8abf9 update README a bit
- 7b8f3f6 NEWS for 1.1.
- fb1d203 everywhere: drop _GNU_SOURCE requirement
- 1ad20e0 add riscv32 port

## 2021-03-08

- 464f98a Merge pull request #27 from utmapp/qemu-support-v2
- 9b1d8f0 aarch64: remove usage of FUNC macro for clang
- 5d66c19 x86_64: define reg names if not defined
- f3e1b87 project: move freestanding include headers

## 2021-02-05

- f04d423 Merge pull request #26 from lpereira/armv7l-makefile-fix
- 7823593 Fix ARCH deduction on armv7l when using Makefiles

## 2021-01-09

- 7df60a2 build: fix install of libucontext_posix.a
- b757e12 libucontext 1.0.
- c4b5fed add NEWS for libucontext 1.0
- 63b15f1 set SOVERSION to 1 where appropriate

## 2021-01-08

- 98d7493 meson: bump std level to gnu11, since we use static_assert
- 9affe94 Merge pull request #25 from q66/ppc-no-alias
- f3e0033 meson: remove the subproject-based library checking
- 4801f0b all: mark the trampoline symbol hidden
- 739894e meson: fix build
- efa6464 ppc, ppc64: do not use ALIAS for libucontext_swapcontext
- d592961 build: add meson build
- b190272 aarch64: fix freestanding structure layout when building with clang
- 5546fde aarch64: add static asserts for struct layout
- 09f78dd alias __makecontext too
- fffb550 arm: fix broken FETCH_LINKPTR
- f7eed30 build: guard _GNU_SOURCE define if build system defines it
- 3064ad6 build: use head -n1 when reading VERSION
- 9983d13 build: move version number to file
- d31c95a build: remove -DLIBUCONTEXT_ASSEMBLY
- e423371 mips: use PROC_NAME where appropriate
- 163c11d build: support mach-o ABI
- b6e60b5 include: missing stddef.h include for size_t
- 73d5e10 build: respect EXPORT_UNPREFIXED for libucontext_makecontext
- e459568 common-trampoline: use register keyword to force register allocation
- e1e6508 defs: use register output only for FETCH_LINKPTR
- 638770c x86_64: add static assert verifying memory layout
- 78e880a test POSIX ABI compatibility in libucontext itself, too
- 39a2958 add previous ABI symbols
- 5e6e421 Merge pull request #23 from q66/static-only-fix
- 91c8837 Merge pull request #24 from q66/ppc-fixes
- cf05112 ppc, ppc64: use common ALIAS/FUNC/END macros
- 6026980 ppc, ppc64: tag global symbols as functions
- 03927d4 build: depend on headers for the static target

## 2020-12-12

- d81154a riscv64: port to C trampoline
- 11a4029 riscv64: simplify the context swapping

## 2020-12-11

- 6763b5b README: note which archs support C trampoline

## 2020-12-12

- c986ba3 build: use ARCH=ppc64 by default on ppc64le
- 22b9169 aarch64: move to C trampoline
- afcca79 arm: move to C trampoline
- a6a64b0 build: fix test_libucontext_posix linkage
- 388edbe x86: port to use common trampoline

## 2020-12-11

- 3123bfd gitignore: add a bunch of stuff

## 2020-12-12

- b6542e1 m68k: port to use common trampoline

## 2020-12-11

- b62ecd4 start NEWS for 1.0

## 2020-12-12

- 09d3f81 sh: use new common trampoline

## 2020-12-11

- 2d51d7b x86_64: add common trampoline code written in C, port to it
- 71cbb6a README: note sh architecture is supported

## 2020-12-12

- 5c3ca5a sh: add freestanding bits
- 8d58adb sh: fix up setcontext/swapcontext
- dd7ef8a sh: makecontext: fix stack alignment
- f9a3f65 sh: fix getcontext implementation
- 82f734a sh: makecontext: set up stack pointer in r15

## 2020-12-11

- da3c8d1 sh: add remaining port files
- a42fb86 sh: add plausible swapcontext implementation
- 00261d7 sh: add plausible setcontext implementation
- fd06f42 sh: add first attempt at a getcontext implementation
- 2692ecf sh: defs: define REG_GBR, REG_MACH, REG_MACL
- 42a4fbe sh: add makecontext
- de399eb build: override ARCH to sh on sh4 systems
- 4ea37b1 libucontext_posix: fix build under glibc

## 2020-12-09

- 634145c add libucontext_posix test program
- 04b5520 build: build test_libucontext_posix program

## 2020-12-08

- 2688747 build: make and install libucontext_posix
- ed1e575 libucontext_posix: add some tracing
- 27d8a51 libucontext_posix: add posixly-correct wrapper around libucontext
- 045e622 libucontext 0.13.1.
- 4a91eac Merge pull request #21 from omerfirmak/master
- f2f4656 .pc file should be installed under PKGCONFIGDIR

## 2020-12-07

- f0b5c0f libucontext 0.13.
- 5cf38ae build: add dist/distcheck
- bced874 README: discuss docs/install_docs and DESTDIR
- d64931a build: add install_docs target
- cc2b4da add cooperative threading example
- a52354e build: add docs target
- be5b4c0 add manual page
- 22bd490 libucontext: expand README

## 2020-12-06

- c10cde8 ppc: fix build with libucontext_ namespacing changes
- a04dc12 aarch64: add freestanding port
- f3f52fc arm: add freestanding port
- 7d149e6 mips: add freestanding port
- 20fd2b6 mips64: add freestanding port
- 0c60778 riscv64: add freestanding port
- 50bb943 s390x: add freestanding port
- b33c7df s390x: update makecontext prototype
- da736b6 ppc64: chase API changes related to freestanding stuff
- 131e825 x86: add freestanding port
- 9c0ffd8 x86: fix conflicts with musl headers + freestanding adaptations
- 83a109c update README with status table
- 0566e66 NEWS: not all ports have freestanding yet
- 13f396f note freestanding build support (closes #6, #7)
- 9aef117 x86_64: add freestanding port
- 794b4f9 build: generate libucontext pkg-config file
- 74121df build: install generated headers
- e715cd2 gitignore: add include/libucontext/bits.h
- 1966a6b include: add public libucontext/libucontext.h header
- a8415a0 m68k: add freestanding bits.h file
- c31decc build: use internal definitions to replace things pulled in from ucontext.h
- 40c8016 bits: alias greg_t as libucontext_greg_t in non-freestanding builds
- ef632da build: regenerate libucontext/bits.h as needed
- e2636d5 test program: use libucontext-prefixed symbols
- 0953d71 build: fill in more details for freestanding builds
- 2979186 common: define libucontext_ucontext_t for non-freestanding case
- 11468c3 build: assemble with -DLIBUCONTEXT_ASSEMBLY
- d44eba0 build: add support for freestanding builds
- e65e485 everywhere: rename __swapcontext to libucontext_swapcontext
- 37fe7af everywhere: rename __setcontext to libucontext_setcontext
- 99ed5bb everywhere: rename __getcontext to libucontext_getcontext
- 2f31efa everywhere: rename __start_context to better descriptive libucontext_trampoline
- c693dc6 rename __makecontext to libucontext_makecontext
- fe19127 build: add support for EXPORT_UNPREFIXED=no
- 8b7cefd begin NEWS for 0.13
- 0863bd8 README: note m68k support
- 15ba7b0 m68k: add startcontext trampoline
- 5f6135c m68k: fixups for makecontext
- 22520be m68k: fix register layout off by one
- 89536b1 m68k: add swapcontext

## 2020-12-05

- c462af8 m68k: implement getcontext and setcontext
- 76f1fd7 m68k: add makecontext() implementation
- 5ee9c4e m68k: add register definitions
- a6e7683 riscv64: align ucontext register access with musl 1.2 headers
- 5928947 riscv64: fix PIC-incompatible assembly

## 2020-12-04

- ff858d8 NEWS: add 0.12 changes (forgot to do so earlier)
- b1ea2ae everywhere: use ucontext.h instead of signal.h for pulling in ucontext definitions

## 2020-12-03

- 34472b8 riscv64: chase musl ab3eb89a8b83353cdaab12ed017a67a7730f90e9 changes
- 02470cc build: split CFLAGS/CPPFLAGS correctly

## 2020-05-18

- 938d0d5 README: note riscv64 support
- c339369 NEWS: prepare for 0.11 release
- e11fa34 riscv64: add makecontext() and __start_context() trampoline
- e9308ef riscv64: add swapcontext
- e32eb6e riscv64: implement getcontext/setcontext
- 4d42f48 riscv64: add architectural defines

## 2020-04-12

- 19fa1bb Merge pull request #20 from kraj/master

## 2020-04-10

- b6732f6 Remove using .end directive with clang

## 2020-03-31

- 272d682 Merge pull request #18 from awilfox/master

## 2020-03-30

- 467ee29 x86: Update copyright statement
- e2178de Makefile: Add LIBDIR variable
- e040915 Merge pull request #17 from awilfox/master
- 136ebdf Merge branch 'master' into master
- b784d75 README: drop gcompat mailing list mention
- d7688a4 README: Remove support section
- e786bc9 README: ARCH=mips64 does support N32 ABI in theory
- 1ee8d2f add NEWS for pending 0.10 release
- d7d746f s390x: modernize assembly code
- ef42ad6 s390x: fix makecontext(3) implementation for passing arguments via stack
- f708c95 arm: modernize
- fb27ad6 aarch64: modernize
- b04da78 mips: use REG_OFFSET
- 08e8a41 mips64: use REG_OFFSET

## 2020-03-29

- 3d40ad9 readme: note mips support
- add34dd mips: add MIPS O32 ABI implementation (closes #2)
- 01432ab test: swaps to f1 not main
- d0ccf2f x86: modernize
- d8cfe83 common: use REG_SZ, not SZ_REG in line with mips64 port for REG_OFFSET macro
- 8631580 mips64: use ALIAS() macro for aliases
- e00902b x86_64: modernize implementation
- 2411cdf common: add REG_OFFSET accesso
- c385d69 common: add ALIAS() macro
- fd32a2f common: factor out .ent handling
- 2f4eb16 mips64: factor out frame management macros into arch/common/common-defs.h
- 8536f1f makefile: add include path for arch/common
- 87f58af remove pointless gitignore entries
- 7c60f45 mips64: elide emulation of the magic flag crap glibc does
- e8115eb test: add additional verbosity
- 80a6ca3 add mips64 implementation
- f3a873e test: add additional verbosity

## 2020-03-27

- d696a0b tests: add additional verbosity
- d31eaab update copyright statements, add mailmap
- 5f137a1 Merge pull request #16 from gabrielivascu/master
- 6cfab02 pass LDFLAGS to link step

## 2019-10-22

- acff6c8 Makefile: i386, i686 -> x86

## 2019-04-14

- 0b4f9ec Merge pull request #14 from gabrielivascu/master

## 2019-04-12

- 2e15b38 Makefile: Handle static library at clean/install

## 2019-04-11

- 05cb8ec Merge pull request #13 from gabrielivascu/master

## 2019-04-09

- 9cc1a2c Build static library too

## 2019-04-06

- 7599fe5 Merge pull request #11 from koorogi/ppc-fixes

## 2019-04-05

- 2610c7f ppc32/64: rewrite get/set/swapcontext in assembly
- 90ff633 ppc32/64: update copyright
- 29eac42 ppc32/64: remove unused includes
- edf6987 ppc64: remove unnecessary parentheses
- 40d0775 ppc32/64: correct signature of function parameter to makecontext
- a00a05c ppc64: fix incorrect position of parameters within stack frame
- 8ea5f54 ppc64: fix makecontext with more than 8 parameters
- 55168fc ppc32/64: simplify storage of stack parameters
- b500b05 ppc32/64: don't store uc_link on the stack
- b9bd404 ppc32/64: fix back chain pointer
- b6a9b5e ppc32: fix stack alignment
- cb59e7e test calls to getcontext without makecontext
- 94216c6 test ability to pass 10 args through makecontext

## 2018-07-19

- 6046eb4 Reorder registers in other x86_64 assembler files
- 4f190cc Merge pull request #10 from fabled/master

## 2018-07-18

- 790ed28 fix x86_64 register order for swapcontext

## 2018-02-15

- 7b1a302 README: we support s390x now
- a76df6b arch: add s390x port
- f0741bc build: use -lucontext instead of libucontext.so in linker flags for test program
- f370b25 ppc64: trampoline: cleanups
- f4d92bb ppc: trampoline: cleanups
- 0622245 x86_64: trampoline: do same cleanups as in x86
- ef2fa49 x86: trampoline: fix GOT clobbering, pointed out by fabled

## 2018-02-14

- 556da6c x86/x86_64: getcontext: no need to restore %ecx or %rcx
- 0143bba x86: trampoline: kill textrel
- 70089a4 build: use absolute path for LD_LIBRARY_PATH when testing
- 79415db README: update for 0.1.0
- 0188f29 build: remove test_libucontext on make clean

## 2018-02-06

- 71979e9 arch: ppc64: now working
- 9e5aba6 arch: add ppc64 port does not work yet

## 2018-02-02

- 8ff8bb3 README: note that ppc implementation uses kernel assistance
- f3fe8ea arch: ppc: new port

## 2018-02-01

- 66919bb README: x86 now supported
- c28af03 build: rebuild test program if it is modified
- ee1526c arch: add x86 port

## 2018-01-31

- 54a31e5 test_libucontext: explain the stack poisoning part
- 13283f5 arch: add aarch64 port
- 3f63152 build: add -Iarch/${ARCH} to CFLAGS
- b686d70 build: fix arch detection
- e43fc26 README: we support ARM
- a6dfb59 build: default ARCH to $(uname -m)
- f17103b build: build testsuite with -ggdb3
- 247f304 arch: arm: add armv6+ port

## 2018-01-30

- 0e437d3 add README
- 29225e0 build: add libucontext test program
- da10e5a implement ucontext functions on x86_64

## 2018-01-29

- 6062fc8 don't bother with glibc stuff afterall, kernel defines ABI to use
- f1d1976 add symbols.h
- 816d0fd Initial commit
