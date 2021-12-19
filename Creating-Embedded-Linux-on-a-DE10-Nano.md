# Disclaimer

The Following is based on a [Rockedboards-Guilde](https://rocketboards.org/foswiki/Documentation/EmbeddedLinuxBeginnerSGuide) and on my [EmbeddedLinux DE1-SoC Guide](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC).

# What you need before getting started

* [Quartus Prime Lite Edition 18.1](https://fpgasoftware.intel.com/?edition=lite&platform=linux)
* [SoC EDS Development Suite Standard 18.1](https://fpgasoftware.intel.com/soceds/20.1/?edition=standard&download_manager=direct&platform=linux) 
* [DE10-Nano CD-ROM (rev. C Hardware)](https://www.terasic.com.tw/cgi-bin/page/archive.pl?Language=English&CategoryNo=167&No=1046&PartNo=4)
* [Buildroot (2018.11.x)](https://github.com/buildroot/buildroot.git)
* [u-boot-socfpga (ACDS18.1_REL_GSRD_PR)](https://github.com/altera-opensource/u-boot-socfpga.git)
* [make_sdimage_p3.py](https://releases.rocketboards.org/release/2020.11/gsrd/tools/make_sdimage_p3.py)

# Configure your Hardware

Open Quartus and open the project "DE10_NANO_SoC_GHRD" within the DE10-Nano CD-ROM 

"<DE10-Nano_v.1.3.8_HWrevC_SystemCD>/Demonstrations/SoC_FPGA/DE10_NANO_SoC_GHRD/DE10_NANO_SoC_GHRD.qpf"

Click the Button on the yellow "Banner Launch IP Upgrade Tool". Ignore the warning and click "Perform Automatic Upgrade"

Open `Tools->Plattform Designer` and load the "soc_system.qsys" file. Click now the "Generate HDL..." then "Generate". After That Close the Plattform Desinger via "Finish" and compile the Design with `Ctrl+L`. After that generate a Raw Binary File with 

"File->Convert Programming Files..."

* Select Programming file type as .rbf
* Select Mode: as Passive Parallel x16
* Add under "Input files to convert" under "SOF Data" the "output_files/DE10_NANO_SoC_GHRD.sof" via the "Add File..." button.
* Click Generate

# Generate the preloader

Open a Terminal and type

```
cd ~/intelFPGA/18.1/embedded/
./embedded_command_shell.sh
bsp-editor
```

The BSP Editor window should open. Click "File -> New HPS BSP" and add the Preloader settings directory which is "<DE10_NANO_SoC_GHRD>/hps_isw_handoff/soc_system_hps_0/" and click "OK". Enable FAT_SUPPORT on the next window and click "Generate" then "Exit".

Next type the following in your console to build the preloader image.

```
cd <DE10_NANO_SoC_GHRD>/software/spl_bsp/
make
```

# Creating the boot script

Open your Terminal and type

```
git clone https://github.com/altera-opensource/u-boot-socfpga.git
cd <u-boot-socfpga>
git checkout ACDS18.1_REL_GSRD_PR
make mrproper
make socfpga_cyclone5_config
make
cd ..
nano boot.script
```

Copy this to the script

```
echo -- Programming FPGA --
fatload mmc 0:1 $fpgadata soc_system.rbf;
fpga load 0 $fpgadata $filesize;
run bridge_enable_handoff;

echo -- Setting Env Variables --
setenv fdtimage soc_system.dtb;
setenv mmcroot /dev/mmcblk0p2;
setenv mmcload 'mmc rescan;${mmcloadcmd} mmc 0:${mmcloadpart} ${loadaddr} ${bootimage};${mmcloadcmd} mmc 0:${mmcloadpart} ${fdtaddr} ${fdtimage};';
setenv mmcboot 'setenv bootargs console=ttyS0,115200 root=${mmcroot} rw rootwait; bootz ${loadaddr} - ${fdtaddr}';

run mmcload;
run mmcboot;
```

Save with `Strg+s` and exit with `Strg+x`. Type the following to generate your "u-boot.scr" file

```
tools/mkimage -A arm -O linux -T script -C none -a 0 -e 0 -n "My script" -d boot.script u-boot.scr
```

# Generate .dts and .dtb File

Open your console and type the following to generate the files.

```
cd ~intelFPGA/18.1/embedded/
./embedded_command_shell.sh
cd <DE10_NANO_SoC_GHRD>/
sopc2dts --input soc_system.sopcinfo --output soc_system.dts --type dts --board soc_system_board_info.xml --board hps_common_board_info.xml --bridge-removal all --clocks
dtc -I dts -O dtb -o soc_system.dtb soc_system.dts
```

# Configure Buildroot

Use this Command in the Buildroot directory:

***

```
make menuconfig
```

***

### Target Options

| Item  | Value |
| ------------- | ------------- |
| Target Architecture | ARM (little endian) |
| Target Binary Format | ELF |
| Target Architecture Variant | cortex-A9 |
| Enable Neon SIMD extension support | YES [*] |
| Enable VFP extension support | YES [*] |
| Target ABI | EABIhf |
| Floating point strategy | NEON |
| ARM instruction set | ARM |

### Build options

Default values

### Toolchain

| Item | Value |
| ------------- | ------------- |
| Toolchain type | Buildroot toolchain |
| custom toolchain vendor name | buildroot |
| C library | glibc |
| Kernel Headers | Same as kernel being build |
| Custom kernel headers series | 4.9.x |
| Binutils Version | binutils 2.31.1 |
| Additional binutils options | -NONE- |
| GCC compiler Version | gcc 6.x |
| Additional gcc options | -NONE- |
| Enable C++ support | YES [*] |
| Enable Fortran support | NO [] |
| Enable compiler link-time-optimization support | NO [] |
| Enable compiler OpenMP support | NO [] |
| Enable compiler graphite support | NO [] |
| Build cross gdb for the host | YES [*] |
| TUI support | NO [] |
| Python support | No [] |
| Simulator support | NO [] |
| GDB debugger Version | gdb 8.2.x |
| Copy gconv libraries | NO [] |
| Enable MMU support | YES [*] |
| Target Optimizations | -NONE- |
| Target linker options | -NONE- |
| Register toolchain within Eclipse Buildroot plug-in | NO [] |

### System Configuration

| Item  | Value | Subvalues |
| ------------- | ------------- | ------------- |
| Root FS skeleton | default target skeleton | |
| System hostname | DE10-Nano | |
| System banner | Embedded Linux SoC - DE10-Nano | |
| Password encoding | md5 | |
| Init system | BusyBox | |
| /dev management | Dynamic using devtmpfs only | |
| Path to the permission tables | system/device_table.txt | |
| support extended attributes in device tables | NO [] | |
| Use symlinks to /usr for /bin, /sbin and /lib | NO [] | |
| Enable root login with password | YES [*] | |
| Root password | YOUR_PASSWORD | |
| Run a getty (login prompt) after boot | YES [*] | |
| | TTY port | ttyS0 |
| | Baudrate | 115200 |
| | TERM environment variable | vt100
| | other options to pass to getty | -NONE- |
| remount root filesystem read-write during boot | YES [*] | |
| Network interface to configure through DHCP | eth0 | |
| Set the system´s default PATH | /bin:/sbin:/usr/sbin | |
| Purge unwanted locales | no [] | |
| Generate locale data | -NONE- | |
| Enable Native Language Support (NLS) | NO [] | |
| Install timezone info | NO [] | |
| Path to the users tables | ./full_users_table.txt | |
| Root filesystem overlay directories | -NONE- | |
| Custom scripts to run before creating filesystem images | -NONE- | |
| Custom scripts to run inside the fakeroot environment | -NONE- | |
| Custom scripts to run after creating filesystem images | -NONE- | |

### Kernel

| Item  | Value |
| ------------- | ------------- |
| Linux Kernel | YES [*] |
| Kernel version | Custom Git repository |
| URL of custom repo | https://github.com/altera-opensource/linux-socfpga.git |
| Custom repository version | ACDS18.0_REL_GSRD_PR |
| Kernel configuration | Using an in-tree defconfig file |
| Defconfig name | socfpga |
| Additional configuration fragment files | -NONE- |
| Custom boot logo file path | -NONE- |
| Kernel binary format | zImage |
| Kernel compression format | gzip compression |
| Build a Device Tree Blob (DTB) | YES [*] |
| In-tree device Tree Source file names | -NONE- |
| Out-of-tree Device Tree Source file paths | ./soc_system.dts |
| Install kernel image to /boot in target | NO [] |
| Needs host OpenSSL | NO [] |
| Needs host libelf | NO [] |
| Linux Kernel Extensions | -NONE- |
| Linux Kernel Tools | -NONE- |

### Target Packages

| Item  | Value |
| ------------- | ------------- |
| BusyBox configuration file to use? | package/busybox/busybox.config |
| Additional BusyBox configuration fragment files | -NONE- |
| Show packages that are also provided by busybox | NO [] |
| Individual binaries | NO [] |
| Install the watchdog deamon startup script | NO [] |
| Audio and video applications | -NONE- |
| Compressors and decompressors | -NONE- |
| Debugging, profiling and benchmark | gdb, gdbserver |
| Development tools | -NONE- |
| Filesystem and flash utilities | -NONE- |
| Fonts, cursors, icons, sounds and themes | -NONE- |
| Games | -NONE- |
| Graphic libraries and applications (graphic/text) | -NONE- |
| Hardware handling | -openocd- |
| Interpreters language and scripting | Perl YES [*]|
| Libraries | -DEFAULT- |
| Mail | -NONE- |
| Miscellaneous | -NONE- |
| Networking applications | ifupdown scripts, openssh |
| Package managers | -NONE- |
| Real Time | -NONE- |
| Security | -NONE- |
| Shell and utilities | -NONE- | 
| System Tools | -NONE- |
| Text editors and viewers | -NONE- | 

### Filesystem Images

| Item  | Value |
| ------------- | ------------- |
| ext2/3/4 root filesystem | YES [*] |
| ext2/3/4 variant | ext3 |
| exact size | 120M |
| exact number of inodes (leave at 0 for auto calculation) | 0 |
| reserved blocks percentage | 0 |
| additional mke2fs options | -NONE- |
| Compression method | no compression |
| tar the root filesystem | YES [*] |

### Bootloaders

| Item  | Value |
| ------------- | ------------- |
| U-Boot | YES [*] |
| Build System | Legacy |
| U-Boot board name | socfpga_cyclone5 |
| U-Boot Version | Custom Git repository  |
| URL of custom repository | https://github.com/altera-opensource/u-boot-socfpga.git |
| Custom repository version | ACDS18.0_REL_GSRD_PR |
| Custom U-Boot patches | -NONE- |
| Install U-Boot SPL binary image | YES [*] |
| U-Boot SPL/TPL binary images name(s) | spl/u-boot-spl.bin |

### Host utilities

-NOTHING-

### Legacy config options

-DEFAULT-

**Now Save and Exit**

### Build the Kernel

## Users Table

_Add a users table to your kernel (buildroot root folder) for additional users with non root priviliges_

```
#full_users_table.txt
socfpga -1 fpga -1 =socfpga /home/socfpga /bin/sh - Socfpga user
```

## Device Tree

_Add your "soc_system.dts" file to your kernel (buildroot root folder)_

## Build

open a Terminal in the buildroot root folder and insert
`make`

# Creating the SD-Card Image

Copy needed files to created Folder.

```
mkdir sdcard
cd sdcard
cp <buildrootRootFolder>/output/images/rootfs.tar ./
cp <buildrootRootFolder>/output/images/u-boot.img ./
cp <buildrootRootFolder>/output/images/zImage ./
cp <locationDownloads>/make_sdimage_p3.py ./
cp <quartusProjectGHRD>/soc_system.dtb ./
cp <quartusProjectGHRD>/soc_system.rbf ./
cp <quartusProjectGHRD>/software/spl_bsp/preloader-mkpimage.bin ./
cp <u-bootRootFolder>/u-boot.scr ./
```

Extract rootfs

```
mkdir rootfs
cd rootfs
sudo tar -xvf ../rootfs.tar
cd ..
```

Create Image

```
sudo python3 ./make_sdimage_p3.py \
-f \
-P preloader-mkpimage.bin,num=3,format=raw,size=1M,type=A2 \
-P rootfs/*,num=2,format=ext3,size=254M \
-P zImage,u-boot.img,u-boot.scr,soc_system.rbf,soc_system.dtb,num=1,format=vfat,size=256M \
-s 512M \
-n de10-nano_soc-sd-card.img
```

## Flash to SD-Card

Ubuntu application -> Disks -> Choose Volume -> ... (Options button) -> Restore Disk Image... -> Select Image -> Start Restoring...

## Connect your Board

* Set all DIP-Switches on SW10 to "ON"
* Connect a Mini USB-Cable with J4 (UART) for Serial Communication
* Connect a Ethernet Cable
* Connect a Mini USB-Cable with J13 (USB-Blaster II)
* Insert your SD-Card
* Open a Terminal Program of your choice with the following configuration 
(Serial ,/dev/ttyUSB0 (may be another Port on your PC), 115200 Baud, 8 Data Bits, 1 Stop Bit, no parity, no flow control)
* Connect your 5VDC Power Supply and the Terminal should show the Boot process until it reaches the Welcome Banner and Login

# Testing HPS Peripheral

* compile the [eclipse project](https://github.com/NicolasSchuck/EmbeddedLinux_DE10-Nano/tree/main/software/hps_led_de10_nano) or get the [released binary](https://github.com/NicolasSchuck/EmbeddedLinux_DE10-Nano/releases/tag/V0.0.2)
* copy binary to the rootfs `scp fileToCopy socfpga@IP_ADDRESS:/home/socfpga/`
* login as root with your root password
* type:

```
cd ..
cp home/socfpga/<binaryName> .
ls
./<binaryName>
```

The HPS LED "USERLED" should blink twice.

# Testing FPGA access

To access the FPGA side of your Board follow this [guide](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Accessing-IO-via-lightweight-HPS-to-FPGA-bridge)