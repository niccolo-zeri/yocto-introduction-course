## Part 1: Build the binaries

1.1 - `git clone --depth=1 --branch v2026.10 https://git.u-boot-project.org/u-boot/u-boot.git`
This commands downloads the source of the u-boot repository, considering only the most recent commit of the v2026.10 tag. For this case is better to use `--depth` and `--branch` because we don't need particular history, plus we're saving space and time.
1.2 - My board is a Raspberry Pi 4B -> its SoC's architecture is 64 bit, so the right defconfig file should be `rpi_4_defconfig`
1.3 - To install the toolchain from Ubuntu, i launched `sudo apt install gcc-aarch64-linux-gnu` as suggested in doc/build/gcc.rst.
Also, this is what my board needs because of the information i gathered while solving task 1.2 (RPi4 64bit)
1.4 - To generate a specific .config file for my hardware, i run `make O=build rpi_4_defconfig`.
1.5 - In order to compile u-boot with the correct toolchain and for the correct architecture, i need to export prefixes and path in the right environment variables:
- since i installed `gcc-aarch64-linux-gnu`, the right cross-compile prefix should be set with: `export CROSS_COMPILE=aarch64-linux-gnu-`, while the architecture should be defined with `export ARCH=arm64`
1.6 - Now i can build with `make -j$(nproc)` as suggested in the U-boot documentation (to launch inside the build/ directory).
The uboot binary is in build/, while inside arch/arm/dts/ we can find the device tree blob for our hardware. In particular, for the Raspberry Pi 4B the right file is `bcm2711-rpi-4-b.dts`. This filename has a pattern: first part (bcm2711) identifies the processor chip used for the SoC, then there's the board vendor (rpi) and then the model (4-b). For a Raspberry Pi 2B, the filename should be `bcm2836-rpi-2-b.dtb`.
The commands i'm launching (from 02-uboot/) to setup this point are:
```bash
mkdir boot-bins
cp u-boot/build/uboot.bin boot-bins/
cp u-boot/arch/arm/dts/bcm2711-rpi-4-b.dts boot-bins/
```

## Part 2: Prepare Binaries and Flash the SD Card

2.1 - `git clone --single-branch --depth=1 --branch master https://github.com/raspberrypi/firmware.git`
2.2 - The GPU bootloader contained in `firmware/boot/bootcode.bin` is needed for RPi models before the 4B (included), for models after this, the GPU boot is done through an EEPROM. 
The `start*.elf` and `fixup*.dat` files are matched pairs, using them unmatched will cause a boot failure. For a Raspberry Pi 4B we have to use `start4.elf` and `fixup4.dat`
`start*.elf` - is the VideoCore firmware to use (VideoCore is the series of low-enery multimedia processors developed by Broadcom)
`fixup*.dat` - is the file that contains information about memory locations and memory split (GPU | CPU+Linux) specific for the model chosen. It is needed to correctly fix memory locations for start*.elf to run.
To copy them: `cp firmware/boot/start4.elf firmware/boot/fixup4.dat boot-bins/`
Another thing to copy from this repository is the Device-Tree Blob for out board, which can be found in firmware/boot/. For the RPi 4B is `bcm2711-rpi-4-b.dtb` (bcm2711 is the processor SoC made by Broadcom)
We also need the `disable-bt.dtbo` overlay to disable bluetooth. this way we can access the serial port for debugging: `cp firmware/boot/overlays/disable-bt.dtbo boot-bins/`
2.3 - source for the options inside config.txt: https://www.raspberrypi.com/documentation/computers/config_txt.html#what-is-config-txt
2.4 - `lsblk` -> i can see disk sdb with partition sdb1. unmount the card w `sudo umount /dev/sdb1`
first we create a partition on the drive: `sudo parted /dev/sdb/ --script mklabel msdos mkpart primary fat32 1MiB 100%`. this creates through `parted` a primary partition on /dev/sdb with a MBR partition table, a fat32 filesystem starting 1MiB after disk's beginning and ending at 100% of the free space. --script automatically answers 'No' to all the user interactions from parted.
to format the partition on /dev/sdb1: `sudo mkfs.vfat -F 32 -n "U_boot SD"/dev/sdb1`
2.5 - mount the sd card: `sudo mount /dev/sdb /mnt/boot` 
from boot-bins/: `sudo cp * /mnt/boot`, `cd /mnt/boot`, `sudo mkdir overlays`, `sudo mv disable-bt.dtbo overlays/disable-bt.dtbo`, `sync` and then `sudo umount /mnt/boot`
2.6 - put the sd card inside the RPi, capture serial log using `tio` on the serial port where the adapter is connected (now is /dev/ttyUSB0) and give power to the board. This is the serial output i captured:

U-Boot 2026.10 (Dec 28 2026 - 17:30:09 +0100)

DRAM:  3.9 GiB
RPI 4 Model B (0xc03115)
Core:  215 devices, 17 uclasses, devicetree: board
MMC:   mmcnr@7e300000: 1, mmc@7e340000: 0
Unable to read "uboot.env" from mmc0:1... 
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
U-Boot>   


