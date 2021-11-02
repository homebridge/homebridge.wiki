[comment]: <> (The requirements listed here should be kept in sync with https://github.com/homebridge/verified)
[comment]: <> (If you have a suggestion for additional requirements or think a requirement should be removed please start a discussion there.)

Homebridge plugins that are marked as **Verified** have been reviewed by the Homebridge project team to ensure they meet some basic requirements that encourage best practices and a trouble-free user experience.

## Requirements

Plugins marked as **Verified** have been tested to ensure they meet the following requirements:

* The plugin must successfully install.
* The plugin must implement the [Homebridge Plugin Settings GUI](https://github.com/oznu/homebridge-config-ui-x/wiki/Developers:-Plugin-Settings-GUI).
* The plugin must not start unless it is configured.
* The plugin must not execute post-install scripts that modify the users' system in any way.
* The plugin must not contain any analytics or calls that enable the plugin developer to track you.
* The plugin must not throw unhandled exceptions, the plugin must catch and log its own errors.
* The plugin must be published to npm and the source code available on GitHub.
  * A GitHub release - with patch notes - should be created for every new version of your plugin.
* The plugin must run on all [supported LTS versions of Node.js](https://nodejs.org/en/about/releases/), at the time of writing this is Node.js v12 and v14.
* The plugin must not require the user to run Homebridge in a TTY or with non-standard startup parameters, even for initial configuration.
* If the plugin needs to write files to disk (cache, keys, etc.), it must store them inside the Homebridge storage directory.

## How To Get Your Plugin Verified

See https://github.com/homebridge/verified

## Verified Plugins

These plugins have been verified by the Homebridge team:

| Plugin  |                                                                 
|---------|
| [@balansse/homebridge-vivint](https://www.npmjs.com/package/@balansse/homebridge-vivint) |
| [@jdes/homebridge-tost-corp-somfy-rts-web](https://www.npmjs.com/package/@jdes/homebridge-tost-corp-somfy-rts-web) |
| [@milo526/homebridge-tuya-web](https://www.npmjs.com/package/@milo526/homebridge-tuya-web) |
| [@puchupala/homebridge-nature-remo-multi-toggle-light](https://www.npmjs.com/package/@puchupala/homebridge-nature-remo-multi-toggle-light) |
| [@string-bean/homebridge-drayton-wiser](https://www.npmjs.com/package/@string-bean/homebridge-drayton-wiser) |
| [@switchbot/homebridge-switchbot-ble](https://www.npmjs.com/package/@switchbot/homebridge-switchbot-ble) |
| [homebridge-3em-energy-meter](https://www.npmjs.com/package/homebridge-3em-energy-meter) |
| [homebridge-433-arduino](https://www.npmjs.com/package/homebridge-433-arduino) |
| [homebridge-adt-pulse](https://www.npmjs.com/package/homebridge-adt-pulse) |
| [homebridge-advanced-timer](https://www.npmjs.com/package/homebridge-advanced-timer) |
| [homebridge-airport-express-playing](https://www.npmjs.com/package/homebridge-airport-express-playing) |
| [homebridge-airconditioner-mitsubishi-au-nz](https://www.npmjs.com/package/homebridge-airconditioner-mitsubishi-au-nz) |
| [homebridge-airzone-cloud](https://www.npmjs.com/package/homebridge-airzone-cloud) |
| [homebridge-aladdin-connect-garage-door](https://www.npmjs.com/package/homebridge-aladdin-connect-garage-door) |
| [homebridge-alexa](https://www.npmjs.com/package/homebridge-alexa) |
| [homebridge-alexa-player](https://www.npmjs.com/package/homebridge-alexa-player) |
| [homebridge-amazondash-mac](https://www.npmjs.com/package/homebridge-amazondash-mac) |
| [homebridge-apc-back-ups-hs500](https://www.npmjs.com/package/homebridge-apc-back-ups-hs500) |
| [homebridge-apple-tv-remote](https://www.npmjs.com/package/homebridge-apple-tv-remote) |
| [homebridge-aqicn](https://www.npmjs.com/package/homebridge-aqicn) |
| [homebridge-automower](https://www.npmjs.com/package/homebridge-automower) |
| [homebridge-awair2](https://www.npmjs.com/package/homebridge-awair2) |
| [homebridge-away-mode](https://www.npmjs.com/package/homebridge-away-mode) |
| [homebridge-balboa-spa](https://www.npmjs.com/package/homebridge-balboa-spa) |
| [homebridge-beoplay](https://www.npmjs.com/package/homebridge-beoplay) |
| [homebridge-blinds](https://www.npmjs.com/package/homebridge-blinds) |
| [homebridge-blinds-cmd](https://www.npmjs.com/package/homebridge-blinds-cmd) |
| [homebridge-blink-for-home](https://www.npmjs.com/package/homebridge-blink-for-home) |
| [homebridge-bond](https://www.npmjs.com/package/homebridge-bond) |
| [homebridge-bold](https://www.npmjs.com/package/homebridge-bold) |
| [homebridge-bravia](https://www.npmjs.com/package/homebridge-bravia) |
| [homebridge-bravia-tvos](https://www.npmjs.com/package/homebridge-bravia-tvos) |
| [homebridge-brewer](https://www.npmjs.com/package/homebridge-brewer) |
| [homebridge-broadlink-heater-cooler](https://www.npmjs.com/package/homebridge-broadlink-heater-cooler) |
| [homebridge-button-platform](https://www.npmjs.com/package/homebridge-button-platform) |
| [homebridge-camera-ffmpeg](https://www.npmjs.com/package/homebridge-camera-ffmpeg) |
| [homebridge-camera-ui](https://www.npmjs.com/package/homebridge-camera-ui) |
| [homebridge-carrier-infinity](https://www.npmjs.com/package/homebridge-carrier-infinity) |
| [homebridge-comelit-platform](https://www.npmjs.com/package/homebridge-comelit-platform) |
| [homebridge-comelit-sb-platform](https://www.npmjs.com/package/homebridge-comelit-sb-platform) |
| [homebridge-comelit-vedo-platform](https://www.npmjs.com/package/homebridge-comelit-vedo-platform) |
| [homebridge-config-ui-x](https://www.npmjs.com/package/homebridge-config-ui-x) |
| [homebridge-coviva-hager](https://www.npmjs.com/package/homebridge-coviva-hager) |
| [homebridge-dafang-mqtt-republish](https://www.npmjs.com/package/homebridge-dafang-mqtt-republish) |
| [homebridge-dahua-alerts](https://www.npmjs.com/package/homebridge-dahua-alerts) |
| [homebridge-daikin-local](https://www.npmjs.com/package/homebridge-daikin-local) |
| [homebridge-daikin-tempsensor-nocloud](https://www.npmjs.com/package/homebridge-daikin-tempsensor-nocloud) |
| [homebridge-deebot](https://www.npmjs.com/package/homebridge-deebot) |
| [homebridge-deebotecovacs](https://www.npmjs.com/package/homebridge-deebotecovacs) |
| [homebridge-delay-switch](https://www.npmjs.com/package/homebridge-delay-switch) |
| [homebridge-denon-heos](https://www.npmjs.com/package/homebridge-denon-heos) |
| [homebridge-denon-tv](https://www.npmjs.com/package/homebridge-denon-tv) |
| [homebridge-device-alive](https://www.npmjs.com/package/homebridge-device-alive) |
| [homebridge-doorbird](https://www.npmjs.com/package/homebridge-doorbird) |
| [homebridge-dummy](https://www.npmjs.com/package/homebridge-dummy) |
| [homebridge-dynamicapi](https://www.npmjs.com/package/homebridge-dynamicapi) |
| [homebridge-dyson-pure-cool](https://www.npmjs.com/package/homebridge-dyson-pure-cool) |
| [homebridge-ecoplug](https://www.npmjs.com/package/homebridge-ecoplug) |
| [homebridge-edomoticz](https://www.npmjs.com/package/homebridge-edomoticz) |
| [homebridge-electra-smart](https://www.npmjs.com/package/homebridge-electra-smart) |
| [homebridge-elkm1](https://www.npmjs.com/package/homebridge-elkm1) |
| [homebridge-enphase-envoy](https://www.npmjs.com/package/homebridge-enphase-envoy) |
| [homebridge-enviroplus](https://www.npmjs.com/package/homebridge-enviroplus) |
| [homebridge-envisalink](https://www.npmjs.com/package/homebridge-envisalink) |
| [homebridge-envisalink-ademco](https://www.npmjs.com/package/homebridge-envisalink-ademco) |
| [homebridge-eosstb](https://www.npmjs.com/package/homebridge-eosstb) |
| [homebridge-evohome](https://www.npmjs.com/package/homebridge-evohome) |
| [homebridge-eufy-security](https://www.npmjs.com/package/homebridge-eufy-security) |
| [homebridge-ewelink](https://www.npmjs.com/package/homebridge-ewelink) |
| [homebridge-exivo](https://www.npmjs.com/package/homebridge-exivo) |
| [homebridge-ezviz](https://www.npmjs.com/package/homebridge-ezviz) |
| [homebridge-fhem](https://www.npmjs.com/package/homebridge-fhem) |
| [homebridge-fibaro-hc3](https://www.npmjs.com/package/homebridge-fibaro-hc3) |
| [homebridge-fibaro-home-center](https://www.npmjs.com/package/homebridge-fibaro-home-center) |
| [homebridge-flair](https://www.npmjs.com/package/homebridge-flair) |
| [homebridge-fordpass](https://www.npmjs.com/package/homebridge-fordpass) |
| [homebridge-freebox-player-delta](https://www.npmjs.com/package/homebridge-freebox-player-delta) |
| [homebridge-fritz-platform](https://www.npmjs.com/package/homebridge-fritz-platform) |
| [homebridge-ftp-motion](https://www.npmjs.com/package/homebridge-ftp-motion) |
| [homebridge-glances](https://www.npmjs.com/package/homebridge-glances) |
| [homebridge-gogogate2](https://www.npmjs.com/package/homebridge-gogogate2) |
| [homebridge-govee](https://www.npmjs.com/package/homebridge-govee) |
| [homebridge-gpio-rgb-ledstrip](https://www.npmjs.com/package/homebridge-gpio-rgb-ledstrip) |
| [homebridge-gpio-rgbw-ledstrip](https://www.npmjs.com/package/homebridge-gpio-rgbw-ledstrip) |
| [homebridge-grohe-sense](https://www.npmjs.com/package/homebridge-grohe-sense) |
| [homebridge-gsh](https://www.npmjs.com/package/homebridge-gsh) |
| [homebridge-haieracbridge-platform](https://www.npmjs.com/package/homebridge-haieracbridge-platform) |
| [homebridge-haiku-senseme](https://www.npmjs.com/package/homebridge-haiku-senseme) |
| [homebridge-harmony](https://www.npmjs.com/package/homebridge-harmony) |
| [homebridge-hatch-baby-rest](https://www.npmjs.com/package/homebridge-hatch-baby-rest) |
| [homebridge-homeconnect](https://www.npmjs.com/package/homebridge-homeconnect) |
| [homebridge-homeqtt-alarm](https://www.npmjs.com/package/homebridge-homeqtt-alarm) |
| [homebridge-homeworks](https://www.npmjs.com/package/homebridge-homeworks) |
| [homebridge-honeywell-home](https://www.npmjs.com/package/homebridge-honeywell-home) |
| [homebridge-http-curtain](https://www.npmjs.com/package/homebridge-http-curtain) |
| [homebridge-hubitat-tonesto7](https://www.npmjs.com/package/homebridge-hubitat-tonesto7) |
| [homebridge-hue](https://www.npmjs.com/package/homebridge-hue) |
| [homebridge-hyundai-bluelink](https://www.npmjs.com/package/homebridge-hyundai-bluelink) |
| [homebridge-i6-bigassfans](https://www.npmjs.com/package/homebridge-i6-bigassfans) |
| [homebridge-intercom-automation-hat](https://www.npmjs.com/package/homebridge-intercom-automation-hat) |
| [homebridge-jablotron](https://www.npmjs.com/package/homebridge-jablotron) |
| [homebridge-jewish-calendar](https://www.npmjs.com/package/homebridge-jewish-calendar) |
| [homebridge-keylights](https://www.npmjs.com/package/homebridge-keylights) |
| [homebridge-kiwigrid](https://www.npmjs.com/package/homebridge-kiwigrid) |
| [homebridge-kodi](https://www.npmjs.com/package/homebridge-kodi) |
| [homebridge-konnected](https://www.npmjs.com/package/homebridge-konnected) |
| [homebridge-kumo](https://www.npmjs.com/package/homebridge-kumo) |
| [homebridge-landroid](https://www.npmjs.com/package/homebridge-landroid) |
| [homebridge-lg-thinq](https://www.npmjs.com/package/homebridge-lg-thinq) |
| [homebridge-lg-thinq-ac](https://www.npmjs.com/package/homebridge-lg-thinq-ac) |
| [homebridge-lgwebos-tv](https://www.npmjs.com/package/homebridge-lgwebos-tv) |
| [homebridge-lighthouse](https://www.npmjs.com/package/homebridge-lighthouse) |
| [homebridge-lightwaverf](https://www.npmjs.com/package/homebridge-lightwaverf) |
| [homebridge-litter-robot-connect](https://www.npmjs.com/package/homebridge-litter-robot-connect) |
| [homebridge-lutron-caseta-leap](https://www.npmjs.com/package/homebridge-lutron-caseta-leap) |
| [homebridge-luxtronik2](https://www.npmjs.com/package/homebridge-luxtronik2) |
| [homebridge-magic-occupancy](https://www.npmjs.com/package/homebridge-magic-occupancy) |
| [homebridge-magichome-dynamic-platform](https://www.npmjs.com/package/homebridge-magichome-dynamic-platform) |
| [homebridge-meraki-control](https://www.npmjs.com/package/homebridge-meraki-control) |
| [homebridge-mercedesme](https://www.npmjs.com/package/homebridge-mercedesme) |
| [homebridge-meross](https://www.npmjs.com/package/homebridge-meross) |
| [homebridge-meross-cloud](https://www.npmjs.com/package/homebridge-meross-cloud) |
| [homebridge-messenger](https://www.npmjs.com/package/homebridge-messenger) |
| [homebridge-mhacwifi1-lan](https://www.npmjs.com/package/homebridge-mhacwifi1-lan) |
| [homebridge-mi-humidifier](https://www.npmjs.com/package/homebridge-mi-humidifier) |
| [homebridge-mi-hygrothermograph](https://www.npmjs.com/package/homebridge-mi-hygrothermograph) |
| [homebridge-micronova-agua-iot-stove](https://www.npmjs.com/package/homebridge-micronova-agua-iot-stove) |
| [homebridge-midea-air](https://www.npmjs.com/package/homebridge-midea-air) |
| [homebridge-mieleathome](https://www.npmjs.com/package/homebridge-mieleathome) |
| [homebridge-mihome4u](https://www.npmjs.com/package/homebridge-mihome4u) |
| [homebridge-mihomegateway](https://www.npmjs.com/package/homebridge-mihomegateway) |
| [homebridge-milighthub-platform](https://www.npmjs.com/package/homebridge-milighthub-platform) |
| [homebridge-miot](https://www.npmjs.com/package/homebridge-miot) |
| [homebridge-mobilelink](https://www.npmjs.com/package/homebridge-mobilelink) |
| [homebridge-moodo](https://www.npmjs.com/package/homebridge-moodo) |
| [homebridge-mqtt](https://www.npmjs.com/package/homebridge-mqtt) |
| [homebridge-mqttthing](https://www.npmjs.com/package/homebridge-mqttthing) |
| [homebridge-music](https://www.npmjs.com/package/homebridge-music) |
| [homebridge-mylink](https://www.npmjs.com/package/homebridge-mylink) |
| [homebridge-myq](https://www.npmjs.com/package/homebridge-myq) |
| [homebridge-mysmartblinds-bridge](https://www.npmjs.com/package/homebridge-mysmartblinds-bridge) |
| [homebridge-naim-audio](https://www.npmjs.com/package/homebridge-naim-audio) |
| [homebridge-nb](https://www.npmjs.com/package/homebridge-nb) |
| [homebridge-nello](https://www.npmjs.com/package/homebridge-nello) |
| [homebridge-ness-d16x](https://www.npmjs.com/package/homebridge-ness-d16x) |
| [homebridge-nest](https://www.npmjs.com/package/homebridge-nest) |
| [homebridge-nest-cam](https://www.npmjs.com/package/homebridge-nest-cam) |
| [homebridge-network-presence](https://www.npmjs.com/package/homebridge-network-presence) |
| [homebridge-node-alarm-dot-com](https://www.npmjs.com/package/homebridge-node-alarm-dot-com) |
| [homebridge-noip](https://www.npmjs.com/package/homebridge-noip) |
| [homebridge-nukiio](https://www.npmjs.com/package/homebridge-nukiio) |
| [homebridge-nuvo](https://www.npmjs.com/package/homebridge-nuvo) |
| [homebridge-octoprint-motion](https://www.npmjs.com/package/homebridge-octoprint-motion) |
| [homebridge-octoprint-temp](https://www.npmjs.com/package/homebridge-octoprint-temp) |
| [homebridge-omnilink-platform](https://www.npmjs.com/package/homebridge-omnilink-platform) |
| [homebridge-onstar](https://www.npmjs.com/package/homebridge-onstar) |
| [homebridge-openrgb](https://www.npmjs.com/package/homebridge-openrgb) |
| [homebridge-orbit-irrigation](https://www.npmjs.com/package/homebridge-orbit-irrigation) |
| [homebridge-opensprinkler-api](https://www.npmjs.com/package/homebridge-opensprinkler-api) |
| [homebridge-openwebif-tv](https://www.npmjs.com/package/homebridge-openwebif-tv) |
| [homebridge-open-sesame](https://www.npmjs.com/package/homebridge-open-sesame) |
| [homebridge-oppo-udp](https://www.npmjs.com/package/homebridge-oppo-udp) |
| [homebridge-otgw](https://www.npmjs.com/package/homebridge-otgw) |
| [homebridge-overda-uranus](https://www.npmjs.com/package/homebridge-overda-uranus) |
| [homebridge-owfs](https://www.npmjs.com/package/homebridge-owfs) |
| [homebridge-p1](https://www.npmjs.com/package/homebridge-p1) |
| [homebridge-panasonic-air-conditioner](https://www.npmjs.com/package/homebridge-panasonic-air-conditioner) |
| [homebridge-pc-volume](https://www.npmjs.com/package/homebridge-pc-volume) |
| [homebridge-people-pro](https://www.npmjs.com/package/homebridge-people-pro) |
| [homebridge-petkit-feeder-mini](https://www.npmjs.com/package/homebridge-petkit-feeder-mini) |
| [homebridge-petsafe-smart-feed](https://www.npmjs.com/package/homebridge-petsafe-smart-feed) |
| [homebridge-philips-air](https://www.npmjs.com/package/homebridge-philips-air) |
| [homebridge-philips-android-tv](https://www.npmjs.com/package/homebridge-philips-android-tv) |
| [homebridge-pico](https://www.npmjs.com/package/homebridge-pico) |
| [homebridge-pihole](https://www.npmjs.com/package/homebridge-pihole) |
| [homebridge-platform-maxcube](https://www.npmjs.com/package/homebridge-platform-maxcube) |
| [homebridge-platform-orbit](https://www.npmjs.com/package/homebridge-platform-orbit) |
| [homebridge-plex-webhooks](https://www.npmjs.com/package/homebridge-plex-webhooks) |
| [homebridge-plugin-govee](https://www.npmjs.com/package/homebridge-plugin-govee) |
| [homebridge-plugin-update-check](https://www.npmjs.com/package/homebridge-plugin-update-check) |
| [homebridge-presence-switch-msgraph](https://www.npmjs.com/package/homebridge-presence-switch-msgraph) |
| [homebridge-presence-switch-slack](https://www.npmjs.com/package/homebridge-presence-switch-slack) |
| [homebridge-printer](https://www.npmjs.com/package/homebridge-printer) |
| [homebridge-programmable-http-switch](https://www.npmjs.com/package/homebridge-programmable-http-switch) |
| [homebridge-rachio-irrigation](https://www.npmjs.com/package/homebridge-rachio-irrigation) |
| [homebridge-rainbird](https://www.npmjs.com/package/homebridge-rainbird) |
| [homebridge-remootio](https://www.npmjs.com/package/homebridge-remootio) |
| [homebridge-ring](https://www.npmjs.com/package/homebridge-ring) |
| [homebridge-rinnai-touch-platform](https://www.npmjs.com/package/homebridge-rinnai-touch-platform) |
| [homebridge-robonect](https://www.npmjs.com/package/homebridge-robonect) |
| [homebridge-roomba2](https://www.npmjs.com/package/homebridge-roomba2) |
| [homebridge-roomme](https://www.npmjs.com/package/homebridge-roomme) |
| [homebridge-rpi](https://www.npmjs.com/package/homebridge-rpi) |
| [homebridge-rpi-rf-switch](https://www.npmjs.com/package/homebridge-rpi-rf-switch) |
| [homebridge-samsung-tizen](https://www.npmjs.com/package/homebridge-samsung-tizen) |
| [homebridge-samsungtv-2014](https://www.npmjs.com/package/homebridge-samsungtv-2014) |
| [homebridge-samsungtvht](https://www.npmjs.com/package/homebridge-samsungtvht) |
| [homebridge-saphi-tv](https://www.npmjs.com/package/homebridge-saphi-tv) |
| [homebridge-sc](https://www.npmjs.com/package/homebridge-sc) |
| [homebridge-schedule](https://www.npmjs.com/package/homebridge-schedule) |
| [homebridge-scout](https://www.npmjs.com/package/homebridge-scout) |
| [homebridge-securitysystem](https://www.npmjs.com/package/homebridge-securitysystem) |
| [homebridge-sensibo-ac](https://www.npmjs.com/package/homebridge-sensibo-ac) |
| [homebridge-sepsadsecurity](https://www.npmjs.com/package/homebridge-sepsadsecurity) |
| [homebridge-shelly](https://www.npmjs.com/package/homebridge-shelly) |
| [homebridge-sht3x](https://www.npmjs.com/package/homebridge-sht3x) |
| [homebridge-signalk](https://www.npmjs.com/package/homebridge-signalk) |
| [homebridge-simplisafe3](https://www.npmjs.com/package/homebridge-simplisafe3) |
| [homebridge-skybell](https://www.npmjs.com/package/homebridge-skybell) |
| [homebridge-sleepiq](https://www.npmjs.com/package/homebridge-sleepiq) |
| [homebridge-slide-shutter](https://www.npmjs.com/package/homebridge-slide-shutter) |
| [homebridge-smart-irrigation](https://www.npmjs.com/package/homebridge-smart-irrigation) |
| [homebridge-smartcielo](https://www.npmjs.com/package/homebridge-smartcielo) |
| [homebridge-smartdry](https://www.npmjs.com/package/homebridge-smartdry) |
| [homebridge-smartglass](https://www.npmjs.com/package/homebridge-smartglass) |
| [homebridge-smartthings](https://www.npmjs.com/package/homebridge-smartthings) |
| [homebridge-smtp-motion](https://www.npmjs.com/package/homebridge-smtp-motion) |
| [homebridge-soma](https://www.npmjs.com/package/homebridge-soma) |
| [homebridge-somfy-hotwired](https://www.npmjs.com/package/homebridge-somfy-hotwired) |
| [homebridge-somneo](https://www.npmjs.com/package/homebridge-somneo) |
| [homebridge-sonos](https://www.npmjs.com/package/homebridge-sonos) |
| [homebridge-sonos-multiroom](https://www.npmjs.com/package/homebridge-sonos-multiroom) |
| [homebridge-sonos-starter-track](https://www.npmjs.com/package/homebridge-sonos-starter-track) |
| [homebridge-sony-audio](https://www.npmjs.com/package/homebridge-sony-audio) |
| [homebridge-sp108e-platform](https://www.npmjs.com/package/homebridge-sp108e-platform) |
| [homebridge-stagekit](https://www.npmjs.com/package/homebridge-stagekit) |
| [homebridge-stagg-ekg-plus](https://www.npmjs.com/package/homebridge-stagg-ekg-plus) |
| [homebridge-star-projector](https://www.npmjs.com/package/homebridge-star-projector) |
| [homebridge-switchbot-for-mac](https://www.npmjs.com/package/homebridge-switchbot-for-mac) |
| [homebridge-switchbot](https://www.npmjs.com/package/homebridge-switchbot-openapi) |
| [homebridge-switcher-platform](https://www.npmjs.com/package/homebridge-switcher-platform) |
| [homebridge-tadiran-ac](https://www.npmjs.com/package/homebridge-tadiran-ac) |
| [homebridge-tado-ac](https://www.npmjs.com/package/homebridge-tado-ac) |
| [homebridge-tado-platform](https://www.npmjs.com/package/homebridge-tado-platform) |
| [homebridge-television-universal-control](https://www.npmjs.com/package/homebridge-television-universal-control) |
| [homebridge-tesla](https://www.npmjs.com/package/homebridge-tesla) |
| [homebridge-tesy-heater-v2](https://www.npmjs.com/package/homebridge-tesy-heater-v2) |
| [homebridge-texecom-connect](https://www.npmjs.com/package/homebridge-texecom-connect) |
| [homebridge-thermobit](https://www.npmjs.com/package/homebridge-thermobit) |
| [homebridge-tp-link-powerline](https://www.npmjs.com/package/homebridge-tp-link-powerline) |
| [homebridge-tplink-smarthome](https://www.npmjs.com/package/homebridge-tplink-smarthome) |
| [homebridge-tuya](https://www.npmjs.com/package/homebridge-tuya) |
| [homebridge-tuya-platform](https://www.npmjs.com/package/homebridge-tuya-platform) |
| [homebridge-twinkly](https://www.npmjs.com/package/homebridge-twinkly) |
| [homebridge-ueboom](https://www.npmjs.com/package/homebridge-ueboom) |
| [homebridge-unifi-protect](https://www.npmjs.com/package/homebridge-unifi-protect) |
| [homebridge-unifi-protect-camera-motion](https://www.npmjs.com/package/homebridge-unifi-protect-camera-motion) |
| [homebridge-vesync-v2](https://www.npmjs.com/package/homebridge-vesync-v2) |
| [homebridge-videodoorbell](https://www.npmjs.com/package/homebridge-videodoorbell) |
| [homebridge-vieramatic](https://www.npmjs.com/package/homebridge-vieramatic) |
| [homebridge-volvo](https://www.npmjs.com/package/homebridge-volvo) |
| [homebridge-washingmachine-pow](https://www.npmjs.com/package/homebridge-washingmachine-pow) |
| [homebridge-weather-plus](https://www.npmjs.com/package/homebridge-weather-plus) |
| [homebridge-webos-tv](https://www.npmjs.com/package/homebridge-webos-tv) |
| [homebridge-website-change-check](https://www.npmjs.com/package/homebridge-website-change-check) |
| [homebridge-wemo](https://www.npmjs.com/package/homebridge-wemo) |
| [homebridge-wiser](https://www.npmjs.com/package/homebridge-wiser) |
| [homebridge-wol](https://www.npmjs.com/package/homebridge-wol) |
| [homebridge-ws](https://www.npmjs.com/package/homebridge-ws) |
| [homebridge-xbox-tv](https://www.npmjs.com/package/homebridge-xbox-tv) |
| [homebridge-xiaomi-fan](https://www.npmjs.com/package/homebridge-xiaomi-fan) |
| [homebridge-xiaomi-mi-air-purifier](https://www.npmjs.com/package/homebridge-xiaomi-mi-air-purifier) |
| [homebridge-xiaomi-roborock-vacuum](https://www.npmjs.com/package/homebridge-xiaomi-roborock-vacuum) |
| [homebridge-yeelighter](https://www.npmjs.com/package/homebridge-yeelighter) |
| [homebridge-z2m](https://www.npmjs.com/package/homebridge-z2m) |
| [homebridge-zigbee-nt](https://www.npmjs.com/package/homebridge-zigbee-nt) |
| [homebridge-zp](https://www.npmjs.com/package/homebridge-zp) |