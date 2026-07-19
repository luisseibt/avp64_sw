# Buildroot-based Linux Image

This directory contains configuration files and scripts to build a Buildroot-based Linux image for the pydrofoil-RISCV VP.
Buildroot is a tool that automates the process of building Linux for embedded system platforms.

**Linux login information:**

**user:** root  
**password:** root

## vcml-pydrofoil compatible config 
the config file that the VP expects can be found in ../linux.cfg


## Build

1. You can find the following build scripts:

    * [build_linux_buildroot.sh](./build_linux_buildroot.sh): Builds the image 

    Buildroot is responsible for fetching Linux source code, configuring, and building it.
    Furthermore, it adds utilities and tools to the image.

1. To configure the buildroot image, the `menuconfig_buildroot` script can be executed:

    ```bash
    ./menuconfig_buildroot
    ```

1. To modify the Linux kernel config, run:

    ```bash
    ./menuconfig_linux
    ```

1. Execute the build script:

    ```bash
    sudo <source-dir>/linux/build_linux_buildroot.sh
    ```

   Note: If you are using docker and you are a member of the group `docker`, the scripts dont have to be run as `root` (in theory).
   However this is not really working yet
   For more details see docker [documentation](https://docs.docker.com/).
   

1. The output files can be found at `BUILD/buildroot/output/images`.

    * boot.elf:
      An ELF-format version of the bootloader

    * buildroot.elf:
      An ELF-format version of the Linux kernel executable.

    * buildroot.bin:
      The binary version of the buildroot.elf image.
      It contains a raw image that can directly be put into the RAM of the VP.
      In contrast to the ELF version, it does not contain the ELF header, debugging symbols, and other information.

    * sdcard.img:
      It contains one partition that holds the root filesystem (with /bin, /etc, and /usr, ...).


----

### Launch the application from a terminal

1. Wait until boot has finished and log in as root (pw: root)
1. Navigate to the location of the application once you get a shell (`#`).
    If you placed the application in `/root`, you are already there.
1. Run the application

## Boot Process

Most systems include non-volatile (flash) memory that stores the bootloader (BIOS/UEFI on some platforms).
This software is executed immediately after the system is powered on.

The bootloader is responsible for loading the operating system (e.g., the Linux kernel) from persistent storage (such as an SD card, HDD, SSD, etc.) into system RAM.
It typically also loads or generates the compiled device tree and places it in RAM.
Finally, it transfers control to the operating system by jumping to the kernel’s entry point.

In this Linux kernel image, we skip simulating a full bootloader.
Instead, we place the Linux image and the compiled device tree directly into RAM by defining the corresponding property in the VP configuration.

The boot code, which is loaded at the beginning of RAM, is the compiled version of linux_bootcode.

## Debugging

If you want to debug the kernel drivers, make sure you have debug symbols.
You can enable them from the menuconfig.

You can run Linux and attach using `gdb-multiarch` in Ubuntu.
If you're running it on a simulator, make sure you specify the gdb port in the .cfg with:

```bash
system.cpu.gdb_port   = <your gdb port>
```

The default GDB port is set to `5555`.
