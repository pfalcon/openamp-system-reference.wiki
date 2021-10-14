Reference instructions to build Xilinx OpenAMP image: https://docs.google.com/document/d/1pfUR177hAsQQrclR1Osz5rM8wAdFjL5GTL38OB5eqfY/edit

The idea: run an image built in such a way using Xilinx QEMU as included in Zephyr SDK (where it's primary used for emulation of `BOARD=qemu_cortex_r7`).

As of Zephyr SDK 0.13.1, `sysroots/x86_64-pokysdk-linux/usr/bin/qemu-system-xilinx-aarch64` is `5.0.0 (v2.6.0-32592-gfe968e21be-dirty)`. Running the OpenAMP image requires `aarch64` and `microblazeel` QEMU binaries (the latter is for PMU functionality, required to boot image). The version built by Xilinx OE (PetaLinux 2021.1) is `5.1.0 (v2.6.0-35778-ge40b634b24-dirty)`. Running Zephyr's qemu-aarch64 5.0.0 against OE's qemu-microblazeel 5.1.0 leads to a crash.

https://github.com/zephyrproject-rtos/sdk-ng/pull/404 was submitted to upgrade Zephyr's version to that of PetaLinux 2021.1. It's merged as of now and intended to be included in Zephyr SDK 0.13.2. With it, it's possible to run Zephyr's `qemu-system-xilinx-aarch64` against OE's `qemu-system-microblazeel` successfully, the image boots.
