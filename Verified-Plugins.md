[comment]: <> (The requirements listed here should be kept in sync with https://github.com/homebridge/verified)
[comment]: <> (If you have a suggestion for additional requirements or think a requirement should be removed please start a discussion there.)

Homebridge plugins that are marked as **Verified** have been reviewed by the Homebridge project team to ensure they meet some basic requirements that encourage best practices and a trouble-free user experience.

## Requirements

Plugins marked as **Verified** have been tested to ensure they meet the following requirements:

* The plugin must successfully install.
* The plugin must impliment the [Homebridge Plugin Settings GUI](https://github.com/oznu/homebridge-config-ui-x/wiki/Developers:-Plugin-Settings-GUI).
* The plugin must not start unless it is configured.
* The plugin must not execute postinstall scripts that modify the users system in any way.
* The plugin must not contain any analytics or calls that enable the plugin developer to track you.
* The plugin must not throw unhandled exceptions, the plugin must catch and log it's own errors.
* The plugin must be published to npm and the source code available on GitHub.
* The plugin must run on all [Active LTS versions of Node.js](https://nodejs.org/en/about/releases/), at the time of writing this is Node.js v10 and v12.
* The plugin must not require the user to run Homebridge in a TTY or with non-standard startup parameters, even for initial configuration.
* If the plugin needs to write files to disk (cache, keys, etc.), it must store them inside the Homebridge storage directory.

## Verified Plugins

This number of verified plugins is still quite small as the **Verified By Homebridge** program is still in preview.

| Plugin                                                                                  | Description                                                                  |
|-----------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| [homebridge-alexa](https://github.com/NorthernMan54/homebridge-alexa)                   | Expose your homebridge controlled devices to Amazon Alexa.                   |
| [homebridge-camera-ffmpeg](https://github.com/KhaosT/homebridge-camera-ffmpeg)          | ffmpeg plugin for homebridge.                                                |
| [homebridge-chamberlain](https://github.com/iRayanKhan/homebridge-chamberlain)          | A Homebridge plugin for Chamberlain garage door openers with MyQ.              |
| [homebridge-dummy](https://github.com/nfarina/homebridge-dummy)                         | Dummy switches for Homebridge                                                |
| [homebridge-hue](https://github.com/ebaauw/homebridge-hue)                              | Homebridge plugin for Philips Hue and/or deCONZ                              |
| [homebridge-gsh](https://github.com/oznu/homebridge-gsh)                                | Allow Google Assistant to control your Homebridge accessories.                                       |
| [homebridge-homeqtt-alarm](https://github.com/nzbullet/homebridge-homeqtt-alarm)                                | Homebridge MQTT Security Alarm Plugin for HomeKit.                                     |
| [homebridge-honeywell-home](https://github.com/donavanbecker/homebridge-honeywell-home) | A Honeywell Home plugin for Homebridge.                                      |
| [homebridge-kodi](https://github.com/DeutscheMark/homebridge-kodi) | Homebridge plugin that provides details and controls for Kodi.                                      |
| [homebridge-nest-cam2](https://github.com/Brandawg93/homebridge-nest-cam2)                                       | Homebridge plugin for Nest Cameras |
| [homebridge-ring](https://github.com/dgreif/ring)                                       | Unofficial API for Ring Doorbells, Cameras, Alarm System, and Smart Lighting |
| [homebridge-sonos](https://github.com/nfarina/homebridge-sonos)                         | Sonos plugin for homebridge                                                  |
| [homebridge-tesla](https://github.com/nfarina/homebridge-tesla)                         | Tesla plugin for homebridge                                                  |
| [homebridge-ws](https://github.com/ebaauw/homebridge-ws)                                | Homebridege plugin for virtual weather station                               |
| [homebridge-zp](https://github.com/ebaauw/homebridge-zp)                                | Homebridge plugin for Sonos ZonePlayer                                       |

## How To Get Your Plugin Verified

See https://github.com/homebridge/verified