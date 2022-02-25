## Install Raspberry Pi OS

You can view a [video explaining overviewing the install process](https://www.youtube.com/watch?v=ntaXWS8Lk34).

1. Navigate to the [Raspberry Pi software page](https://www.raspberrypi.com/software/).

2. Download the Raspberry Pi Imager for your current operating system.

3. Insert a micro-SD card into your device.

4. Select Raspberry Pi OS *including the built in desktop*. With a Raspberry Pi 4 and other Pis, either a 32-bit or 64-bit OS is acceptable.

5. Select the micro-SD card in the imager. Write the image to the card.

6. Insert the micro-SD card into the Pi. Plug power into the Pi. 

## Post-Install Setup

## Setup Monitor/The Ability to View Time on Screen

1. Open a new terminal.

2. Clone the repository: `git clone https://github.com/nathanharmon1/time-server.git`

3. Open the site in a browser: `chromium --app=/home/pi/time-server/clock/index.html`

4. Fullscreen the app by pressing F11.