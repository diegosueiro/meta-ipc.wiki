To enable the RPMsg communication between the A7 and M4 cores in the i.MX7 Solo processor embedded in the WaRP7 board, changes to U-Boot, Linux Kernel, Zephyr and RPMsg-lite had to be made:

1. U-Boot modified repo: [https://github.com/diegosueiro/u-boot-fslc/tree/2018.07%2Bfslc](https://github.com/diegosueiro/u-boot-fslc/tree/2018.07%2Bfslc)

2. Linux Kernel modified repo: [https://github.com/diegosueiro/linux-fslc/tree/4.9-1.0.x-imx](https://github.com/diegosueiro/linux-fslc/tree/4.9-1.0.x-imx)

3. Zephyr modified repo: [https://github.com/diegosueiro/zephyr/tree/rpmsglite-imx](https://github.com/diegosueiro/zephyr/tree/rpmsglite-imx)

4. RPMsg-lite modified repo: [https://github.com/diegosueiro/rpmsg-lite/tree/zephyr-support](https://github.com/diegosueiro/rpmsg-lite/tree/zephyr-support)