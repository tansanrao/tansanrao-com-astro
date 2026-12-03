---
title: XNU on Pi
tagline: Apple's kernel, booted to a zsh shell on a Raspberry Pi.
description: A port of Apple's XNU kernel and a small Darwin userland to the Raspberry Pi.
status: in-progress
artwork: project
framed: true
startedOn: "2026-07-30"
publishedAt: 2026-12-03T00:00:00Z
cover:
  image: ./hero.png
  alt: Line drawing of a Raspberry Pi board wired from its UART header to a terminal window showing a shell prompt.
links:
  - label: Source on GitHub
    url: https://github.com/tansanrao/xnu-on-pi
  - label: XNU fork
    url: https://github.com/tansanrao/xnu/tree/xnu-on-pi
steps:
  - Swift loader
  - XNU
  - HFS+ RAM root
  - zsh
features:
  - label: Boot
    title: A Swift loader in place of iBoot
    description: Written in Embedded Swift, it loads the kernel, builds the device tree XNU expects, and jumps in.
    image: ./boot-chain.png
    alt: Five cards joined by arrows, firmware, loader, xnu, iokit, and zsh, with the last arrow in orange.
  - label: Userland
    title: Darwin, built from Apple's source drops
    description: dyld, libSystem, and zsh with Vim and less, built from Apple's open-source releases and booted from an HFS+ RAM disk.
    image: ./stack.png
    alt: An exploded stack of layers above a Raspberry Pi board, from loader through pexpert, osfmk, bsd, iokit, and dyld with libSystem, with a zsh terminal on top.
relatedWriting:
  - xnu-architecture-and-build-overview
  - xnu-booting-to-zsh-on-qemu-pi4
  - xnu-on-real-raspberry-pi-5
---

It runs on QEMU's Raspberry Pi 4 and on a real Pi 5. An SD card driver and persistent storage are next.
