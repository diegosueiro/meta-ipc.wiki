## Build Environment Setup

1. Install the [required host packages](https://www.yoctoproject.org/docs/current/mega-manual/mega-manual.html#required-packages-for-the-host-development-system).
2. Fetch the and setup the repo tool:
```
mkdir ~/bin
curl http://commondatastorage.googleapis.com/git-repo-downloads/repo > ~/bin/repo
chmod a+x ~/bin/repo
PATH=${PATH}:~/bin
```
2. Fetch the **sumo** branch of [FSL Community BSP](http://freescale.github.io/#documentation) (it includes the poky):
```
mkdir fsl-community-bsp
cd fsl-community-bsp
repo init -u https://github.com/Freescale/fsl-community-bsp-platform -b sumo
repo sync
```
3. Fetch meta-ipc layer (**sumo** branch):
```
cd fsl-community-bsp/sources
git clone -b sumo https://github.com/diegosueiro/meta-ipc.git
```

## Image Build
1. Source the environment (using the WaRP7 as the MACHINE)
```
cd fsl-community-bsp/
MACHINE=imx7s-warp DISTRO=poky source ./setup-environment
```

2. Add the meta-ipc layer in the `fsl-community-bsp/build/conf/bblayers.conf` (this is step is required only on the first time):
```
BBLAYERS = " \
  ${BSPDIR}/sources/meta-ipc \
  ${BSPDIR}/sources/poky/meta \
  ${BSPDIR}/sources/poky/meta-poky \
  \
  ${BSPDIR}/sources/meta-openembedded/meta-oe \
  ${BSPDIR}/sources/meta-openembedded/meta-multimedia \
  \
  ${BSPDIR}/sources/meta-freescale \
  ${BSPDIR}/sources/meta-freescale-3rdparty \
  ${BSPDIR}/sources/meta-freescale-distro \
"
```

3. Build the reference image (ipc-core-image-minimal):
```
bitbake ipc-core-image-minimal
```
The result image is located at `fsl-community-bsp/build/tmp/deploy/images/imx7s-warp/ipc-core-image-minimal-imx7s-warp.wic.gz`

## U-Boot Flash
1. Compile and install the packages bellow (need for WaRP7):
* imx_usb_loader: https://github.com/boundarydevices/imx_usb_loader
* dfu-util: http://dfu-util.sourceforge.net/releases/ (if you are in a Debian distribution then you can get it via libdfu-dev package)
* libusb: http://libusb.org/ (if you are in a Debian distribution then you can get it via libusb-dev and libusb-1.0-0-dev)
2. Put WaRP7 board in USB download mode:
* Remove the CPU board from the base board then put switch 2 in the upper position
* Connect a micro USB cable in the J1 port between the host PC and WaRP7. This is the console serial port access (ttyUSB0)
* Connect a USB cable between the OTG WaRP7 port and the host PC
3. Load u-boot.imx into the WaRP7 with imx_usb tool:
```
sudo ./imx_usb fsl-community-bsp/build/tmp/deploy/images/imx7s-warp/u-boot.imx
```

Then U-Boot should start and its messages will appear in the console program.

4. Open a terminal program such as minicom and flash the u-boot.imx into the eMMC:
* Use the default environment variables on the u-boot prompt
```
=> env default -f -a
=> mmc partconf 0 1 1 0
=> saveenv
```
* Run the DFU command on the u-boot prompt
```
=> dfu 0 mmc 0
```
* Transfer u-boot.imx that will be flashed into the eMMC on the Linux Host prompt
```
sudo dfu-util -D fsl-community-bsp/build/tmp/deploy/images/imx7s-warp/u-boot.imx -a boot
```

Then on the u-boot prompt the following message should be seen after a successful upgrade:
```
#DOWNLOAD ... OK
Ctrl+C to exit ...
```
* Remove power from the warp7 board
* Put warp7 board into normal boot mode (put the switch 2 in the lower position)
* Power up the board and the new updated u-boot should boot from eMMC

## Linux Image Flash
1. Uncompress the wic image:
```
gunzip fsl-community-bsp/build/tmp/deploy/images/imx7s-warp/ipc-core-image-minimal-imx7s-warp.wic.gz
```
2. On the u-boot prompt initialize the USB Mass Storage:
```
=> ums 0 mmc 0
```
3. Umount the USB Mass Storage on the Linux Host PC prompt:
```
sudo umount /dev/sdX*
```
4. Copy the wic image to eMMC on the Linux Host PC prompt:
```
sudo dd if=fsl-community-bsp/build/tmp/deploy/images/imx7s-warp/ipc-core-image-minimal-imx7s-warp.wic of=/dev/sdX; sync
```
5. Power cycle the WaRP7 board