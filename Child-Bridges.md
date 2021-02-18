## This feature is currently only available in the [Homebridge v1.3.0 Beta](https://github.com/homebridge/homebridge/wiki/Homebridge-Beta-Testing) builds.

If you would like to try out this feature, or help test it, please see the [[Homebridge Beta Testing]] page for instructions on how to install the latest beta build.

## Overview

This preview feature allows any Homebridge platform or accessory to optionally run as its own independent accessory, separate from the main bridge, and in an isolated process. There are several reasons / benefits from doing this:

* Isolate plugin code from the main bridge - in this mode the plugin will run in its own child process, preventing it from ever crashing the main bridge if a fatal exception occurs. 
* If the plugin process does crash, Homebridge will automatically restart it, without impacting the main bridge or other plugins.
* The plugin is protected from dependency polution caused by other plugins (rarely happens).
* Isolate slow plugins, preventing them from slowing down the main bridge or other plugins - HomeKit requests the status of all the accessories on a single bridge  when the Home app is opened, as a result the response time is only as fast as your slowest plugin. Loading your accessory / platform as a separate bridge will allow HomeKit to make concurrent requests.
* Easily work around the 149 accessory limitation of a bridge without having to run multiple instances.
* Run multiple instances of platform-based plugins (for example, connecting two different Ring accounts using the `homebridge-ring` plugin).
* Prevent static platform plugins from blocking the main bridge or other plugins while it initialises (for example, `homebridge-hue` while it is trying to discover the Hue/Deconz bridge) 
* Gain all the benefits of running multiple instances of Homebridge without the management overhead.

This will work with all existing plugins without requiring any code changes. 

## How

You can use the Homebridge UI to enable the feature by selecting the `Bridge Settings` option from any plugin:

![image](https://user-images.githubusercontent.com/3979615/106237586-38d19900-6253-11eb-8fd7-92728644c0b9.png)


If you don't use the Homebridge UI, you can also manually add the require config to each platform/accessory config block you want to be exposed as a separate bridge:

> Make sure the username is unique! It must not be the same as the main bridge or another other bridged plugin!

```json
"_bridge": {
    "username": "0E:B8:2B:20:76:36"
}
```

You can also optionally set the following:

* `pin` - optional - defaults to the same as the main bridge
* `port` - optional - defaults to a random unused port assigned
* `name` - optional - defaults to accessory/platform name
* `model` - optional - defaults to same as main bridge
* `manufacturer` - optional - defaults to same as main bridge
* `setupID` - optional - default to randomly generated unique setup id

After restarting Homebridge, you will need to pair the child bridge separately, either by scanning the QR code shown for the accessory or platform in the Homebridge UI; or manually:

1. Open the Home App
2. `Add Accessory`
3. `I Don't have a Code or Cannot Scan`
4.  Select platform/accessory
5. Enter PIN (default same as main bridge)

## Homebridge UI Integration

The Homebridge UI provides users with a simple way to toggle this feature on or off per platform / accessory (generating a unique username etc). 

It also displays a QR code and the current paired status of each bridge.

<p align="center">
<img alt="homebridge child bridge pairing" src="https://user-images.githubusercontent.com/3979615/106985952-7f2c7800-67be-11eb-8b90-0a81d3cb8aba.png" width="600px">
</p>

### hb-service features

When running Homebridge with `hb-service` users can also:

* Users can also restart individual platforms/accessories.
* Add an optional child bridge status widget to Homebridge UI dashboard (click the add widget button). This will show the current status of each child bridge, and allow users to restart a single bridge right from the dashboard.

<p align="center">
<img alt="homebridge child bridge widget" src="https://user-images.githubusercontent.com/3979615/106985707-07f6e400-67be-11eb-9bd3-145a9956c764.png">
</p>

## System Resource Usage

Each child bridge spawns it's own Node.js process, this takes a certain amount of system RAM (usually 20-30 MB) and CPU resources. You should keep track of the available resources on your system before spawning too many child bridges.

Using the "Ciao" mDNS Advertiser will reduce CPU usage significantly.
