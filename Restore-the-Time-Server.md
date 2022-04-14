First, [install Raspberry Pi OS by following the wiki instructions](https://github.com/nathanharmon1/time-server/wiki/Install-Raspberry-Pi-OS) or use our custom image in the repository time_server.img and flash that to the Raspberry Pi OS. **If you use the custom image you can skip these steps.**

## Setup the NTP server software

1. Open a terminal and run `sudo apt install openntpd`. This will install the NTP software.

2. In the terminal, run the command `sudo nano /etc/ntpd.conf`. This will put you into a text editor inside of the config file for the NTP server.

3. At the bottom of the file on a new, empty line, add the line `listen on *`.

4. Hit Ctrl+S (Control and S) to save the file and then hit Ctrl+X to exit the file.

5. Run the command `sudo systemctl enable --now openntpd.service`.

## Install the necessary packages
In order to install packages, you have to run `sudo apt-get install <package name>` where '<package name>' is the name of the package listed below. The packages that should be installed are:
* openssh
* sshfs

## Setup Visual Time on Computer Monitor

1. Open a new terminal.

2. Clone the repository by running the command `git clone https://github.com/nathanharmon1/time-server.git`.

3. TODO: Setup systemd service for webclock

4. Open the website in a browser by running `chromium --app=localhost:8080`.

5. Set the browser to full-screen by pressing F11.