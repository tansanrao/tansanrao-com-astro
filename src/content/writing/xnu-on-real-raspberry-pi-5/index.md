---
title: Bringing XNU Up on a Real Raspberry Pi 5
description: >-
  The third post in a series porting Apple's XNU kernel to Raspberry Pi. We take
  the kernel that boots to zsh under QEMU onto a real Raspberry Pi 5, and find
  out how much QEMU had been letting us get away with.
publishedAt: 2026-12-03 13:55:00-05:00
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


At the end of [part 2](https://tansanrao.com/writing/2026/12/xnu-booting-to-zsh-on-qemu-pi4/),
XNU booted on QEMU's model of a Raspberry Pi 4 and dropped into a zsh shell.
QEMU is very forgiving though. It has no caches to get out
of sync, no firmware that owns half the interrupt controller, and no chip
revisions. This post is about putting the same kernel on a real Raspberry Pi 5,
which has all three.

Part 2 already covered most of the software. This one is shorter and sticks to
what only showed up on hardware. It took thirteen SD card images to get from
the firmware to a shell you can type into, and two of the worst bugs turned out
to be mistakes in how I was looking for bugs.

## What changes on a Pi 5

QEMU doesn't model a Pi 5, which is why part 2 targeted the Pi 4's BCM2711. My
board is an 8 GiB Pi 5 with a BCM2712. For XNU, that means a Cortex-A76 instead
of an A72, peripherals above `0x10_0000_0000`, secondary CPUs started through
Arm's Trusted Firmware (BL31) with PSCI calls instead of a spin table, and RAM
split into three banks.

The feedback loop is a Raspberry Pi Debug Probe on the UART header, `screen` at
115200 baud, and an SD card. Build an image, write the card, power on, read the
serial port. No debugger, no JTAG. When nothing comes out, you learn nothing,
good old print statement debugging.

The loader now reads the firmware's device tree for memory and devices instead
of assuming them, and `config.txt` pins that device tree at 256 MiB
(`device_tree_address=0x10000000`), so the firmware can't drop it somewhere the
loader would overwrite. A diagnostic mode prints what the loader found before
starting XNU:

```text
Firmware entry EL: 0x0000000000000002; loader running at EL1 with identity MMU
RAM 0x0000000000000000 + 0x000000003fc00000
RAM 0x0000000040000000 + 0x00000000c0000000
RAM 0x0000000100000000 + 0x0000000100000000
XNU usable 0x0000000002000000 + 0x000000003dc00000
PSCI version: 0x0000000000010001
```

XNU's early memory code wants one contiguous range, so for now it gets the first
bank above 32 MiB, about 988 MiB. The other 7 GiB sit there unused.

## The GIC belongs to someone else

The Pi 5 has the same GIC-400 interrupt controller as the Pi 4, just at a 64-bit
address, so the BCM2712 port started as a copy of the BCM2711 code. The first
image got into XNU and failed its own sanity check:

```text
BCM2712: invalid banked GIC state on CPU 0 target 0x1
```

QEMU's GIC has no Security Extensions, so in part 2 XNU could configure
everything, including which group each interrupt belongs to. The Pi 5's GIC
has them, and BL31, running in the secure world, has already assigned the
groups. From non-secure EL1, those registers aren't ours. Dropping the check
and the writes got past this nag.

## "cpu 1 failed to boot"

The next image registered all four CPUs with IOKit and then:

```text
panic: cpu 1 failed to boot for the first time, waited 1 seconds
BCM2712PlatformExpert: requesting PSCI system reset
```

On the Pi 5, XNU asks the firmware to start a core with PSCI `CPU_ON`. The
firmware starts it at EL2, so a small trampoline in the loader drops it to EL1
and jumps into XNU's reset vector. That code runs with the MMU and caches off,
and looks the core up in a table called `CpuDataEntries`.

`CPU_ON` returned success, so where did the cores go? With no debugger, Codex
added breadcrumbs: single characters written straight to the UART at each step,
`P` and `E` from the trampoline, then `R`, `D`, `F`, `S` through the reset
vector. Three cores and the boot CPU all writing to one UART at once made for
some memorable output:

```text
BCPERD2712CPU: PSCI CPU_ON MPIDR 0x300 entry 0x80024 context 0x2454000 returned 0
BCM2712CPU: registered CPU 3 (MPPERDIDR 0x300)
```

`PERD` every time, never `F`. Every core reached XNU's reset vector and then
failed to find itself in the table.

A core with its caches off reads RAM directly, so anything the boot CPU wrote
that was still sitting in its cache would be invisible. That was the right
idea. What we did with it wasn't. First we cleaned the cache before starting
the cores: still `PERD`. Then we decided the table pointer itself was unusable
and computed the address directly. Then we decided Apple's lookup didn't suit
the board and indexed the table by core number.

Then Codex read the compiled kernel instead of the source:

```asm
_flush_dcache:
    dsb sy
    ret
```

That's the whole function. It's supposed to write cache lines back to memory,
and it's a barrier and a return. The board header, copied from the Pi 4 config,
defined `__ARM_COHERENT_IO__`, which tells XNU cache maintenance can be skipped.
That's harmless on QEMU, which has no caches to keep coherent. On a real
Cortex-A76 with its caches off, it isn't. So the first "fix" had never cleaned
anything, and the next two were fixing a problem we'd misread.

Removing that define, and reverting both workarounds, brought up all four
cores. XNU had been flushing the right things all along. The flushes just
didn't do anything.

## PID 1 goes quiet

The next image mounted the root, printed
`load_init_program: attempting to load /sbin/launchd`, and went silent.

The first round of logging for this printed nothing either, which looked like a
hang before exec until we worked out why. A DEVELOPMENT kernel drops `kprintf`
output unless you also pass `-enable_kprintf_spam`. The QEMU build had never
included those lines, so nothing had caught it. Same mistake as
`flush_dcache`: we trusted something to do what its name said.

With logging switched to `printf`, the trace showed PID 1 starting, running its
first instructions, and making one system call, `open("/dev/console")`, which
got as far as the VFS layer and never came back. One of the first things `open`
does is copy the path in from user memory.

The A76 has a feature the A72 doesn't: PAN, Privileged Access Never. With PAN
on, the kernel faults if it touches user memory without switching PAN off
first. The way XNU sets up the CPU, PAN turns on every time the A76 enters the
kernel, and XNU's `copyin` family switches it off around each copy, but only if
the board header says the CPU has PAN. Ours, again copied from the Pi 4, didn't.
My best guess at why it hung rather than panicked: the fault handler finds a
valid mapping, calls the fault resolved, and returns to the same instruction,
which faults again forever.

The fix is one line:

```c
#define __ARM_PAN_AVAILABLE__ 1
```

The next boot got all the way to the prompt:

```text
darwin#
```

Typing did nothing.

## The UART moved

Output worked, input didn't. XNU's console waits for a receive interrupt, and
none was arriving.

The answer was in the firmware's boot log, which I'd been scrolling past. It
tried to load `/overlays/bcm2712d0.dtbo`, and the SD card had no overlays
directory. My board is a D0 stepping of the BCM2712, and Raspberry Pi's D0
overlay moves the debug UART's interrupt from GIC INTID 153 to 152. The loader
had hardcoded 153.

The fix ships the official overlays on the card, lets the firmware decide
whether to apply them, and reads the interrupt from the resulting device tree:

```text
UART RX INTID: 0x0000000000000098
...
darwin# echo UART_OK
UART_OK
```

## The ABI test that wasn't

In part 2, the ABI probe passed eight stages and 1,024 fork/exec cycles on
QEMU. On the Pi 5 it passed all of that and then failed its coverage check:

```text
CPU observations before/after: 0=422/422, 1=269/270, 2=325/324, 3=8/8
```

Each CPU had to see at least 16 cycles, and CPU 3 saw 8. Nothing was broken. The
scheduler just preferred the other cores, so the test was just broken. 

That failure also showed that a panic couldn't report itself. When the probe
failed, PID 1 exited, XNU panicked as it should, and then the panic kept
panicking, because XNU expects the bootloader to provide a panic-log buffer and
ours didn't. The loader now reserves 512 KiB for it, below the 32 MiB line.

That still faulted, on a 64-bit write into the panic header. XNU had mapped the
buffer as device memory, where unaligned access faults, because the device tree
said DRAM started at 32 MiB. That's the shortcut from part 2. Memory the loader
reserves is still RAM, so DRAM now starts at the loader's `0x80000`, while
`boot_args` keeps XNU's allocator above 32 MiB. A deliberate PID 1 failure now
prints the error, a backtrace, and a stackshot, and resets cleanly.

## Real entropy

Up to this point, XNU's random seed was 256 copies of the byte `0xa5`.

The BCM2712 has a hardware RNG, the RNG200. Its registers data came from Linux's
`iproc-rng200` driver. At boot, the loader collects 256 bytes from it, checks
the hardware's failure flags, and rejects obviously broken output like repeated
blocks. If anything fails, the boot stops, with no fallback to a fixed seed.
Once XNU is running, the kernel feeds 64-byte batches from the RNG into the
BearSSL generator from part 2, at most once a second. `arc4random` in the
standalone libc was still using the old RC4 code, and now calls `getentropy`.

```text
RANDOM hardware reseed PASS: batches=3 -> 4
RANDOM APIs PASS: getentropy, random/urandom, arc4random, bounds, fork and threads
```

With that, the zsh session from part 2 ran on the Pi 5 and passed the same
checks it passes on QEMU: completion, job control and Ctrl-C, Vim, less,
resizing, respawn, and reboot.

## Working with Codex on hardware

I worked the same way as in part 2, with one difference: on hardware, I was the
hands. Codex built each image and recorded exactly what went into it. I wrote
the card, powered the board, and pasted back the serial log.

That made wrong guesses expensive. On QEMU, a bad theory costs a minute. On
hardware, it costs a card write, a power cycle, and copying logs around. The
`flush_dcache` detour was three confident, well-explained images in the wrong
direction, and the silent `kprintf` was one more. Both would have been caught
by checking the built binary before flashing. If I did this again, that check
would be part of the loop: before anything goes on a card, show me the code
we're relying on does what we think it does.

## What's next

The Pi 5 now runs the same single-user system as QEMU. Next on the list is
storage: an SD card driver, then persistent HFS+, so files survive a reboot.
After that, the other 7 GiB of RAM and more of shell_cmds. The code is in
[xnu-on-pi](https://github.com/tansanrao/xnu-on-pi) and the
[XNU fork](https://github.com/tansanrao/xnu/tree/xnu-on-pi). As always, if you
have feedback, [send me an email](mailto:email@tansanrao.com).
