---
title: Booting XNU to a zsh Shell on QEMU's Raspberry Pi 4
description: >-
  The second post in a series porting Apple's XNU kernel to Raspberry Pi. We
  write a bootloader in Embedded Swift, add BCM2711 board support to XNU, and
  work from the kernel's first log line up to an interactive zsh session on
  QEMU's raspi4b model.
publishedAt: 2026-12-03 13:50:00-05:00
series: XNU on Pi
tags:
  - xnu
  - kernel
  - raspberry-pi
toc: true
draft: false
authors:
  - name: Tanuj Ravi Rao
    url: 'https://tansanrao.com'
---

This post was supposed to come out in September. The work was mostly done by
the first week of September, and the draft followed soon after. Then classes
started, and the draft sat in my repo while I procrastinated on it for an
entire semester. It's now December, the year is basically over, and I'm finally
hitting publish. So much for the three weeks I gave myself in part 1.

Anyhoo, following my previous post on [XNU Architecture and Build
Overview](https://tansanrao.com/writing/2026/07/xnu-architecture-and-build-overview/),
we're now going to port XNU to a Raspberry Pi 4, as modeled by QEMU.

Originally, this post was supposed to end when XNU printed something to UART
during startup. Then I wanted a shell. Then I wanted a shell that could run
programs. Then I wanted Tab completion and Vim. So this got a little out of
hand.

By the end, we'll have four Cortex-A72 CPUs running XNU, an HFS+ RAM root, a
pile of Apple's open source Darwin libraries built from source, and a zsh
session with completion, job control, Vim, and less. All over QEMU's serial
console. The files disappear on reboot since there's no persistent storage
yet, but we can at least edit them!

I worked on a real Raspberry Pi 5 in parallel, since QEMU's `raspi4b` model
isn't perfect and QEMU doesn't model a Pi 5 at all. To keep the story readable,
this post sticks to QEMU, and the hardware gets its own post in part 3, which
I sat on for just as long and is going up today too. A few fixes that I
actually found on real hardware are folded in here where they make more sense.

These posts are essentially a lab journal, so the missteps stay in. If you just
want the end result, the code is in
[xnu-on-pi](https://github.com/tansanrao/xnu-on-pi) and my [XNU
fork](https://github.com/tansanrao/xnu/tree/xnu-on-pi). I'm not an expert and
I'm sure I'm making things harder for myself in places, so if you have feedback,
advice or criticism, I'd love to hear it. [Send me an
email](mailto:email@tansanrao.com)!

## A bootloader in Embedded Swift

Quick little aside: I've been slowly transitioning to Swift as my general
purpose language of choice, mainly because working with Rust seems to break my
brain and writing Swift is nicer in my opinion. I recently discovered that
Embedded Swift is a thing, so the bootloader for this project is written in
Embedded Swift. What could possibly go wrong?

The first version only needed to print a greeting over UART and check that QEMU
passed a plausible device-tree pointer in `x0`. I used swiftly to install the
`main-snapshot-2026-08-30` toolchain and targeted `aarch64-none-none-elf`. The
[startup
assembly](https://github.com/tansanrao/xnu-on-pi/blob/617f2971368d65fda397296580559c73dbd2c949/loader/start.S)
parks cores 1–3, clears BSS, sets up a stack, and calls into
[Swift](https://github.com/tansanrao/xnu-on-pi/blob/617f2971368d65fda397296580559c73dbd2c949/loader/Loader.swift),
which pokes the PL011 UART through `_Volatile` and checks the FDT magic. The
[linker
script](https://github.com/tansanrao/xnu-on-pi/blob/617f2971368d65fda397296580559c73dbd2c949/loader/linker.ld)
places everything at `0x80000`, where the Pi expects a kernel.

The first build didn't link because of a function I had never seen before. Embedded Swift
emits its runtime alongside our code, including a `swift_clearSensitive` routine
whose byte-zeroing loop LLVM helpfully turns into a call to `memset`. We don't
have a `memset`. Compiling with `-Xfrontend -function-sections` puts each
function in its own ELF section, so the linker's `--gc-sections` can throw the
unused routine away along with its unresolved reference.

With the [BCM2711 DTB from Raspberry Pi's firmware
repository](https://raw.githubusercontent.com/raspberrypi/firmware/bc19d1925e9b84ac70caa396e23ef568f28d09f0/boot/bcm2711-rpi-4-b.dtb),
`make run` boots the loader in QEMU's `raspi4b` model and prints the greeting.
That's all we need before turning to XNU.

## Building XNU for a board Apple never made

The source I'm working with is `xnu-12377.101.15`, paired with the 26.5 KDK
(`KDK_26.5_25F71`). Before adding a new target, I wanted to know my build
environment could produce a kernel for a device Apple supports. My host
is on the macOS 27 beta with Xcode 27, which makes for a slightly cursed
combination:

```text
XNU source: Darwin 25 generation
KDK:        Darwin 25.5
SDK/Clang:  Darwin 27 generation
```

I picked `DEVELOPMENT ARM64 T8101` as the baseline, since it uses the older
arm64 startup path rather than the new SPTM one, which is closer to what we
need. Getting there took several rounds of building `AvailabilityVersions`,
installing XNU's headers into the SDK, and building libdispatch's
`libfirehose_kernel` archive for the kernel to link against. Xcode 27's clang
also brings new warnings that the older source promotes to errors
(`-Wreserved-identifier`, `-Wunused-but-set-variable`, and four others), so
those get turned off. After that, T8101 builds, and any failure from here on is
entirely our fault.

### Adding a BCM2711 target

The first goal was the bare minimum: a kernel that boots far enough for
`kprintf` to reach the UART. That meant a new `BCM2711` machine configuration
built with `-mcpu=cortex-a72`, plain `arm64` rather than XNU's default `arm64e`,
the generic ARM timer and PL011 drivers, and none of the Apple-only pieces like
SPTM, Exclaves, or Tightbeam. Here's the
[commit](https://github.com/tansanrao/xnu/commit/ca29a30248c087db814772a9f43ea4343ca40a8c).

My first mistake was creating `config/MASTER.arm64.bcm2711`, which looked like
the natural place for SoC configuration. XNU's `doconf` picks *one* matching
master file instead of merging them, so for now the BCM2711 branches went into
the existing platform master. (We'll come back and write a complete standalone
one later.) The second tempting shortcut was XNU's broad `nos_arm_asm` and
`nos_arm_pmap` feature groups. The names sound like "the public generic
implementation", but they also pull in files Apple hasn't released. So instead
we added a `bcm2711_arm` group with only what we need.

Then came the places where XNU assumes it's on Apple Silicon. The startup
assembly wants to apply Apple CPU tunables to HID registers a Cortex-A72 doesn't
have, so on BCM2711 `APPLY_TUNABLES` does nothing. The pmap code references
private SART, UAT, and IOMMU support, which gets excluded or stubbed. And there
was a real CPU compatibility issue: two lock routines in `commpage_asm.s` use the
ARMv8.1 `casa` instruction, but the Cortex-A72 doesn't have ARM LSE. The
BCM2711 versions use an exclusive load/store loop instead:

```asm
// Try to grab the lock
#if defined(BCM2711)
1:	ldaxr	w10, [x3]
	cbz	w10, 2f
	clrex
	mov	x0, #-1
	b	Ltrylock_enqueue_exit
2:
	stxr	w12, w11, [x3]
	cbnz	w12, 1b
	b	Ltrylock_enqueue_success
#else
	casa	w10, w11, [x3]
	cbz		w10, Ltrylock_enqueue_success
#endif
```

After that, the kernel linked. Run from the xnu checkout:

```bash
make build \
  SDKROOT=macosx \
  KDKROOT=/Library/Developer/KDKs/KDK_26.5_25F71.kdk \
  TARGET_CONFIGS='DEVELOPMENT ARM64 BCM2711' \
  BUILD_LTO=0 \
  MAKEJOBS=-j8 \
  HOST_CC='/Applications/Xcode-beta.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang -I'"$PWD"'/../AvailabilityVersions/obj' \
  OTHER_CFLAGS='-Wno-missing-include-dirs -Wno-reserved-identifier -Wno-unused-but-set-variable -Wno-pointer-to-int-cast -Wno-void-pointer-to-int-cast -Wno-implicit-int-float-conversion -Wno-gnu-folding-constant' \
  OTHER_CXXFLAGS='-Wno-missing-include-dirs -Wno-reserved-identifier -Wno-unused-but-set-variable -Wno-pointer-to-int-cast -Wno-void-pointer-to-int-cast -Wno-implicit-int-float-conversion -Wno-gnu-folding-constant'
```

Use `make build`, not `make all`. `all` also runs `check_all_exports`, which
looks for symbols a real Apple build would have and ours deliberately doesn't.

## Pretending to be iBoot

On a Mac, iBoot loads XNU and hands it a description of the machine. Here, that
job falls to our loader. To avoid filesystem shenanigans, the kernel Mach-O gets
embedded straight into the loader image with `.incbin`. At startup, the Swift
side walks the Mach-O's `LC_SEGMENT_64` commands, copies each segment to its
physical destination, and pulls the entry point out of `LC_UNIXTHREAD`.

Then it has to describe the machine the way XNU expects. XNU doesn't read a
normal flattened device tree. It wants Apple's own packed format, with Apple's
property names, so the loader builds one from scratch:

```text
device-tree
├── chosen
├── cpus
│   └── cpu0
├── arm-io
│   └── uart0
└── defaults
```

That tree describes memory, the boot CPU, the timer, the BCM2711 peripheral
window, and the PL011. Next to it, the loader fills in XNU's ARM64 `boot_args`:
the physical-to-virtual relationship, how much memory XNU manages, where the
device tree is, and the command line. Finally, the startup assembly drops from
EL2 to EL1 and jumps to the kernel with `boot_args` in `x0`.

The first two crashes were both unaligned stores, from two different directions.
Apple's device tree aligns property values to four bytes, so a 64-bit value may
be four-byte aligned but not eight, and with the MMU still off, Swift's typed
`UInt64` store faulted. Fine, write those one byte at a time. The second one was
sneakier. I copied the `boot_args` command line byte by byte, and under `-Osize`
LLVM recognized the loop and turned it into a single 128-bit SIMD store. The
command-line field sits at offset 108, which is only four-byte aligned, so that
faulted too. A quick `@_optimize(none)` on the function made it go away.

Apparently, this is the kind of shit I signed up for when I said, "Let's write the
bootloader in Swift." Oh well.

### The MMU turns on and everything disappears

With those fixed, the loader printed:

```text
Entering XNU at EL1.
```

And then nothing. We've successfully handed off our ability to print errors to
something that cannot yet print errors. Wonderful.

The board configuration used 16 KiB pages, because that made the inherited
macOS address-space layout compile. I forgot to check one teeny tiny thing: the
Cortex-A72 doesn't support 16 KiB pages. Switching to 4 KiB tables tripped a
static assertion about the commpage overlapping user space, because the target
still had macOS's user address limit. Using the smaller embedded limit fixed
that, and the next boot failed somewhere new. This time the kernel was linked at
`0xfffffe0007004000`, outside what its 4 KiB bootstrap tables could reach. The
board needed the embedded (iOS-style) layout instead:

```make
ARM64_LARGE_MEMORY = 0
ARM64_PLKSEG_ADDR  = 0xfffffff004004000
ARM64_LINK_ADDR    = 0xfffffff007004000
```

Now instructions were being fetched, but execution appeared to hit a `brk` at
the start of `arm_init`. Looking at the Mach-O, that address held a perfectly
ordinary stack adjustment. The `brk` was exactly `0x4000` bytes further on.

XNU's early page tables map the kernel with 2 MiB blocks, and its Mach header is
linked `0x4000` bytes into one of those blocks. I had copied it to the nicely
aligned physical address `0x02000000`, a different offset within the block, so
every virtual address translated `0x4000` bytes off. Loading the header at
`0x02004000` made the offsets agree:

```swift
private let kernelPhysicalBase: UInt64 = 0x0200_0000
private let kernelHeaderOffset: UInt64 = 0x4000
private let kernelPhysicalAddress: UInt64 =
    kernelPhysicalBase + kernelHeaderOffset
```

Three smaller device-tree details followed in the remaining failed boot
attempts:

- `/chosen/memory-map` must exist, even if it's empty.
- `boot_args` has to give the device tree's address as a kernel *virtual*
  address. A physical one works until XNU tears down the early identity mapping.
- The tree said DRAM started at zero, and XNU uses zero to mean "`gDramBase`
  isn't initialized yet". I moved DRAM to start at `0x02000000`, which reserves
  the first 32 MiB for the loader. This shortcut will come back to bite us for
  sure.

And then:

```text
Darwin Kernel Version 25.5.0: ...
pmap_startup() init/release time: 26186 microsec
vm_page_bootstrap: 127242 free pages, 1782 wired pages
VM bootstrap: 73 maps, 256 entries and 64 nodes available
```

That's XNU, in its own virtual address space, printing through its own PL011
driver, success! Then the very next thing it did was panic.

## A Raspberry Pi with Mac-sized problems

The panic was in `kmem_range_init()`, where XNU reserves its kernel
virtual-address ranges. One of them was asking for 128 GiB for zones, and the
available hole was about 45 GiB. We had an embedded address-space layout
combined with macOS-sized reservations. XNU already has embedded policies for
both the zone map and the compressor pool, and selecting them brought the
total down to about 28.7 GiB, which fit fine.

The page-size mismatch wasn't done with us either. `arm_init.c` separately picks
a 16 KiB *VM* page on arm64 machines with more than 1 GiB of RAM, so our board
had 4 KiB hardware pages but a 16 KiB VM page, and a page-table update tripped
over the difference. Making the VM page match the hardware page took the
free-page count from roughly 127,000 to 503,000, which is more inline with what
I expected.

Then an undefined instruction in `__firehose_buffer_tracepoint_reserve`. I had
already removed LSE instructions from XNU's own code, but the separately built
`libfirehose_kernel.a` was still a generic macOS arm64 archive with an ARMv8.1
compare-and-swap in it. Rebuilding it with `-mcpu=cortex-a72` fixed that.

Then an assertion while laying out the boot logo on a framebuffer of size zero,
because don't have a framebuffer. Fortunately there's a boot argument for that:

```text
debug=0xa serial=1 -noprogress
```

With the graphics career of our serial console brought to an early end, IOKit
could finally tell us the real problem:

```text
Unable to find driver for this platform: "device-tree".
```

## Teaching IOKit about the board

IOKit starts by matching a platform expert for the root of the device tree, and
none of Apple's know what to do with ours. So I added `BCM2711PlatformExpert`, a
subclass of `IODTPlatformExpert` that publishes the CPU and device nubs and
provides the board operations XNU calls. It matched, started, returned success,
and then the boot hung anyway.

### The timer works, so why is nothing waking up?

XNU had programmed the ARM virtual timer, but nobody had connected interrupts. A
deadline that expires doesn't help if the interrupt never reaches the kernel.
QEMU's BCM2711 has a GIC-400 interrupt controller, with the timer on PPI 27, so
the early platform code now maps the GIC and installs an IRQ handler that
acknowledges the interrupt, passes the timer to `rtclock_intr()`, and signals end
of interrupt.

The first attempt acknowledged special INTID 1022 instead of 27. QEMU's GIC has
no Security Extensions and shows the Secure view of the registers, and with our
timer in Group 1, the acknowledge register wouldn't hand it over until `AckCtl`
was set. With that configured, a temporary panic in the handler confirmed the
first real timer interrupt. For once, the panic was the desired output.

The next hang was different: interrupts kept arriving, but the bootstrap thread
was asleep in `ml_wait_max_cpus()`, waiting for the platform expert to say CPU
discovery was finished. That was just one additional function call:

```cpp
const unsigned int max_cpus = ml_get_max_cpu_number() + 1;
ml_set_max_cpus(max_cpus);
```

### Waking the other three cores

A device-tree node isn't enough to start a CPU. XNU wants an `IOCPU` object
whose methods can actually start and signal that processor. On the Pi 4, the
secondary cores sit in a spin loop watching a release address, so
`BCM2711CPU::startCPU()` writes XNU's reset entry into the core's slot and sends
an event. Each core then sets up its own banked GIC registers, and SGI 0 carries
XNU's inter-processor interrupts. The [platform
expert](https://github.com/tansanrao/xnu/blob/0c7ff3823a5e7bc45a6a703fb9484691bfa7b1da/iokit/Kernel/arm/BCM2711PlatformExpert.cpp)
and [CPU
driver](https://github.com/tansanrao/xnu/blob/0c7ff3823a5e7bc45a6a703fb9484691bfa7b1da/iokit/Kernel/arm/BCM2711CPU.cpp)
are in the fork.

## Filling in other Apple dependencies

Up to here, the target inherited `MASTER.arm64.MacOSX` and switched off what it
couldn't use with a growing pile of `#if`s. Remember the standalone
`MASTER.arm64.bcm2711` from my first mistake? It's back, this time as a complete
configuration: Mach, BSD processes, VM, IOKit, devfs, ttys, and the memory-disk
device, and no networking. The build still uses the macOS SDK, but the kernel
itself is configured as plain Darwin.

That got BSD startup far enough to complain:

```text
pthread kernel extension not loaded (function table is NULL)
```

On a Mac, the kernel half of pthreads lives in a separate kext, loaded from a
kernel collection that we don't have. So I compiled Apple's libpthread kernel
sources into a static archive and registered it from an early startup hook,
before XNU seals the callback table. A real kext gets its own link namespace and
a static archive doesn't, so pthread's private globals `pthread_kern` and
`current_uthread` collided with XNU's and had to be renamed at compile time.

Crypto had the same problem: XNU calls through a table that corecrypto normally
fills in. corecrypto's source is only licensed for validation, not for what i'm
trying to do, so it was time for some vibecoded slop to enter the codebase. The
kernel now has a `CONFIG_CRYPTO_BEARSSL` option, where a small adapter registers
a BearSSL HMAC-SHA256 DRBG through XNU's normal `register_and_init_prng()` and
implements the SHA-1 and SHA-2 functions XNU calls. A host test checks the
adapters against CommonCrypto, 720 comparisons in all, Codex, we thank you for
your service.

## From root filesystem to PID 1

With pthread and crypto present, BSD startup got to:

```text
Waiting on <dict ID="0"><key>IOProviderClass</key><string ID="1">IOMedia</string><key>Content</key><string ID="2">Apple_HFS</string></dict>
```

XNU wants a root filesystem. Before that, I wanted a console I can type into.

### Making the console listen

So far, the GIC handler only knew about the timer and SGI 0 and panicked on
anything else. I added a proper IOKit interrupt controller and a small serial
shim, so the UART's receive interrupt (SPI 121) wakes XNU's serial keyboard
thread, which feeds bytes into the normal tty path:

```text
PL011 RX → GIC → serial IRQ shim → serial keyboard thread
         → cons_cinput → tty line discipline → blocked console reader
```

The controller's self-test also found a bug in QEMU. It set PPI 20 pending on
all four CPUs, cleared it on CPU 0, and found it gone on the other three as
well. Per-CPU interrupts are supposed to have per-CPU pending bits, but QEMU's
`GICD_ICPENDR` handler clears every CPU's copy, with a comment in the source
wondering whether that's right. I didn't do anything about it but it's sitting
on my "things to work on when you need to procrastinate on research" list. The
test prints a warning instead, and `bcm2711-gic-strict=1` makes it fatal if this
runs on real hardware.

### Embedding an HFS+ root

The root filesystem is an HFS+ image, embedded in the loader just like the
kernel. The loader copies it to just after the kernel and tells XNU where it is
through a `RAMDisk` property under `/chosen/memory-map`. With `rd=md0` on the
command line, XNU creates a memory disk from it. HFS itself is another separate
Apple repository, so it gets the pthread treatment: built into a static archive
and registered after VFS starts.

All of this has to fit below the 32 MiB line where the kernel starts, and the
linker script asserts it so I don't have to remember. Physical memory now looks
like this:

```text
0x00080000  loader code and data
            embedded kernel Mach-O        (source copy)
            embedded HFS+ image           (source copy)
            loader BSS and stack
            ── must end below 0x02000000 (linker assertion) ──
0x02000000  start of XNU-managed RAM
0x02004000  kernel Mach header and segments
            HFS+ RAM disk (md0)
            Apple device tree
            boot_args                     ── topOfKernelData ──
            free memory for XNU's VM
```

### A static PID 1

The first `/sbin/launchd` wasn't launchd at all. It was a tiny static ARM64
program using raw syscalls, with no dyld and no libc. It answers one question:
can XNU mount the root, start the first process, drop to EL0, and handle its
syscalls? If it can't, digging through this stub is easier than libc. 

On the way there, an intermittent failure showed that a secondary CPU could
register with IOKit before CPU 0 had, then send an IPI through a null CPU object.
Publishing a resource once CPU 0 registers, and making the others wait for it,
fixed the ordering. Then:

```text
BSD root: md0, major 1, minor 0
hfs: mounted XNURoot on device b(1, 0)
```

and the static probe printed its pass line. We have a userspace process. It
isn't doing much, but we can fix that.

## Hello world needs a Darwin runtime

A dynamically linked hello world needs two builds of the same sources. dyld
runs before any library is loaded, so it links its own static copies of libc,
pthread, and libplatform. The process gets the normal dylibs, which libSystem
initializes in a specific order. All of them came from the macOS 26.4 source
release, the one that shipped this XNU version.

Apple's source drops don't quite build as published. `dyld-1376.6` is missing a
definition of `DYLD_EXCLAVEKIT_UNAVAILABLE` and wants internal SDK headers.
libplatform ships its xcconfigs without an Xcode project. libdyld includes
`Fixup.h`, but the file in the release is called `Fixups.h`. The [runtime
makefile](https://github.com/tansanrao/xnu-on-pi/blob/617f2971368d65fda397296580559c73dbd2c949/support/runtime.mk)
records the build order, so I don't have to dig through my shell history. Codex, thank you for your service again.

The most confusing failure was about names. Without `XNU_PLATFORM_MacOSX`
defined, the raw `sys/cdefs.h` picks a different symbol-naming scheme, so libc's
C wrappers and the generated syscall assembly disagreed about what every
function was called. The libraries also depend on each other in circles, so you
can't link them one at a time in a neat line. The [link
script](https://github.com/tansanrao/xnu-on-pi/blob/617f2971368d65fda397296580559c73dbd2c949/support/link-runtime.py)
derives temporary interfaces from the built archives and links repeatedly until
every export resolves. The first runtime settled at 293 exports after three
passes.

After that, dynamic exec reached dyld and libSystem, then died in malloc.
`CONFIG_XZONE_MALLOC` was off, but libmalloc's ARM64 policy picked the xzone
allocator anyway. Making it respect "not compiled in" let it fall back to the
magazine allocator. And then, finally, dynamic hello world printed.

Hello world proves very little, so I had Codex write an [ABI
probe](https://github.com/tansanrao/xnu-on-pi/blob/617f2971368d65fda397296580559c73dbd2c949/userspace/abi-probe.c)
that works through eight stages: raw syscalls, dyld and libSystem, malloc and
TLS, pthreads, fork/exec with a deliberate memory fault, signals on an alternate
stack, pipes and descriptor inheritance, and commpage time. The first full run
passed all eight, then ran 1,024 fork/exec/wait cycles across the four CPUs.
(Real hardware would later show that this test wasn't as thorough as it
looked. More on that in part 3.)

## A real shell

### The launchd detour

With processes and dynamic libraries working, PID 1 should start a shell and
restart it when it exits. Learning how Apple does things was the whole point, so
I started with Apple's launchd. The current one depends on private XPC
interfaces, so I went back to `launchd-258.25` from before XPC.

Turns out, getting an ancient launchd to work when most of your platform isn't
set up yet is a very bad idea. It wanted sockets, which meant switching the
network stack back on. It wanted Mach bootstrap ports to survive fork correctly, account records, and a
writable root. I let Codex grind on it for a while, and it did eventually get a
supervised shell, but by then I'd lost track of what it was doing and why. So I
ripped launchd out.

One fix from the detour stayed. A test that typed commands quickly got them back
scrambled, and that had nothing to do with launchd: XNU started serial input
early in `kminit`, then started it again after `bsd_init`, so two threads were
draining the same FIFO. A one-time guard fixed it.

### /etc/rc and a small init

The replacement is
[`init.c`](https://github.com/tansanrao/xnu-on-pi/blob/617f2971368d65fda397296580559c73dbd2c949/userspace/init.c),
which still lives at `/sbin/launchd` because that's the path XNU execs. It runs
`/bin/sh /etc/rc start` and then supervises a console shell. Each shell gets a
fresh session on `/dev/console`. If it keeps dying, init relaunches it at most
once every two seconds. If startup fails, you get a recovery shell. And PID 1
never exits on an error, because XNU panics when it does. Shutdown works by
dropping a request file in `/var/run`, since XNU doesn't let user processes
signal PID 1. Without launchd, nothing needs sockets anymore, so networking
went back off.

### zsh, Vim, and less

From the same source release: zsh 5.9 with its line editor and completion
modules linked in, ncurses, a "tiny" Vim, less, and 41 utilities from Apple's
`*_cmds` projects. The first zsh boot refused to trust its own completion files,
quite reasonably, since they were owned by my Mac's UID instead of root. Startup
now fixes ownership first.

The staged files came to about 14 MiB, mostly completion functions, which didn't
fit the 8 MiB image. A 32 MiB image hit the linker's 32 MiB assertion, since the
source copy of the image lives below that line too. 16 MiB fits, after trimming
completions down to the commands that are actually installed. Process
substitution needed `/dev/fd`, so fdesc went into the kernel. `stty rows 40 cols
120` failed because the console's ioctl handler rejected `TIOCSWINSZ`, and
forwarding it to the generic tty code fixed that.

### Ctrl-C works, until it doesn't

Manual testing looked good. Line editing worked, jobs could be stopped and
resumed, Ctrl-C interrupted things. Then a stricter test Codex wrote typed half
a command *after* a stop/bg/fg/interrupt sequence and pressed Ctrl-C, and the
shell sometimes ignored it.

Adding input delay didn't help. Temporary logging in zsh showed SIGINT stuck in
the blocked signal mask after job control. The same zsh build on macOS didn't do
this, so I went looking in the kernel, and the trail led to `sigsuspend`.

When a child stops, the kernel wakes the parent *before* it posts SIGCHLD. So
the parent, sleeping in `sigsuspend`, can wake up with no signal pending. Our
XNU returned `EINTR` anyway, without restoring the caller's original mask, and
zsh's temporary mask with SIGINT blocked stayed in place. Logging changed the
timing enough to hide the failure, because of course it did.

The fix i picked is to go back to sleep when nobody actually sent a signal, both in
[`sigsuspend` and its
continuation](https://github.com/tansanrao/xnu/blob/0c7ff3823a5e7bc45a6a703fb9484691bfa7b1da/bsd/kern/kern_sig.c#L861-L900):

```c
static int
sigcontinue(int error)
{
	/* stop() wakes the parent before posting SIGCHLD. A plain event wakeup
	 * must not return to user space with the sigsuspend mask still active. */
	while (error == 0) {
		error = tsleep0((caddr_t)current_proc(), PPAUSE | PCATCH,
		    "pause", 0, sigcontinue);
	}
	unix_syscall_return(EINTR);
}
```

A regression test with pending signals, delayed signals, and a stopped child
fails on the old kernel and passes on the new one. We started this section
wanting Tab completion and ended up fixing a kernel signal wait, which I suppose
is this project working as intended.

## Working with Codex

In part 1, I said I'd write about using LLMs as part of this. For this post, the
LLM was OpenAI's Codex, working interactively.

Most of its time went to reading. XNU is enormous, and "where does
`/chosen/memory-map` get asserted?" or "why would this register read return 1022
instead of 27?" is the kind of question Codex answers well, using the source,
the Arm manuals, and QEMU's code. It also kept a lab journal for every step:
what we tried, what the log showed, what we concluded, and which images were
tested. Those notes are most of the reason I could write this post at all. It
wrote a lot of the scaffolding I didn't want to write: the console and ABI test
harnesses, the source-lock checker that keeps every Apple project on the same
release, and the audit scripts for the runtime.

The decisions were mine. Choosing BearSSL over corecrypto, rewriting `/etc/rc`
instead of launchd, what goes into a release and what stays out: those were
calls I made after reading the code with Codex. I'm sure Codex at that time was
capable of doing this entirely on it's own with a "Build XNU on Pi, make no
mistakes!", but the point of this exercise was to learn and me being in control
every step of the way did teach me a lot. 

The launchd detour is the one place where it was more annoying than useful. It
kept making progress, one dependency at a time, and every fix was reasonable on
its own. But I stopped understanding the system it was building, and that was
the opposite of why I started this project. When the work is mostly "make this
large, unfamiliar thing run", an agent will happily keep going long after it
should stop and ask whether the thing is worth it.

## Where this leaves us

What doesn't work yet: networking (compiled out), persistent storage (it's a
16 MiB RAM disk), any display, kexts (everything is linked statically), logins,
locales other than C, and most of shell_cmds, including `find` and `xargs`.

To build it yourself, with the kernel build environment described above set up:

```sh
make -f support/console.mk all
make -f support/console.mk root
make -C loader BOARD=bcm2711 TEST_ENTROPY=1 \
  ROOT_IMAGE=../build/root/console.hfs run
```

`TEST_ENTROPY=1` is there because QEMU doesn't model the Pi's hardware random
number generator, so the QEMU build boots with an insecure test seed and prints
a warning saying so. Part 3 covers integrating the real one.

| Component | Version |
| --- | --- |
| Kernel | `xnu-12377.101.15` plus the port ([fork](https://github.com/tansanrao/xnu/tree/xnu-on-pi)) |
| KDK | 26.5 (`25F71`) |
| Runtime | `dyld-1376.6`, `Libc-1752.100.10`, `Libsystem-1356`, `libmalloc-812.100.31`, `libplatform-375.100.10`, `libpthread-539.100.4` |
| Kernel components | `hfs-715.100.10`, `libdispatch-1542.100.32` (firehose only), BearSSL |
| Userland | `zsh-118` (zsh 5.9), `ncurses-79`, `vim-167`, `less-50`, `shell_cmds-329`, `file_cmds-479`, `text_cmds-199`, `adv_cmds-237`, OpenLibm 0.8.7 |
| Host tools | Xcode 27 beta, Swift `main-snapshot-2026-08-30`, QEMU 11.1.4 |

The Apple components come from
[apple-oss-distributions](https://github.com/apple-oss-distributions) under
their own licenses, mostly the APSL 2.0. BearSSL is MIT licensed. 

## Conclusion

In part 1, I traced the path from `_start` to `load_init_program()` on paper.
This time we followed it for real, with a loader, a board port, a filesystem,
and enough Darwin to run zsh. Most of the bugs came down to the order in which
things happened. pthread had to register before XNU sealed its callback table.
The other CPUs couldn't register before CPU 0 had. DRAM couldn't start at the
address XNU uses to mean "not set yet". And libc and the syscall stubs had to
agree on `XNU_PLATFORM_MacOSX` before they'd agree on symbol names.

Next up is a real Raspberry Pi 5, which has a few strong opinions about the
assumptions QEMU let us get away with. More in [part
3](https://tansanrao.com/writing/2026/12/xnu-on-real-raspberry-pi-5/)!
