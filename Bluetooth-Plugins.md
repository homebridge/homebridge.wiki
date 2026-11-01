# Bluetooth Plugins

Most Homebridge plugins that make use of Bluetooth use the `noble` package, likely one of these forks:

- [@stoprocent/noble](https://www.npmjs.com/package/@stoprocent/noble)
- [@abandonware/noble](https://www.npmjs.com/package/@abandonware/noble)

The rest of this guide is meant for users of plugins which use this package.

## Plugins Using `noble` For BLE

Here is a subset of some of the **[verified plugins](https://github.com/homebridge/plugins/wiki/Verified-Plugins)** which use bluetooth (either directly, or through a wrapper library that itself uses `noble`):

|                                                                                                                                    | Plugin                                                                                                     |
|------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [@dr_chai/homebridge-airthings](https://www.npmjs.com/package/@dr_chai/homebridge-airthings)               |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-govee.png" width="50">         | [@homebridge-plugins/homebridge-govee](https://www.npmjs.com/package/@homebridge-plugins/homebridge-govee) |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-switchbot.png" width="50">     | [@switchbot/homebridge-switchbot](https://www.npmjs.com/package/@switchbot/homebridge-switchbot)           |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-ble-thermobeacon](https://www.npmjs.com/package/homebridge-ble-thermobeacon)                   |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-bold-ble](https://www.npmjs.com/package/homebridge-bold-ble)                                   |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-brewer](https://www.npmjs.com/package/homebridge-brewer)                                       |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-bthome](https://www.npmjs.com/package/homebridge-bthome)                                       |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-godox-tl](https://www.npmjs.com/package/homebridge-godox-tl)                                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-lanternic.png" width="50">     | [homebridge-lanternic](https://www.npmjs.com/package/homebridge-lanternic)                                 |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-lighthouse](https://www.npmjs.com/package/homebridge-lighthouse)                               |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-linak](https://www.npmjs.com/package/homebridge-linak)                                         |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-mi-hygrothermograph-hb2](https://www.npmjs.com/package/homebridge-mi-hygrothermograph-hb2)     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-pax-calima.png" width="50">    | [homebridge-pax-calima](https://www.npmjs.com/package/homebridge-pax-calima)                               |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-plugin-govee](https://www.npmjs.com/package/homebridge-plugin-govee)                           |

> **Note on `homebridge-linak`:** this plugin does control Bluetooth (LINAK standing desks), but it does not use `noble` itself — it shells out to a separate external tool (`idasen-controller`) which handles the Bluetooth connection. None of the `noble`/dbus troubleshooting below applies to it; see the plugin's own README for setup instead.

If you are using a plugin which uses a different package for BLE connectivity, refer to the plugin-specific instructions/guides.

## Plugins Using `node-ble` For BLE

These plugins talk to Bluetooth through [`node-ble`](https://www.npmjs.com/package/node-ble), which drives BlueZ over D-Bus rather than opening an HCI socket itself.

|                                                                                                                                  | Plugin                                                                                                      |
|------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-dyson-solarcycle-morph.png" width="50"> | [homebridge-dyson-solarcycle-morph](https://www.npmjs.com/package/homebridge-dyson-solarcycle-morph)       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-eliot-smart-control.png" width="50"> | [homebridge-eliot-smart-control](https://www.npmjs.com/package/homebridge-eliot-smart-control)             |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50"> | [homebridge-sleepys-elite](https://www.npmjs.com/package/homebridge-sleepys-elite)                         |

The **System Requirements** below still apply — BlueZ has to be installed, and under Docker the D-Bus socket still has to be passed into the container. What does **not** apply is the `setcap` step: that grants the Node binary raw-socket access for `noble`, and `node-ble` does not need it because BlueZ does the talking.


## System Requirements

### Raspberry Pi/Homebridge RPi Image (Raspbian)

If the Bluetooth does not initially work then you may need to run these commands in the Homebridge terminal:

```bash
$ sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev pi-bluetooth
$ sudo setcap cap_net_raw+eip $(eval readlink -f `which node`)
```

The second command may need to be run in a direct SSH terminal to the Pi rather than the terminal in the Homebridge UI. Don't be too concerned if it doesn't work.

### Other Debian Systems

```bash
$ sudo apt-get install bluetooth bluez libbluetooth-dev libudev-dev
$ sudo setcap cap_net_raw+eip $(eval readlink -f `which node`)
```

The second command may need to be run in a direct SSH terminal to the machine rather than the terminal in the Homebridge UI. Don't be too concerned if it doesn't work.

### macOS

Some plugins have reported success with BLE on macOS, others have reported no support.

The Bluetooth control may not work on the latest versions of macOS (even if `noble` is correctly installed). It seems that no discovered devices are reported to the plugin, see [noble issue #225](https://github.com/abandonware/noble/issues/225).

### Windows & Other Systems

See the [noble documentation](https://github.com/abandonware/noble#installation) for instructions specific to your system.

### Docker

For most systems, the Dbus socket is in `/run/dbus`. The socket must be available in the container for a Homebridge plugin to be able to connect to Dbus and access the Bluetooth adapter. When starting with docker run, this can be accomplished by adding `-v /run/dbus:/run/dbus:ro` to the command. If the Dbus socket is in `/var/run/dbus` on the host system, use `-v /var/run/dbus:/run/dbus:ro` instead.

If you are using Docker Compose, add something like the following (adjust as necessary) to your volumes section:

```
volumes:
  - /run/dbus:/run/dbus:ro
```

## Helpful BLE Issues

| Ref | Plugin                                                                          | Issue                                                                                              | Description                                                     |
|:---:|----------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------|
| 1   | [homebridge-switchbot](https://github.com/OpenWonderLabs/homebridge-switchbot/) | [#425](https://github.com/OpenWonderLabs/homebridge-switchbot/issues/425#issuecomment-1190864279) | Docker/Noble Issue                                              |
| 2   | [homebridge-switchbot](https://github.com/OpenWonderLabs/homebridge-switchbot/) | [#511](https://github.com/OpenWonderLabs/homebridge-switchbot/issues/511#issuecomment-1292801346) | Bluetooth HCI socket failing to download                        |
| 3   | [homebridge-switchbot](https://github.com/OpenWonderLabs/homebridge-switchbot/) | [#691](https://github.com/OpenWonderLabs/homebridge-switchbot/issues/691#issuecomment-1510001817) | 404 Error when installing and related system command failure    |
| 4   | [homebridge-switchbot](https://github.com/OpenWonderLabs/homebridge-switchbot/) | [#713](https://github.com/OpenWonderLabs/homebridge-switchbot/issues/713#issuecomment-1510022812) | fails due to missing file                                       |

### More Info Ref #3

1. SSH into the server
2. `cd /var/lib/homebridge/node_modules/@switchbot`
3. use `ls -a` to see all folders
4. due to the failed update you will most likely have 2 folders there, one has a dot at the beginning which makes it invisible (that's why you need to use ls -a). Rename both folders with `mv foldername foldername-backup`
5. open the Homebridge shell with `sudo hb-shell`
6. install the bluetooth-hci-socket manually via `npm i @abandonware/bluetooth-hci-socket`. This will remove some SwitchBot Plugin files and folders, but don't worry.
7. After finishing the installation, exit the hb-shell via `exit`
8. The folder with the dot at the beginning needs to be renamed to homebridge-switchbot with `mv .foldername-backup homebridge-switchbot`
9. Reboot time -> `sudo reboot`
10. Use the Homebridge UI to update the Switchbot plugin and afterwards use ssh to restart the server again.
11. Done


### More Info Ref #4
#### First
- @pmcdowall A workaround I found is by Installing Bluetooth tools in DSM [as referred to here.](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Enable-Compiling-Of-Native-Modules)

#### Second
- SSH into my Synology NAS and then;
    ```bash
    sudo hb-shell
    cd /volume1/homebridge/
    npm i @abandonware/bluetooth-hci-socket
    npm i @abandonware/noble
    ```
Exit the shell, return to Homebridge UI and update Switchbot.

#### Third
- In case anyone else is running into this issue and the fixes above didn't work for them, [reinstalling Entware](https://github.com/Entware/Entware/wiki/Install-on-Synology-NAS) and the [native BLE build dependencies](https://github.com/homebridge/homebridge-syno-spk/wiki/DSM-7:-Enable-Compiling-Of-Native-Modules) did the trick for me.

- It seems that sometime between my initial installation of the plugin and the most recent updates, something broke in my Entware environment that made the bluetooth-hci + noble builds fail.
