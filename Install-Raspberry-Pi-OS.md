## Flash the OS Image

You can view a [video explaining over-viewing the install process](https://www.youtube.com/watch?v=ntaXWS8Lk34).

1. Navigate to the [Raspberry Pi software page](https://www.raspberrypi.com/software/).

2. Download the Raspberry Pi Imager for your current operating system.

3. Insert a micro-SD card into your device.

4. If the time server/host is being setup, select Raspberry Pi OS *including the built in desktop*. If a time node is being setup, *select Raspberry Pi OS Lite* which lacks a desktop environment. With a Raspberry Pi 4 and other Pis, either a 32-bit or 64-bit OS is acceptable. If you are uncertain, install the Raspberry Pi OS *including the built in desktop* as you can disable the desktop later on.

5. Select the micro-SD card in the imager. Write the image to the card.

6. Insert the micro-SD card into the Pi. Plug power into the Pi.

## Post-Install Setup

1. Change the "pi" user's password. `passwd`

2. Perform updates to software `sudo apt update && sudo apt upgrade`

3. Disable the "fake" hardware clock the Raspberry Pi OS uses by default. `sudo systemctl disable --now fake-hwclock.service` This will stop the service immediately and will prevent it from starting at boot.