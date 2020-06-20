If you want to run Homebridge in a Linux Virtual Machine using VirtualBox, you will need set the VM to use the "Bridged Adapter" network mode.

This mode will ensure the VM is running on the same, "real" network as your other devices, instead of a virtual network created by Virtual Box. 

* **Attached to:** Bridged Adapter
* **Name:** *Select your main network adapter, Ethernet or WiFi*

![homebridge-virtual-box-network-settings](https://user-images.githubusercontent.com/3979615/85188699-07234780-b2ec-11ea-9b81-089023f7ff08.png)

You can then install the Linux distribution of your choice and follow the instructions on the Wiki to install Homebridge as a service:

* [[Install Homebridge on Debian or Ubuntu Linux]]