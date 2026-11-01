[comment]: <> (PLEASE DO NOT UPDATE THESE INSTRUCTIONS UNLESS YOU HAVE TESTED THE CHANGE THOROUGHLY!)

This guide provides step-by-step instructions to show you how to install Homebridge on Synology DSM 7.2 or newer.

- [Prerequisites](#prerequisites)
- [Installing Homebridge](#installing-homebridge)
    + [Add the Homebridge Package Source](#add-the-homebridge-package-source)
    + [Install Homebridge Package](#install-homebridge-package)
    + [Recommended Post-Install Steps](#recommended-post-install-steps)
    + [Complete: Login to the Homebridge UI](#complete-login-to-the-homebridge-ui)
- [Multiple Instances](#multiple-instances)
- [Updating](#updating)
- [How To Uninstall Homebridge](#how-to-uninstall-homebridge)
- [Configuration Reference](#configuration-reference)

# Prerequisites

Before you get started, make sure you have the following ready:

* A supported Synology NAS running DSM 7.2 or newer. Synology only offers its Node.js v22 package on DSM 7.2 and newer.

Supported models:

* **x86_64** - All 64-bit Intel / AMD CPU models
* **rtd1296** (armv8) - DS420j, DS220j, RS819, DS418, DS218, DS218play, DS118
* **rtd1619b** (armv8) - DS124, DS223, DS223j, DS423
* **armada37xx** (armv8) - DS120j, DS119j
* **armada38x** (armv7) - DS419slim, DS218j, RS217, RS816, DS416j, DS416slim, DS216, DS216j, DS116
* **alpine** (armv7) - DS1817, DS1517, DS416, DS1515, DS715, DS215+

Unsupported models (Synology does not offer its Node.js v22 package for these, or Node.js does not run on them):

* **comcerto2k** - DS414j
* **evansport** (i686) - DS414play, DS415play
* **alpine** (armv7) - DS2015xs

# Installing Homebridge

This package will deploy Homebridge and the Homebridge UI natively on your Synology NAS. It will create a new shared named `homebridge` to store the Homebridge configuration and user data.

This package uses the Node.js v22 package supplied by Synology.

## Add the Homebridge Package Source

Adding the package source lets Package Center find the right package for your NAS, and offer new versions of it.

1. Open Package Center in DSM and select `Settings`.
2. Select the `Package Sources` tab.
3. Click `Add`.
4. In `Name`, enter `Homebridge`.
5. In `Location`, enter `https://synology.homebridge.io`.
6. Click `OK`.

## Install Homebridge Package

1. Go back to Package Center and search for `Homebridge`.
2. Click on the `Homebridge` package, then select `Install`. Package Center also installs Synology's Node.js v22 package if you do not have it.
3. Click `Agree` when warned about using a package from an unknown publisher.
4. Click `Done` to confirm installation.

You can also download the `.spk` file for your model from the [releases page](https://github.com/homebridge/homebridge-syno-spk/releases/latest) and install it with `Manual Install` in Package Center. The rtd1619b models use the rtd1296 file.

*Please note low power devices may take 10-15 minutes to install the package.*

## Recommended Post-Install Steps

* [Enable compiling native modules](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Enable-Compiling-Of-Native-Modules)
* [Install ffmpeg with libfdk_aac](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-ffmpeg-with-libfdk_aac)
* [Install git](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Install-git)

## Complete: Login to the Homebridge UI

The [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x) web interface will allow you to install, remove and update plugins, and modify the Homebridge config.json and manage other aspects of your Homebridge service.

Once the install has completed, a new Homebridge menu item will be shown in DSM which will open the Homebridge UI or you can navigate to:

```
http://<ip address of your synology nas>:8581
```

If you have the Synology Firewall enabled, make a rule to allow access to port `8581` and the port Homebridge was assigned to. Make sure you are connecting to the LOCAL IP ADDRESS of your NAS, using the QuickConnect URL is unlikely to work.

# Multiple Instances

This installation method does not support multiple instances. Use [[Child Bridges]] instead.

# Updating

Update Homebridge, the Homebridge UI and your plugins from the Homebridge UI, the same as on any other system.

Package Center updates the package itself, when a new version is released. Synology's Node.js v22 package is also updated from Package Center. The `hb-service update-node` command does not work on Synology.

# How To Uninstall Homebridge

You can uninstall Homebridge from Package Center.

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Homebridge using the instructions below.

|                            | File Location / Command                               |
|----------------------------|-------------------------------------------------------|
| **Config File Path**       | `/volume1/homebridge/config.json`                     |
| **Storage Path**           | `/volume1/homebridge`                                 |
| **Plugin Path**            | `/volume1/homebridge/node_modules`                    |
| **Node Path**              | `/var/packages/Node.js_v22/target/usr/local/bin/node` |
| **Restart Command**        | `sudo hb-service restart`                             |
| **View Logs Command**      | `sudo hb-service logs`                                |
| **Install Plugin**         | `sudo hb-service add homebridge-example`              |
| **Remove Plugin**          | `sudo hb-service remove homebridge-example`           |
| **Enter Homebridge Shell** | `sudo hb-shell`                                       |

The Homebridge Synology Package is maintained by this project: https://github.com/homebridge/homebridge-syno-spk