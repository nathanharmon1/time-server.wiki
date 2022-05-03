## Restore Disk Images

We have created disk images of the time nodes. The images can be found in /assets/disk_images/ in the repository. After  restoring the image to the SD card, you will need to apply any package updates: `apt update && apt upgrade`

*Note: the longer it has been since May 2023, the more likely the images will take more work to get working or may no longer work. In that event, you can follow the manual instructions below.*

## Manual Install

First, [install Raspberry Pi OS by following the wiki instructions](https://github.com/nathanharmon1/time-server/wiki/Install-Raspberry-Pi-OS).

### Modify raspi-config
On the off chance these directions change in future Raspberry Pi revisions, [see the official Adafruit Pi GPS Setup](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)
1. Run `sudo raspi-config` to open up the configuration page and select **Interfacing Options** or **Advanced Options** (it could be one or the other)

2. Select **Serial**

3. Select **NO**, **YES**, and then **OK**

4. Select **FINISH** and select **YES**. If there was not a prompt to click **YES**, run **sudo shutdown -h now** to shutdown your Pi safely

5. Remove power, attach the Adafruit GPS hat, and power on the Pi. After rebooting the above changes should take effect

### Install the necessary packages
In order to install packages, you have to run `sudo apt-get install <package name>` where '<package name>' is the name of the package listed below. The packages that should be installed are:
* openssh
* sshfs

### FAQ & Help
**Q:** I am not getting any GPS data! What should I do?

**A:** Make sure that the GPS antennae is attached properly to the GPS hat. Go through the raspi-config instructions again to make sure that all of that is enabled correctly. If it still does not work, try running `stty -F /dev/serial0 raw 9600 cs8 clocal -cstopb` and then `cat /dev/serial0`. If you start to get output, your problem should be solved and you should be good to run the program again.