First, [install Raspberry Pi OS by following the wiki instructions](https://github.com/nathanharmon1/time-server/wiki/Install-Raspberry-Pi-OS) or use our custom image in the repository time_node.img and flash that to the Raspberry Pi OS. If you use the custom image you can skip these steps.

## Modify raspi-config
On the off chance these directions change in future Raspberry Pi revisions, [see the official Adafruit Pi GPS Setup](https://learn.adafruit.com/adafruit-ultimate-gps-hat-for-raspberry-pi/pi-setup)
1. Run `sudo raspi-config` to open up the configuration page and select **Interfacing Options** or **Advanced Options** (it could be one or the other)

2. Select **Serial**

3. Select **NO**

4. Keep the Serial Port Hardware enabled

5. Run **sudo shutdown -h now** to shutdown your Pi safely

6. Remove power, attach the Adafruit GPS hat, and power on the Pi. After rebooting the above changes should take effect

## 