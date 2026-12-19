# Matter Plugins

Homebridge v2.0+ has built-in support for bridging accessories to [Matter](https://csa-iot.org/all-solutions/matter/), separate from the usual HomeKit/HAP pairing. The plugins below have gone further than default HAP support and added explicit Matter integration in their own code (for example checking `api.isMatterAvailable()`/`api.isMatterEnabled()` and registering dedicated Matter accessories) — this is a **subset of the [verified plugins](https://github.com/homebridge/plugins/wiki/Verified-Plugins)**, not every plugin that happens to produce a HAP accessory.

## Declaring Supported Transports

Plugins can declare which transports they publish accessories over, using two `package.json` keywords alongside the `homebridge-plugin` keyword you already have:

- `supports-hap` — the plugin publishes accessories over HAP (HomeKit)
- `supports-matter` — the plugin registers Matter accessories itself

```json
{
  "keywords": [
    "homebridge-plugin",
    "supports-hap",
    "supports-matter"
  ]
}
```

**If you declare one transport keyword, declare all the transports you support** — the Homebridge UI reads a declaration as complete:

| Keywords declared | Meaning | What the UI does |
|---|---|---|
| neither | Not declared — treated as a HAP plugin | Today's behaviour, no badge |
| `supports-hap` only | HAP only | Today's behaviour |
| `supports-matter` only | Matter only | New child bridges default to **Matter enabled, HAP disabled** — no unusable HAP QR code. Matter badge shown. |
| both | Both transports | Today's behaviour (HAP on by default, Matter one click away). Matter badge shown. |

From Homebridge UI v5.28.0:

- Plugins declaring `supports-matter` show a small Matter badge on their plugin card, so users can see at a glance which plugins can expose accessories to Matter.
- A Matter-only plugin (declares `supports-matter` without `supports-hap`) gets sensible child bridge defaults: brand-new child bridges are created with Matter enabled and HAP disabled, because the plugin publishes nothing over HAP and the HAP QR code would pair an empty bridge. These are defaults, not restrictions — both toggles stay visible, and existing child bridge configurations are never changed.

A few things worth knowing:

- Only add `supports-matter` if your plugin registers Matter accessories itself. It is not for plugins that simply produce HAP accessories, since Homebridge can bridge those to Matter regardless.
- The keywords live in the plugin's own `package.json`, so they travel with the package. They work for private and locally installed plugins too, not only ones published to npm.
- The keywords are read from the published package, so the badge and the child bridge defaults take effect after your next release.

## Checking Which Transports a Bridge Uses

The keywords describe your plugin. At runtime, a user can still turn HAP or Matter off for the bridge your plugin runs on. From Homebridge v2.5.0, a plugin can check this and skip work for a transport that will not publish anything:

- `api.isHapEnabled()` - `true` if HAP is in use on this bridge. It is `true` by default and only `false` when HAP is turned off for the bridge.
- `api.isHapExternalsOnly()` - `true` if only external HAP accessories publish from this bridge. The bridge accessory, and so every bridged accessory, is not published.
- `api.isMatterEnabled()` - `true` if Matter is turned on for this bridge (available since v2.0.0).
- `api.isMatterExternalsOnly()` - `true` if only external Matter accessories publish from this bridge. The bridge node, and so every bridged accessory, is not published.

```js
// Optional calls keep this safe on Homebridge versions before v2.5.0
if (api.isHapEnabled?.() !== false && !api.isHapExternalsOnly?.()) {
  // set up bridged HAP accessories
}
if (api.isMatterEnabled?.() && !api.isMatterExternalsOnly?.()) {
  // register bridged Matter accessories
}
```

## Plugins

|                                                                                                                                       | Plugin                                                                                                                               |
|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-hejhome.png" width="50">                | [@chazepps/homebridge-hejhome](https://www.npmjs.com/package/@chazepps/homebridge-hejhome)                                           |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-flipped-energy.png" width="50">         | [@flipped-energy/homebridge-flipped-energy](https://www.npmjs.com/package/@flipped-energy/homebridge-flipped-energy)                 |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [@george.talusan/homebridge-eufy-robovac](https://www.npmjs.com/package/@george.talusan/homebridge-eufy-robovac)                     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-air.png" width="50">                    | [@homebridge-plugins/homebridge-air](https://www.npmjs.com/package/@homebridge-plugins/homebridge-air)                               |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-august.png" width="50">                 | [@homebridge-plugins/homebridge-august](https://www.npmjs.com/package/@homebridge-plugins/homebridge-august)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-cloudflared-tunnel.png" width="50">     | [@homebridge-plugins/homebridge-cloudflared-tunnel](https://www.npmjs.com/package/@homebridge-plugins/homebridge-cloudflared-tunnel) |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-ecovacs.png" width="50">                | [@homebridge-plugins/homebridge-ecovacs](https://www.npmjs.com/package/@homebridge-plugins/homebridge-ecovacs)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-hdhomerun.png" width="50">              | [@homebridge-plugins/homebridge-hdhomerun](https://www.npmjs.com/package/@homebridge-plugins/homebridge-hdhomerun)                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-lutron.png" width="50">                 | [@homebridge-plugins/homebridge-lutron](https://www.npmjs.com/package/@homebridge-plugins/homebridge-lutron)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-matter.png" width="50">                 | [@homebridge-plugins/homebridge-matter](https://www.npmjs.com/package/@homebridge-plugins/homebridge-matter)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-meater.png" width="50">                 | [@homebridge-plugins/homebridge-meater](https://www.npmjs.com/package/@homebridge-plugins/homebridge-meater)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-noip.png" width="50">                   | [@homebridge-plugins/homebridge-noip](https://www.npmjs.com/package/@homebridge-plugins/homebridge-noip)                             |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-openeo.png" width="50">                 | [@homebridge-plugins/homebridge-openeo](https://www.npmjs.com/package/@homebridge-plugins/homebridge-openeo)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-printer.png" width="50">                | [@homebridge-plugins/homebridge-printer](https://www.npmjs.com/package/@homebridge-plugins/homebridge-printer)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-rainbird.png" width="50">               | [@homebridge-plugins/homebridge-rainbird](https://www.npmjs.com/package/@homebridge-plugins/homebridge-rainbird)                     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-resideo.png" width="50">                | [@homebridge-plugins/homebridge-resideo](https://www.npmjs.com/package/@homebridge-plugins/homebridge-resideo)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-roomba.png" width="50">                 | [@homebridge-plugins/homebridge-roomba](https://www.npmjs.com/package/@homebridge-plugins/homebridge-roomba)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-sharkiq.png" width="50">                | [@homebridge-plugins/homebridge-sharkiq](https://www.npmjs.com/package/@homebridge-plugins/homebridge-sharkiq)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-shelly-energy.png" width="50">                 | [@homebridge-plugins/homebridge-shelly-energy](https://www.npmjs.com/package/@homebridge-plugins/homebridge-shelly-energy)                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-smarthq.png" width="50">                | [@homebridge-plugins/homebridge-smarthq](https://www.npmjs.com/package/@homebridge-plugins/homebridge-smarthq)                       |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [@homebridge-plugins/homebridge-updater](https://www.npmjs.com/package/@homebridge-plugins/homebridge-updater)                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-wiser.png" width="50">                  | [@prasad-edlabadkar/homebridge-wiser](https://www.npmjs.com/package/@prasad-edlabadkar/homebridge-wiser)                             |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-switchbot.png" width="50">              | [@switchbot/homebridge-switchbot](https://www.npmjs.com/package/@switchbot/homebridge-switchbot)                                     |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-aeg-robot-matter](https://www.npmjs.com/package/homebridge-aeg-robot-matter)                                             |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-aux-cloud](https://www.npmjs.com/package/homebridge-aux-cloud)                                                           |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-balboa-spa](https://www.npmjs.com/package/homebridge-balboa-spa)                                                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-chargecore.png" width="50">             | [homebridge-chargecore](https://www.npmjs.com/package/homebridge-chargecore)                                                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-cozylife-light.png" width="50">         | [homebridge-cozylife-light](https://www.npmjs.com/package/homebridge-cozylife-light)                                                 |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-daikin-local-platform.png" width="50">  | [homebridge-daikin-local-platform](https://www.npmjs.com/package/homebridge-daikin-local-platform)                                   |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-dreame-mf10](https://www.npmjs.com/package/homebridge-dreame-mf10)                                                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-dummy.png" width="50">                  | [homebridge-dummy](https://www.npmjs.com/package/homebridge-dummy)                                                                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-dyson-solarcycle-morph.png" width="50"> | [homebridge-dyson-solarcycle-morph](https://www.npmjs.com/package/homebridge-dyson-solarcycle-morph)                                 |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-easy-mqtt.png" width="50">              | [homebridge-easy-mqtt](https://www.npmjs.com/package/homebridge-easy-mqtt)                                                           |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-ecoflow-river-3-plus](https://www.npmjs.com/package/homebridge-ecoflow-river-3-plus)                                     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-hive-thermostat.png" width="50">        | [homebridge-hive-thermostat](https://www.npmjs.com/package/homebridge-hive-thermostat)                                               |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-iaqualink-matter.png" width="50">       | [homebridge-iaqualink-matter](https://www.npmjs.com/package/homebridge-iaqualink-matter)                                             |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-intercom-automation-hat](https://www.npmjs.com/package/homebridge-intercom-automation-hat)                               |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-intratone.png" width="50">              | [homebridge-intratone](https://www.npmjs.com/package/homebridge-intratone)                                                           |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-intuis-energy](https://www.npmjs.com/package/homebridge-intuis-energy)                                                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-keurig.png" width="50">                 | [homebridge-keurig](https://www.npmjs.com/package/homebridge-keurig)                                                                 |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-kobold](https://www.npmjs.com/package/homebridge-kobold)                                                                 |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-mova.png" width="50">                   | [homebridge-mova](https://www.npmjs.com/package/homebridge-mova)                                                                     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-narwal-freo.png" width="50">            | [homebridge-narwal-freo](https://www.npmjs.com/package/homebridge-narwal-freo)                                                       |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-notion-honey](https://www.npmjs.com/package/homebridge-notion-honey)                                                     |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-octopus-energy-live.png" width="50">    | [homebridge-octopus-energy-live](https://www.npmjs.com/package/homebridge-octopus-energy-live)                                       |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-omnilink-platform.png" width="50"> | [homebridge-omnilink-platform](https://www.npmjs.com/package/homebridge-omnilink-platform) |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-plugin-klares4](https://www.npmjs.com/package/homebridge-plugin-klares4)                                                 |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-rinnai-touch-platform.png" width="50">  | [homebridge-rinnai-touch-platform](https://www.npmjs.com/package/homebridge-rinnai-touch-platform)                                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-roborock-matter.png" width="50">        | [homebridge-roborock-matter](https://www.npmjs.com/package/homebridge-roborock-matter)                                               |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-shelly-matter](https://www.npmjs.com/package/homebridge-shelly-matter)                                                   |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-sony-adcp](https://www.npmjs.com/package/homebridge-sony-adcp)                                                           |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-tempurpedic.png" width="50">            | [homebridge-tempurpedic](https://www.npmjs.com/package/homebridge-tempurpedic)                                                       |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-tesvor-matter](https://www.npmjs.com/package/homebridge-tesvor-matter)                                                   |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-tuya-matter.png" width="50">            | [homebridge-tuya-matter](https://www.npmjs.com/package/homebridge-tuya-matter)                                                       |
| <img src="https://raw.githubusercontent.com/homebridge/branding/refs/heads/latest/logos/homebridge-color-square.png" width="50">          | [homebridge-v2c-trydan](https://www.npmjs.com/package/homebridge-v2c-trydan)                                                         |
| <img src="https://raw.githubusercontent.com/homebridge/plugins/refs/heads/latest/icons/homebridge-xiaomi-roborock-matter.png" width="50"> | [homebridge-xiaomi-roborock-matter](https://www.npmjs.com/package/homebridge-xiaomi-roborock-matter)                                 |
