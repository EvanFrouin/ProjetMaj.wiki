# Tools
To realize the next step you might need some useful tools:
* ettercap

# Hardware
We are going to use a [Kali Linux](https://www.kali.org/downloads/) VM with a Wireless [Archer T3U Plus](https://www.tp-link.com/us/home-networking/usb-adapter/archer-t3u-plus/) USB Adapatator from Tp-Link.

> **Note 1**: Any other VM which runs the tools needed would be great.

> **Note 2**: Don't forget to add your Wireless USB Adaptateur as a USB device on your VM and to have the drivers needed. There is the one compatible with most of them: [RTL8812xx](https://github.com/nlkguy/archer-t2u-plus-linux).

# Step1 - Set the Ettercap Filters

We are going to create a filter to change the data transmitted by the MQTT protocol. To begin, we are going to open the tab `Filters` and select `Load a filter...`. It will help us to find the directory of the filters and add our won filter.

> **Note 3**: You should have read the Wiki [ARP Spoofing](https://github.com/EvanFrouin/ProjetMaj/wiki/MiTM---ARP-Spoofing) before doing this attack.

# Step2 - Create the Ettercap Filters file

We are going to copy the filter `etter.filter.examples` and use it as a base of our work. In our case, we have different sensors and we decide to alternate the data of the ECG sensor, the temperature, and the humidity sensor. 

# Step3 - Compile the Filter

We need to compile our filter before loading with the following command:

`etterfilter etter.filter -o etter.filter.<output>`


# Step4 - Add the Filter

We are now able to load the file and change ALL the traffic that will come to the target. You will find there an example of a filter for some data through an MQTT protocol.