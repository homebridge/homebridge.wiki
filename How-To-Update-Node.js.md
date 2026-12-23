Homebridge requires [Node.js](https://en.wikipedia.org/wiki/Node.js) installed on your system to run. You will need to update the Node.js runtime from time to time to enable support for new features.

Homebridge (and [verified plugins](https://github.com/homebridge/plugins/wiki/Verified-Plugins)) supports all current **Active** and **Maintenance** LTS releases of Node.js. At the time of writing, this means we support:

* ~~Node.js `18.x` until April 2025~~
* ~~Node.js `20.x` until April 2026~~
* Node.js `22.x` until April 2027 - from Homebridge v2.6.0, this means `v22.20.0` or later
* Node.js `24.x` from October 2025 until April 2028
* Node.js `26.x` from October 2026 until April 2029

<!-- https://github.com/nodejs/Release/blob/main/schedule.json -->

Homebridge does not support odd-numbered releases of Node.js, such as `23.x` and `25.x`.

## Should I Update Node.js?

Updating Node.js is not a risk-free exercise, so users should only do so when required.

* If you are running Node.js **v20.x** or below, now is a good time to update.
* If you are running Node.js **v22.12.0** or a later v22 release, there is no urgent need to update, as we will still be supporting this version until April 2027, however, you can still do so if you like.
* If you are running an **earlier v22 release** (v22.0.0 to v22.11.x), update to the latest v22 release before you update to Homebridge **v2.5.0** or later, which needs v22.12.0 or newer.
* If you are on a **32-bit ARM** system (for example 32-bit Raspberry Pi OS), you cannot go past v22. Node.js v24 and later only come in 64-bit builds for ARM. To use a newer Node.js, move to a 64-bit operating system.

## Does my operating system support an updated NodeJS

See [GLIBC requirements and update troubleshooting](https://github.com/homebridge/homebridge-config-ui-x/wiki/Troubleshooting#error---update-node---your-version-of-linux-does-not-meet-the-glibc-version) in the Homebridge UI wiki for the requirements checked by `hb-service update-node`.

## How To Update Node.js

If you have followed one of the [Homebridge Install Guides](https://github.com/homebridge/homebridge/wiki), you can refer to the guide for your platform to update Node.js.

### macOS and Linux

For **Linux** and **macOS** users, we have created a tool to help you safely update Node.js using `hb-service` (even if you aren't using `hb-service` to manage the process):

```shell
sudo hb-service update-node
```

This tool will only update Node.js if it can safely do so. If you've installed Node.js in a non-standard way, it will not change your system.

#### You can update to a newer major version by appending the major version number to the command:

```shell
sudo hb-service update-node 24
```

This will install the latest available version of Node.js 24.x (e.g., v24.22.2).

#### You can roll back to a previous version by appending the version number to the command:

```shell
sudo hb-service update-node 22.12.0
```

### Windows

**Windows** users can view update instructions [here](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Windows-10#major-nodejs-version-updates).

### Docker

Users running in Docker should update Node.js by pulling down the latest version of the [Homebridge Docker Image](https://github.com/homebridge/docker-homebridge). Please note that we moved the Homebridge Docker image into the homebridge domain in the spring of 2023, and if your install predates that, you will need to update the image location from `oznu/homebridge` to `homebridge/homebridge`.

While not recommended, you can also update inside the container using `hb-service update-node` and then restart manually.



## What To Avoid

It is important to update Node.js using the **same method** you originally used to install it, or using `hb-service update-node`.

* Do not update Node.js using instructions you found on some random site on the internet. 
* Avoid `nvm` or `n` - these are great tools for developers but require additional configuration when running Homebridge as a service user.

Failing to adhere to these guidelines will likely result in you having multiple copies of Node.js installed, which will cause many strange problems (if you have done this, see how to fix it on [Linux](https://github.com/homebridge/homebridge/wiki/How-To-Fix-Node.js-Install-Issues-On-Linux) and [macOS](https://github.com/homebridge/homebridge/wiki/How-To-Fix-Node.js-Install-Issues-On-macOS)).
