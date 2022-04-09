First, [install Raspberry Pi OS by following the wiki instructions](https://github.com/nathanharmon1/time-server/wiki/Install-Raspberry-Pi-OS) or use our custom image in the repository time_node.img and flash that to the Raspberry Pi OS. **If you use the custom image you can skip these steps.**

## Modify raspi-config
On the off chance these directions change in future Raspberry Pi revisions, [see the official Adafruit Pi GPS Setup](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)
1. Run `sudo raspi-config` to open up the configuration page and select **Interfacing Options** or **Advanced Options** (it could be one or the other)

2. Select **Serial**

3. Select **NO**

4. Keep the Serial Port Hardware enabled

5. Run **sudo shutdown -h now** to shutdown your Pi safely

6. Remove power, attach the Adafruit GPS hat, and power on the Pi. After rebooting the above changes should take effect

## Install the necessary packages
In order to install packages, you have to run `sudo apt-get install <package name>` where '<package name>' is the name of the package listed below. The packages that should be installed are:
* openssh
* sshfs

## FAQ & Help
**Q:** I am not getting any GPS data! What should I do?
**A:** Make sure that the GPS antennae is attached properly to the GPS hat. Go through the raspi-config instructions again to make sure that all of that is enabled correctly. If it still does not work, try running `stty -F /dev/serial0 raw 9600 cs8 clocal -cstopb` and then `cat /dev/serial0`. If you start to get output, your problem should be solved and you should be good to run the program again.