[comment]: <> (PLEASE DO NOT UPDATE THESE INSTRUCTIONS UNLESS YOU HAVE TESTED THE CHANGE THOROUGHLY!)

This guide provides step-by-step instructions to show you how to install Homebridge on Windows 10 Enterprise, Pro, or Education x64 using a Hyper-V virtual machine running Ubuntu Linux that will automatically start on boot.

- [Prerequisites](#prerequisites)
- [Enable the Hyper-V Role](#enable-the-hyper-v-role)
- [Create External Virtual Switch](#create-external-virtual-switch)
- [Create Ubuntu Virtual Machine](#create-ubuntu-virtual-machine)
- [Install Homebridge](#install-homebridge)
  * [Step 1: Install Node.js](#step-1-install-nodejs)
  * [Step 2: Install Homebridge and Homebridge Config UI X](#step-2-install-homebridge-and-homebridge-config-ui-x)
  * [Step 3: Login to Homebridge Config UI X](#step-3-login-to-homebridge-config-ui-x)
  * [Step 4: Close Hyper-V Manager](#step-4-close-hyper-v-manager)
- [How To Uninstall Homebridge](#how-to-uninstall-homebridge)
- [Multiple Instances](#multiple-instances)
- [Major Node.js Version Updates](#major-nodejs-version-updates)
- [Configuration Reference](#configuration-reference)

# Prerequisites

Before you get started, make sure you have the following ready:

* A computer running an update-to-date version of Windows 10 Enterprise, Pro, or Education 64 bit (Windows 10 Home edition is **NOT** supported as it cannot run Hyper-V).
* VT-x / AMD-V capability enabled in your system BIOS.
* An account with Administrator Privileges.

# Enable the Hyper-V Role

1. Right click on the Windows button and select 'Apps and Features'.
2. Select **Programs and Features** on the right under related settings.
3. Select **Turn Windows Features on or off**.
4. Select **Hyper-V** and click **OK**.

<p align="center">
  <img alt="homebridge-win-10-enable-hyper-v" src="https://user-images.githubusercontent.com/3979615/85977323-c039fe00-ba1f-11ea-9adb-f939b02d2476.png">
</p>

When the installation has completed you are prompted to restart your computer.

# Create External Virtual Switch

You will need to create a new virtual switch that will allow the Homebridge virtual machine to connect to your local network.

1. Open **Hyper-V Manager**. A quick way to do this is by hitting the Windows button or key then type "Hyper-V Manager".
2. Select the server in the left pane, or click "Connect to Server..." in the right pane, then select **Local Computer** and click **OK**.
3. In Hyper-V Manager, select **Virtual Switch Manager...** from the 'Actions' menu on the right.
4. Under the 'Virtual Switches' section, select **New virtual network switch**.
5. Under 'What type of virtual switch do you want to create?', select **External**.
6. Select the **Create Virtual Switch** button.
7. Under 'Virtual Switch Properties', give the new switch a name such as **External VM Switch**.
8. Under 'Connection Type', ensure that "External Network" and "Allow management operating system to share this network addapter" has been selected.
9. Select the physical network card to be paired with the new virtual switch. This is the network card that is physically connected to the network, such as your ethernet or WiFi adapter.

<p align="center">
  <img alt="homebridge-win-10-hyper-v-create-virtual-switch" src="https://user-images.githubusercontent.com/3979615/85977876-cc728b00-ba20-11ea-8ca1-c03f76c69ede.png">
</p>

10. Select **Apply** to create the virtual switch. At this point you will most likely see the following message. Click **Yes** to continue.

<p align="center">
  <img alt="homebridge-win-10-hyper-v-create-virtual-switch-apply-changes" src="https://user-images.githubusercontent.com/3979615/85977953-f7f57580-ba20-11ea-9a7a-f44476eac58c.png">
</p>

11. Select **OK** to close the Virtual Switch Manager Window.

# Create Ubuntu Virtual Machine

1. In Hyper-V Manager, select **Quick Create...** from the 'Actions' menu on the right.
2. Under "Select an operating system" choose **Ubuntu 20.04**.
3. Click **More Options**.
4. Change the "Name" to **Homebridge**.
5. Set the "Network" to **External VM Switch** (created in the previous step).
6. Click **Create Virtual Machine**

<p align="center">
  <img width="600px alt="homebridge-win-10-hyper-v-quick-create" src="https://user-images.githubusercontent.com/3979615/85978973-0a70ae80-ba23-11ea-8675-651f8170481b.png">
</p>

The virtual machine image will now download and install. Once the virtual machine is ready, you will see this window:

<p align="center">
  <img width="600px alt="homebridge-win-10-hyper-v-vm-created" src="https://user-images.githubusercontent.com/3979615/85979352-a7cbe280-ba23-11ea-8e6b-93c4f0c89975.png">
</p>

1. Click on **Edit Settings**.
2. Click **Memory** under the hardware section on the left.
3. Lower the "Maximum RAM" value to **2048** (or whatever is suitable for your system, you can edit this value again later if required).
5. Click **OK**. 
4. Click **Connect**.
6. Click **Start**.

Once Ubuntu starts, follow the wizard to setup your VM, when prompted for a username, use `homebridge`:

<p align="center">
  <img width="600px alt="homebridge-win-10-hyper-v-create-user" src="https://user-images.githubusercontent.com/3979615/85979836-959e7400-ba24-11ea-9c34-25788defd2d2.png">
</p>

# Install Homebridge

Open the "Terminal" app in Ubuntu. You may also want to open this wiki guide in the Ubuntu VM so you can copy and paste the commands below.

<p align="center">
  <img alt="homebridge-win-10-hyper-v-ubuntu-terminal" src="https://user-images.githubusercontent.com/3979615/85980090-0fcef880-ba25-11ea-99b6-89986900f808.png">
</p>

## Step 1: Install Node.js

Install the LTS version of Node.js from the official repository, as well as additional dependencies.

```bash
# install curl
sudo apt-get install -y curl 

# setup repo
curl -sL https://deb.nodesource.com/setup_12.x | sudo bash -

# install Node.js
sudo apt-get install -y nodejs gcc g++ make python

# test node is working
node -v
```

## Step 2: Install Homebridge and Homebridge Config UI X

Install Homebridge and Homebridge Config UI X using the following command:

```
sudo npm install -g --unsafe-perm homebridge homebridge-config-ui-x
```

To setup Homebridge as a service that will start on boot you can use the provided `hb-service` command.

```
sudo hb-service install --user homebridge
```

<p align="center">
  <img width="600px" src="https://user-images.githubusercontent.com/3979615/71888439-4291e580-3194-11ea-8687-a3d58f94ba47.gif">
</p>

This command will do everything that is required to setup Homebridge and the Homebridge UI as a service on your system, it will create the `homebridge` user if it does not already exist, and create the default Homebridge `config.json` under `/var/lib/homebridge` if it does not already exist.

When setting up Homebridge as a service using this command, the UI will stay online even if Homebridge is crashing due to a bad plugin or configuration error.

## Step 3: Login to Homebridge Config UI X

The [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge config.json and manage other aspects of your Homebridge service.

Login to the web interface by going to `http://<ip address of your server>:8581`. You can access this site using any device on your local network.

The default user is `admin` with password `admin`.

To find the IP address of your server you can run:

```
hostname -I
```

<p align="center">
  <img width="600px" src="https://user-images.githubusercontent.com/3979615/71886653-b16d3f80-3190-11ea-9ff8-49dc4ae4fff0.png">
</p>

Review the [Configuration Reference](#configuration-reference) at the bottom of this guide.

## Step 4: Close Hyper-V Manager

You can safely close the Hyper-V Manager and Virtual Machine windows. The Homebridge virtual machine will continue to run in the background, and will automatically start when your computer restarts.

You can access the Ubuntu Desktop again at any time by opening the Hyper-V Manager app and double clicking on the Homebridge virtual machine.

# How To Uninstall Homebridge

You can remove the Homebridge Hyper-V Virtual Machine using the Hyper-V Manager program. You will need to stop the VM before you are able to delete it.

# Multiple Instances

Some users like to run multiple instances of Homebridge. You can use a single Hyper-V Virtual Machine to run as many instances of Homebridge as you like.

The `hb-service` command makes this easy to do via the `--service-name` flag.

[See the `hb-service` documentation for instructions.](https://github.com/oznu/homebridge-config-ui-x/wiki/Homebridge-Service-Command#multiple-instances)

# Major Node.js Version Updates

To update Node.js to the latest LTS version of Node.js run the following command in the Ubuntu Terminal app:

```
sudo hb-service update-node
```

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Homebridge using the instructions below.

|                               | File Location / Command                  |
|-------------------------------|------------------------------------------|
| **Config File Path**          | `/var/lib/homebridge/config.json`        |
| **Storage Path**              | `/var/lib/homebridge`                    |
| **Restart Command**           | `sudo hb-service restart`                |
| **Stop Command**              | `sudo hb-service stop`                   |
| **Start Command**             | `sudo hb-service start`                  |
| **View Logs Command**         | `sudo hb-service logs`                   |
| **Systemd Service File**      | `/etc/systemd/system/homebridge.service` |
| **Systemd Env File**          | `/etc/default/homebridge`                |
