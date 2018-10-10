Welcome to the meta-ipc wiki!

The Yocto/Openembedded meta-ipc layer aims to provide reference hardware platforms, recipes and images for embedded applications running on Hybrid Multi-Processor environments which demand inter-processor communication between the asynchronous cores. The application core is running a Linux system (master) and the other(s) core(s) (remote) a baremetal or RTOS. The RPMsg is the transport layer used for this communication.

## Supported Hardware Platform

For now the only hardware platform supported by this layer is the WaRP7 that contains a NXP i.MX7 Solo SoC composed of an ARM Cortex A7 (master) and an ARM Cortex M4 (remote) cores.

On the Cortex A7 side the linux kernel version supported is the 4.9 version based on NXP source tree. It includes all NXP changes (e.g: RPMsg and mailbox drivers) that are not mainlined.

On the Cortex M4 side the Zephyr RTOS is supported with extra changes on the top of it to eneable the RPMsg transport layer.

