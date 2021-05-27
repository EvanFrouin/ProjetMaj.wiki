# Tools
To realize the next step you might need some useful tools:
* ettercap

# Hardware
We are going to use a [Kali Linux](https://www.kali.org/downloads/) VM with a Wireless [Archer T3U Plus](https://www.tp-link.com/us/home-networking/usb-adapter/archer-t3u-plus/) USB Adapatator from Tp-Link.

> **Note 1**: Any other VM which runs the tools needed would be great.

> **Note 2**: Don't forget to add your Wireless USB Adaptateur as a USB device on your VM and to have the drivers needed. There is the one compatible with most of them: [RTL8812xx](https://github.com/nlkguy/archer-t2u-plus-linux).

# Step1 - Launch and set Ettercap GUI
We are going to use software already present on Kali which is very useful for a Man in The Middle attack. We are going to open the terminal and run:

`sudo ettercap -G`

A pop-up will appear to set up the interfaces. We will select `wlan0` as our `Primary Interface` to start the software.

> **Note 3**: You should be connected to the WiFi to do this attack through Wireless communication.

# Step 2 - Find the hosts

We are going to find the hosts present on the network. 
We will select `Hosts` and `Scan for hosts`. As soon as the scan is done, we can display the hosts with `Hosts List` in the same tab.
Our work is now to identify the IP address that we want to usurp with an `ARP Spoofing`.
We can select our target and click on `Add to Target1`.

# Step 3 - Launch the attack

We are going to click on the `earth icon` and then choose the `ARP Poisoning` attack. Some optional parameters will be presented. You should tick `Sniff remote connections`.
If you want to see the traffic you can display it with the tab `View` and select `Connections`.
We are now able to intercept every traffic and data going through our target!

# Step 4 - Enjoy!

Now that you can listen and see all the data exchange on the network, you are able to read `username` and `password` from a connection session if the login page doesn't have `HTTPS`. In general, we can get and understand all the non-encrypted data on the network.
