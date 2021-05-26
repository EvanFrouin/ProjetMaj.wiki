# Tools
To realise the next step you might need some usefool tools:
* airmon-ng
* airodump-ng
* aireplay-ng
* aircrack

# Hardware
We are going to use a [Kali Linux](https://www.kali.org/downloads/) VM with a Wireless [Archer T3U Plus](https://www.tp-link.com/us/home-networking/usb-adapter/archer-t3u-plus/) USB Adapatator from Tp-Link.

> **Note 1**: Any other VM which run the tools needed would be great.

> **Note 2**: Don't forget to add your Wireless USB Adaptateur as a USB device on your VM and to have the drivers needed. There is the one compatible with most of them: [RTL8812xx](https://github.com/nlkguy/archer-t2u-plus-linux).

# Step 1 - Configure the Wireless USB Adaptater
We would recommand you to start by updating the paquets:

`sudo apt update`

`sudo apt upgrade`

Then we will configure the Wireless USB Adaptater into monitor mode. We will begin by listing the wireless interfaces taht support monitor mode with:

`sudo airmon-ng`

> **Note 1**: If you don't see anything then verify that your Wireless USB Adaptateur is compatible and reinstall the drivers.
