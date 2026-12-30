## 🛠️ Part 1 — Build the Binaries

**Task 1.1 — Clone the source.**

Question: what is the trade-off between a full clone and a shallow, single-branch clone? When would each matter?
Hint: look at --depth and --branch. Build a known release (e.g. v2024.10), not random master.

**Task 1.2 — Identify your board.**  

Write down your board's architecture (32-bit vs 64-bit). -- arm64
Write down the defconfig name for your model. -- 

**Task 1.3 — Install the toolchain.**  


**Task 1.4 — Configure the build.**


**Task 1.5 — Point the build at your cross-compiler.**

Before building, tell the build system which toolchain and architecture to use.

Hint: two environment variables — one names the toolchain prefix, one names the architecture.

**Task 1.6 — Build, then collect the outputs.**
Build the binaries, then copy these two files into a separate working folder (you'll need them when flashing):
the U-Boot binary itself;
the device tree blob (.dtb) for your board.
Question: the DTB filename encodes your model. For Rpi 4 it's bcm2711-rpi-4-b.dtb. What is the pattern, and what would the file be called for a Raspberry Pi 2 Model B?

## 💾 Part 2 — Prepare Binaries and Flash the SD Card
To make the SD card bootable, some required files live outside U-Boot — they come from the Raspberry Pi firmware. Understanding why is part of the exercise.

**Task 2.1 — Fetch the firmware blobs.**
Clone the Raspberry Pi firmware repo (https://github.com/raspberrypi/firmware.git) — a shallow single-branch clone is enough.

**Task 2.2 — Copy the right blobs.**
Into the same folder as your U-Boot binaries, copy the firmware files your model needs. Figure out which ones apply to your board:

the GPU bootloader stage (bootcode.bin) — needed by some models but not all;
the GPU firmware and its fixup file (the start*.elf / fixup*.dat pair);
the disable-bt overlay — you'll need it later so U-Boot and the kernel share one UART console.
Question: which of these does the Rpi 4 need, and which does it skip? Why is the start*.elf filename different across models?

**Task 2.3 — Write a minimal config.txt.**
The Raspberry Pi firmware reads config.txt first and it's what tells the board to load U-Boot as the "kernel". Create one in the same folder that:

enables the UART;
loads u-boot.bin as the kernel;
selects 64-bit mode (for a 64-bit board);
applies the disable-bt overlay.
Gotcha: 32-bit is the default — on an ARM32 board you must remove the 64-bit flag.

**Task 2.4 — Find and format the SD card.**
Plug in the SD card and identify its device node (/dev/sdX) — get this wrong and you can wipe the wrong disk, so verify it.

Hint: sudo dmesg shows the most recent /dev/sdX activity. Then give it an MS-DOS label with a single FAT32 partition and format it. Make sure it isn't mounted first.

**Task 2.5 — Copy the boot files and flash.**
Mount the FAT32 partition and copy everything from your working folder: the GPU firmware, the DTB, u-boot.bin, config.txt, and the overlay (into an overlays/ subdir). sync and unmount cleanly.

**Task 2.6 — Boot the board.**
Insert the SD card into the Rpi, connect the serial converter, and power on. Capture the serial output.