# Matter Plugins

Homebridge v2.0+ has built-in support for bridging accessories to [Matter](https://csa-iot.org/all-solutions/matter/), separate from the usual HomeKit/HAP pairing. The plugins below have gone further than default HAP support and added explicit Matter integration in their own code (for example checking `api.isMatterAvailable()`/`api.isMatterEnabled()` and registering dedicated Matter accessories) — this is a **subset of the [verified plugins](https://github.com/homebridge/homebridge/wiki/Verified-Plugins)**, not every plugin that happens to produce a HAP accessory.

## Advertising Matter Support

If your plugin exposes accessories to Matter, add the `supports-matter` keyword to your `package.json`, alongside the `homebridge-plugin` keyword you already have:

```json
{
  "keywords": [
    "homebridge-plugin",
    "supports-matter"
  ]
}
```

From Homebridge UI v5.28.0, plugins declaring this keyword show a small Matter badge on their plugin card, so users can see at a glance which plugins can expose accessories to Matter.

A few things worth knowing:

- Only add it if your plugin registers Matter accessories itself. It is not for plugins that simply produce HAP accessories, since Homebridge can bridge those to Matter regardless.
- The keyword lives in the plugin's own `package.json`, so it travels with the package. It works for private and locally installed plugins too, not only ones published to npm.
- The keyword is read from the published package, so the badge appears after your next release.

## Plugins

|                                                                                                                                       | Plugin                                                                                                                               |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [@george.talusan/homebridge-eufy-robovac](https://www.npmjs.com/package/@george.talusan/homebridge-eufy-robovac)                     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-air.png" width="50">                    | [@homebridge-plugins/homebridge-air](https://www.npmjs.com/package/@homebridge-plugins/homebridge-air)                               |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-august.png" width="50">                 | [@homebridge-plugins/homebridge-august](https://www.npmjs.com/package/@homebridge-plugins/homebridge-august)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-cloudflared-tunnel.png" width="50">     | [@homebridge-plugins/homebridge-cloudflared-tunnel](https://www.npmjs.com/package/@homebridge-plugins/homebridge-cloudflared-tunnel) |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-ecovacs.png" width="50">                | [@homebridge-plugins/homebridge-ecovacs](https://www.npmjs.com/package/@homebridge-plugins/homebridge-ecovacs)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-lutron.png" width="50">                 | [@homebridge-plugins/homebridge-lutron](https://www.npmjs.com/package/@homebridge-plugins/homebridge-lutron)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-matter.png" width="50">                 | [@homebridge-plugins/homebridge-matter](https://www.npmjs.com/package/@homebridge-plugins/homebridge-matter)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-meater.png" width="50">                 | [@homebridge-plugins/homebridge-meater](https://www.npmjs.com/package/@homebridge-plugins/homebridge-meater)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-noip.png" width="50">                   | [@homebridge-plugins/homebridge-noip](https://www.npmjs.com/package/@homebridge-plugins/homebridge-noip)                             |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-rainbird.png" width="50">               | [@homebridge-plugins/homebridge-rainbird](https://www.npmjs.com/package/@homebridge-plugins/homebridge-rainbird)                     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-resideo.png" width="50">                | [@homebridge-plugins/homebridge-resideo](https://www.npmjs.com/package/@homebridge-plugins/homebridge-resideo)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-roomba.png" width="50">                 | [@homebridge-plugins/homebridge-roomba](https://www.npmjs.com/package/@homebridge-plugins/homebridge-roomba)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-sharkiq.png" width="50">                | [@homebridge-plugins/homebridge-sharkiq](https://www.npmjs.com/package/@homebridge-plugins/homebridge-sharkiq)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-smarthq.png" width="50">                | [@homebridge-plugins/homebridge-smarthq](https://www.npmjs.com/package/@homebridge-plugins/homebridge-smarthq)                       |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [@homebridge-plugins/homebridge-updater](https://www.npmjs.com/package/@homebridge-plugins/homebridge-updater)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-wiser.png" width="50">                  | [@prasad-edlabadkar/homebridge-wiser](https://www.npmjs.com/package/@prasad-edlabadkar/homebridge-wiser)                             |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-switchbot.png" width="50">              | [@switchbot/homebridge-switchbot](https://www.npmjs.com/package/@switchbot/homebridge-switchbot)                                     |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-aeg-robot-matter](https://www.npmjs.com/package/homebridge-aeg-robot-matter)                                             |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-aux-cloud](https://www.npmjs.com/package/homebridge-aux-cloud)                                                           |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-balboa-spa](https://www.npmjs.com/package/homebridge-balboa-spa)                                                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-dummy.png" width="50">                  | [homebridge-dummy](https://www.npmjs.com/package/homebridge-dummy)                                                                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-easy-mqtt.png" width="50">              | [homebridge-easy-mqtt](https://www.npmjs.com/package/homebridge-easy-mqtt)                                                           |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-hive-thermostat.png" width="50">        | [homebridge-hive-thermostat](https://www.npmjs.com/package/homebridge-hive-thermostat)                                               |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-intercom-automation-hat](https://www.npmjs.com/package/homebridge-intercom-automation-hat)                               |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-plugin-klares4](https://www.npmjs.com/package/homebridge-plugin-klares4)                                                 |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-roborock-matter.png" width="50">        | [homebridge-roborock-matter](https://www.npmjs.com/package/homebridge-roborock-matter)                                               |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-tesvor-matter](https://www.npmjs.com/package/homebridge-tesvor-matter)                                                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-tuya-matter.png" width="50">            | [homebridge-tuya-matter](https://www.npmjs.com/package/homebridge-tuya-matter)                                                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-xiaomi-roborock-matter.png" width="50"> | [homebridge-xiaomi-roborock-matter](https://www.npmjs.com/package/homebridge-xiaomi-roborock-matter)                                 |
