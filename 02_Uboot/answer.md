## 🛠️ Part 1 — Build the Binaries

**Task 1.1 — Clone the source.**

what is the trade-off between a full clone and a shallow, single-branch clone? When would each matter?
-speed and history of the branch
-also the number of branches cloned is specific and single

**Task 1.2 — Identify your board.**  

Write down your board's architecture (32-bit vs 64-bit). 
- armhf for 32 bit 
- arm64 for 64 bit
Write down the defconfig name for your model. 
- rpi_arm64_defconfig

**Task 1.3 — Install the toolchain.**  
- toolchain required export CROSS_COMPILE=aarch64-linux-gcc

**Task 1.4 — Configure the build.**
- rpi_arm64_defconfig

**Task 1.5 — Point the build at your cross-compiler.**
- export ARCH=arm64

**Task 1.6 — Build, then collect the outputs.**
For Rpi 4 it's bcm2711-rpi-4-b.dtb. What is the pattern, and what would the file be called for a Raspberry Pi 2 Model B?
- <soc>-<vendor>-<versio>-<model>.dtb is the pattern
- bcm2709-rpi-2-b.dtb

## 💾 Part 2 — Prepare Binaries and Flash the SD Card

**Task 2.1 — Fetch the firmware blobs.**
- cloned to firmware/

**Task 2.2 — Copy the right blobs.**
- copied to boot/ 
- the GPU bootloader stage (bootcode.bin) — not needed  for raspberrypi 4b model , already present in SPI EEPROM
- the GPU firmware and its fixup file - start4.elf and fixup4.dat
- the disable-bt overlay — you'll need it later so U-Boot and the kernel share one UART console.

Question: Why is the start*.elf filename different across models?
- start*.elf filenames differ across models because each Raspberry Pi generation uses a different VideoCore GPU architecture and memory map, requiring compiled firmware tailored specifically to that chip.

**Task 2.3 — Write a minimal config.txt.**
The Raspberry Pi firmware reads config.txt first and it's what tells the board to load U-Boot as the "kernel". Create one in the same folder that:
- in config.txt

**Task 2.4 — Find and format the SD card.**
- done 

**Task 2.5 — Copy the boot files and flash.**
-done

**Task 2.6 — Boot the board.**
- the output is as follow:
used putty for the serial console as I am using WSL on my windows machine 
----------------------------------------------------
U-Boot 2026.07 (Dec 25 2026 - 16:59:33 -0500)

DRAM:  3.9 GiB
RPI 4 Model B (0xc03115)
Core:  214 devices, 17 uclasses, devicetree: board
MMC:   mmcnr@7e300000: 1, mmc@7e340000: 0
Loading Environment from FAT... Unable to read "uboot.env" from mmc0:1...
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
USB XHCI 1.00
Bus xhci_pci: 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
Card did not respond to voltage select! : -110
Cannot persist EFI variables without system partition
** Booting bootflow '<NULL>' with efi_mgr
Loading Boot0000 'mmc 0' failed
EFI boot manager: Cannot load any image
Boot failed (err=-14)
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
Card did not respond to voltage select! : -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
Could not start ethernet@7d580000
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
ethernet@7d580000 Waiting for PHY auto negotiation to complete......... TIMEOUT !
bcmgenet: PHY startup failed: -110
-----------------------------------------------