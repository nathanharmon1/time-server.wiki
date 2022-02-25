First, [install Raspberry Pi OS by following the wiki instructions](https://github.com/nathanharmon1/time-server/wiki/Install-Raspberry-Pi-OS).

## Post-Install Setup

1. Change the "pi" user's password. `passwd`

2. Perform updates to software `sudo apt update && sudo apt upgrade`

3. Disable the "fake" hardware clock the Raspberry Pi OS uses by default. `sudo systemctl disable --now fake-hwclock.service` This will stop the service immediately and will prevent it from starting at boot.

4. Install the NTP time server software `sudo apt install openntpd`

## Setup Monitor/The Ability to View Time on Screen

1. Open a new terminal.

2. Clone the repository: `git clone https://github.com/nathanharmon1/time-server.git`

3. Open the site in a browser: `chromium --app=/home/pi/time-server/clock/index.html`

4. Fullscreen the app by pressing F11.