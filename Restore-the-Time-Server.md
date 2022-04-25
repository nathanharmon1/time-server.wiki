## Restore Disk Images

We have created disk images of the time server. The images can be found in /assets/disk_images/ in the repository. After restoring the image to the SD card, you will need to apply any package updates: `apt update && apt upgrade`

Note: the longer it has been since May 2023, the more likely the images will take more work to get working or may no longer work. In that event, you can follow the manual instructions below.

## Manual Install

First, [install Raspberry Pi OS by following the wiki instructions](https://github.com/nathanharmon1/time-server/wiki/Install-Raspberry-Pi-OS).

### Setup the NTP server software

1. Open a terminal and run `sudo apt install openntpd`. This will install the NTP software.

2. In the terminal, run the command `sudo nano /etc/ntpd.conf`. This will put you into a text editor inside of the config file for the NTP server.

3. At the bottom of the file on a new, empty line, add the line `listen on *`.

4. Hit Ctrl+S (Control and S) to save the file and then hit Ctrl+X to exit the file.

5. Run the command `sudo systemctl enable --now openntpd.service`.

### Install the necessary packages
In order to install packages, you have to run `sudo apt-get install <package name>` where '<package name>' is the name of the package listed below. The packages that should be installed are:
* openssh
* sshfs

### Setup Visual Time on Computer Monitor

1. Open a new terminal.

2. Clone the repository by running the command `git clone https://github.com/nathanharmon1/time-server.git`.

3. TODO: Setup systemd service for webclock

4. Open the website in a browser by running `chromium --app=localhost:8080`.

5. Set the browser to full-screen by pressing F11.