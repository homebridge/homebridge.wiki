[comment]: <> (The requirements listed here should be kept in sync with https://github.com/homebridge/verified)
[comment]: <> (If you have a suggestion for additional requirements or think a requirement should be removed please start a discussion there.)

Homebridge plugins that are marked as **Verified** have been reviewed by the Homebridge project team to ensure they meet some basic requirements that encourage best practices and a trouble-free user experience.

## Requirements

Plugins marked as **Verified** have been tested to ensure they meet the following requirements:

* The plugin must successfully install.
* The plugin must implement the [Homebridge Plugin Settings GUI](https://github.com/oznu/homebridge-config-ui-x/wiki/Developers:-Plugin-Settings-GUI).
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

| Plugin                                                                                              |                                                                 
|-----------------------------------------------------------------------------------------------------|
| [homebridge-adt-pulse](https://github.com/mrjackyliang/homebridge-adt-pulse)                        |
| [homebridge-alexa](https://github.com/NorthernMan54/homebridge-alexa)                               |
| [homebridge-apple-tv-remote](https://github.com/lukasroegner/homebridge-apple-tv-remote)            |
| [homebridge-automower](https://github.com/nicoduj/homebridge-automower)                             |
| [homebridge-blinds](https://github.com/dxdc/homebridge-blinds)                                      |
| [homebridge-bravia](https://github.com/normen/homebridge-bravia)                                    |
| [homebridge-button-platform](https://github.com/djelibeybi/homebridge-button-platform)              |
| [homebridge-camera-ffmpeg](https://github.com/KhaosT/homebridge-camera-ffmpeg)                      | 
| [homebridge-chamberlain](https://github.com/iRayanKhan/homebridge-chamberlain)                      |
| [homebridge-denon-heos](https://github.com/Martvvliet/homebridge-denon-heos)                         |
| [homebridge-denon-tv](https://github.com/grzegorz914/homebridge-denon-tv)                           |
| [homebridge-ecoplug](https://github.com/Danimal4326/homebridge-ecoplug)                             |
| [homebridge-dummy](https://github.com/nfarina/homebridge-dummy)                                     | 
| [homebridge-dyson-pure-cool](https://github.com/lukasroegner/homebridge-dyson-pure-cool)            |
| [homebridge-evohome](https://github.com/luc-ass/homebridge-evohome)                                 |
| [homebridge-harmony](https://github.com/nicoduj/homebridge-harmony)                                 |
| [homebridge-homeconnect](https://github.com/thoukydides/homebridge-homeconnect)                     |
| [homebridge-hue](https://github.com/ebaauw/homebridge-hue)                                          |
| [homebridge-gogogate2](https://github.com/nicoduj/homebridge-gogogate2)                             |
| [homebridge-gsh](https://github.com/oznu/homebridge-gsh)                                            |
| [homebridge-homeqtt-alarm](https://github.com/nzbullet/homebridge-homeqtt-alarm)                    |
| [homebridge-honeywell-home](https://github.com/donavanbecker/homebridge-honeywell-home)             | 
| [homebridge-kodi](https://github.com/DeutscheMark/homebridge-kodi)                                  |
| [homebridge-landroid](https://github.com/normen/homebridge-landroid)                                |
| [homebridge-lgwebos-tv](https://github.com/grzegorz914/homebridge-lgwebos-tv)                       |
| [homebridge-litter-robot-connect](https://github.com/ryanleesmith/homebridge-litter-robot-connect)  |
| [homebridge-meross](https://github.com/donavanbecker/homebridge-meross)                             |
| [homebridge-messenger](https://github.com/potrudeau/homebridge-messenger)                           |
| [homebridge-milighthub-platform](https://github.com/normen/homebridge-milighthub-platform)          |
| [homebridge-moodo](https://github.com/moodoapplication/homebridge-moodo)                            |
| [homebridge-mqttthing](https://github.com/arachnetech/homebridge-mqttthing)                         |
| [homebridge-mysmartblinds-bridge](https://github.com/apexad/homebridge-mysmartblinds-bridge)        |
| [homebridge-nest-cam2](https://github.com/Brandawg93/homebridge-nest-cam2)                          |
| [homebridge-nest](https://github.com/chrisjshull/homebridge-nest)                                   |
| [homebridge-openwebif-tv](https://github.com/grzegorz914/homebridge-openwebif-tv)                   |
| [homebridge-pc-volume](https://github.com/JosephDuffy/homebridge-pc-volume)                         |
| [homebridge-pihole](https://github.com/arendruni/homebridge-pihole)                                 |
| [homebridge-platform-wemo](https://github.com/donavanbecker/homebridge-platform-wemo)               |
| [homebridge-presence-switch-msgraph](https://github.com/estruyf/homebridge-presence-switch-msgraph) |
| [homebridge-ring](https://github.com/dgreif/ring)                                                   |
| [homebridge-rpi](https://github.com/ebaauw/homebridge-rpi)                                          |
| [homebridge-scout](https://github.com/jordanryanmoore/homebridge-scout)                             |
| [homebridge-securitysystem](https://github.com/MiguelRipoll23/homebridge-securitysystem)            |
| [homebridge-skybell](https://github.com/thoukydides/homebridge-skybell)                             |
| [homebridge-sonos](https://github.com/nfarina/homebridge-sonos)                                     | 
| [homebridge-sonos-multiroom](https://github.com/lukasroegner/homebridge-sonos-multiroom)            |
| [homebridge-tesla](https://github.com/nfarina/homebridge-tesla)                                     | 
| [homebridge-weather-plus](https://github.com/naofireblade/homebridge-weather-plus)                  | 
| [homebridge-ws](https://github.com/ebaauw/homebridge-ws)                                            | 
| [homebridge-xbox-tv](https://github.com/grzegorz914/homebridge-xbox-tv)                             | 
| [homebridge-zp](https://github.com/ebaauw/homebridge-zp)                                            | 

## How To Get Your Plugin Verified

See https://github.com/homebridge/verified