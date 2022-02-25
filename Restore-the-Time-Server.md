First, [install Raspberry Pi OS by following the wiki instructions](https://github.com/nathanharmon1/time-server/wiki/Install-Raspberry-Pi-OS).

## Setup the NTP server software

1. Install the NTP time server software `sudo apt install openntpd`

## Setup Visual Time on Computer Monitor

1. Open a new terminal.

2. Clone the repository: `git clone https://github.com/nathanharmon1/time-server.git`

3. Open the site in a browser: `chromium --app=/home/pi/time-server/clock/index.html`

4. Fullscreen the app by pressing F11.