*Note: Depending on the Raspberry Pi kit purchased, you may also need to purchase a power supply separately.*

*Other miscellaneous/generic items also used such as HDMI cables and monitors.*

| Name | Item Used | Purchase Link | Purpose |
| ---- | --------- | ------------- | ------- |
| Time Server | Raspberry Pi 4 Model B 2GB | https://www.canakit.com/raspberry-pi-4-2gb.html | Host the time server that centralizes time input from the time nodes. Also powers the monitor for viewing the time. |
| Time Node | Raspberry Pi 4 Model B 2GB | https://www.canakit.com/raspberry-pi-4-2gb.html | A node to communicate with either a GPS receiver or a NIST receiver. |
| File Storage for Raspberry Pis | SanDisk Extreme MicroSD Card 32GB | https://www.amazon.com/dp/B06XWMQ81P | Provide storage for the Raspberry Pi server and nodes. This card should be sizable enough to run X.org (desktop) at least on the host Pi and reliable, so that reimaging the SD cards is not a frequent process. |
| GPS Receiver | Adafruit Ultimate GPS HAT for Raspberry Pi - Mini Kit | https://www.adafruit.com/product/2324 | Get GPS signal from satellites. |
| GPS Antenna | GPS Antenna - External Active Antenna - 3-5V 28dB 5 Meter SMA | https://www.adafruit.com/product/960 | Extend the antenna for the GPS receiver to boost reception while indoors. |
| NIST Atomic Clock Receiver | CANADUINO 60kHz Atomic Clock Receiver Module V3 WWVB MSF JJY60  | https://www.amazon.com/dp/B01KH3VEGS | Get time from NIST broadcast. |
| Pi Case | A custom case designed by Cole Briggs. | [time-server/assets/4 Pi Tower.zip](https://github.com/nathanharmon1/time-server/raw/main/assets/4%20Pi%20Tower.zip) - [License](https://github.com/nathanharmon1/time-server/blob/main/assets/4%20Pi%20Tower.zip.license.md). | Case is designed for 4 Raspberry Pi 4 Model B 2GB with receiver/RTC HATs and power supplies. |