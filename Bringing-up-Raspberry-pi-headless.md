# Required components:
* Raspberry PI
* Computer/Laptop
* SD Card Reader (for flashing pi sd card)
* LAN Cable to connect raspberry pi to the internet

# Guide/Reference used
Tutorial - [http://www.circuitbasics.com/raspberry-pi-basics-setup-without-monitor-keyboard-headless-mode/](http://www.circuitbasics.com/raspberry-pi-basics-setup-without-monitor-keyboard-headless-mode/)

# Softwares Required
* SD Card Formatter
* BalenaEtcher for flashing Raspbian
* Raspbian OS for pi
* Advanced IP Scanner
* Putty

# Notes

- I used the above link and the components to format the SD card, Install the Raspbian OS - Went well
- Using Advanced Scanner, I was able to find the list of devices and their IP in my network. Noted down pi's IP address
- Connecting using putty
- - Connection failed at first try. Further googling I came to know that the latest raspbian OS doesn't enable ssh on the pi by default and it has to be manually enabled
- - To manually enable on the headless system: Take the SD card and connect to the computer. Open the partition and create an "ssh" file (a file named ssh without Extention). This will enable ssh on the pi
- - Connect the SD card back on the pi
- - Now connect through putty as mentioned in the video - Went well

- Open the rasp configuration using 'sudo raspi-config'
- Based on the video, expanded the file system
- In advanced option, enabled VNC server so remote access or GUI interface can be used

- Using VNC client, enter the IP address, user name and password to login into the pi - success!!

Note: Change the Password through the Putty to be secure

- Through VNC viewer, connect the pi to your wifi system