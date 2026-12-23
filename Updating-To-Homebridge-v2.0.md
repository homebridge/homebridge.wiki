## For Users

#### Node.js

- Homebridge v2 needs Node.js v22, v24 or v26. Node.js v18 and v20 are not supported.
- From Homebridge v2.6.0, Node.js v22 must be v22.20.0 or later. Homebridge v2.5 needs v22.12.0 or later.
- Check and update your Node.js version **before** you update Homebridge. See [[How To Update Node.js]].

#### Plugins

- *What would happen if I update to Homebridge v2 and run a plugin that needs updating?*
  - If you run the plugin in a child bridge, Homebridge will still load correctly. The plugin's child bridge process would likely continually restart as the error is created each time the plugin tries to load.
  - If you are not running the plugin in a child bridge, then the Homebridge process will likely continually crash and restart.
  - Note that in either case, the Homebridge UI would still be fully accessible to disable specific plugins if needed.
- *Will plugins updated for Homebridge v2 still work with Homebridge v1?*
  - Yes.
- *Do all plugins need to be updated for Homebridge v2?*
  - No, most plugins probably won't need any changes and will work properly. Just some plugins that make use of old functions will need updating.
- *How do I check if my plugins are ready?*
  - The Homebridge UI shows a readiness check before you update. Plugins that have declared support for Homebridge v2 show a green tick.

#### Matter

- Homebridge v2 can also share accessories over Matter, for plugins that support it. Matter is optional and turned off by default. See [[Connecting Homebridge To HomeKit|Connecting-Homebridge-To-HomeKit#how-to-add-homebridge-to-matter]] and [[Matter Plugins]].

#### Changes to Default Advertiser

- With Homebridge v2, `ciao` is used when no `MDNSAdvertiser` is set (it used to be `bonjour-hap`). New installs set up by `hb-service` use `avahi` when the avahi daemon is running. If you experience any issues with `no response` devices, you can set your advertiser back to `Bonjour HAP` in the Homebridge UI → Settings → mDNS Advertiser.
  - If you have already set a specific mDNS advertiser, this will continue to be used.
  - If you do not already have a specific mDNS advertiser set and wish to continue using Bonjour HAP, then you should use the Homebridge settings to choose this option **before** you update to Homebridge v2.

## For Plugin Developers

### `HAP-NodeJS v1` and later

Homebridge v2 uses HAP-NodeJS v2, which is now published as `@homebridge/hap-nodejs`. You may need to change your plugins because of the **breaking changes** in HAP-NodeJS v1.

To see the complete set of changes between `v0.12.3` and `v1.0.0`, see the [version file differences](https://github.com/homebridge/HAP-NodeJS/compare/v0.12.3...v1.0.0).

- Common long-deprecated code patterns that may need updating:
  - `BatteryService` has been removed in favour of `Battery`
  - Use of enums off the `Characteristic` class is no longer supported:
    - Instead of `const Units = Characteristic.Units;` you will need to use `const Units = api.hap.Units;`
    - Instead of `const Formats = Characteristic.Formats;` you will need to use `const Formats = api.hap.Formats;`
    - Instead of `const Perms = Characteristic.Perms;` you will need to use `const Perms = api.hap.Perms;`
  - `Characteristic.getValue()` has been removed in favour of `Characteristic.value`
  - `Accessory.getServiceByUUIDAndSubType()` has been removed: you can swap this for `Accessory.getServiceById()`
  - `Accessory.updateReachability()` has been removed: reachability in general is no longer supported
  - `Accessory.setPrimaryService(Service)` has been removed: use `Service.setPrimaryService()` instead
  - Remove the long-deprecated init().
  - Deprecate Core, BridgedCore and legacy Camera characteristics
    - For deprecated Core and BridgedCore see: https://github.com/homebridge/HAP-NodeJS/wiki/Deprecation-of-Core-and-BridgeCore
  - For deprecated `storagePath` switch to `HAPStorage.setCustomStoragePath`
  - For `AudioCodec` switch to AudioStreamingCodec
  - For `VideoCodec` switch to H264CodecParameters
  - For `StreamAudioParams` switch to AudioStreamingOptions
  - For `StreamVideoParams` switch to VideoStreamingOptions
  - For `cameraSource` switch to `CameraController`
  - Other deprecated code to highlight removed: `useLegacyAdvertiser`, `AccessoryLoader`
  - For Fix: Naming for `Characteristic.ProgramMode` has been corrected from `PROGRAM_SCHEDULED_MANUAL_MODE_` to `PROGRAM_SCHEDULED_MANUAL_MODE`


### `Homebridge v2`

You may need to change your plugins because of the **breaking changes** in Homebridge v2:

- **HAP-NodeJS package rename.** `hap-nodejs` is now `@homebridge/hap-nodejs`. The recommended path is to import HAP types from `homebridge` (which re-exports them) rather than depending on HAP-NodeJS directly.
  - Importing **types** from `homebridge` (`import type { API } from 'homebridge'`) costs nothing at run time.
  - Importing a **value** from `homebridge` (for example `import { Categories } from 'homebridge'`) can make your plugin load the whole `homebridge` package at run time. That includes matter.js (about 0.6 seconds and 150 MB), even when Matter is switched off. It also only works if `homebridge` can be found from your plugin's folder, which is not true on every install. Read the values from the API object instead, which needs no import, for example `api.hap.Categories.LIGHTBULB` or `api.hap.HAPStatus`.
  - From Homebridge v2.5.1, the Matter values (`MatterStatus`, `clusters`, `devices`, `deviceTypes`, `clusterNames`, and the Matter error classes and enums) are deprecated on the `homebridge` entry and will be removed from it later. Use `api.matter` instead where it has them (for example `api.matter.deviceTypes`, or `api.matter.status` in place of `MatterStatus`), or import them from `homebridge/matter`. `devices` and the Matter error classes are only in `homebridge/matter`.
- **ES module only.** The `homebridge` package is now ESM (`"type": "module"`). Plugins that load `homebridge` with `require()` will not work; use `import` instead.
- **`lib/` is now `dist/`.** Plugins that import from paths like `homebridge/lib/api` must switch to the public exports (`import { API } from 'homebridge'`).
- **`bin/homebridge` is now `bin/homebridge.js`.** Only hardcoded paths to the script need updating.
- **Removed APIs:**
  - The module-level `withPrefix`, `setDebugEnabled`, `setTimestampEnabled` and `forceColor` exports. Use the same methods on the `Logger` class instead.
  - `PlatformAccessory.reachable`, `PlatformAccessory.updateReachability`, `PlatformAccessory.getServiceByUUIDAndSubType` and `PlatformAccessory.configureCameraSource`.
  - `API.publishCameraAccessories`. Use `API.publishExternalAccessories` instead.
  - The `mdns` config field. Use `bridge.advertiser` instead.

See the [Homebridge changelog](https://github.com/homebridge/homebridge/blob/latest/CHANGELOG.md) for the full list.

Once you have tested your plugin(s) function correctly on Homebridge v2, you can update your `package.json`'s `engines.homebridge` value to show that your plugin is ready.

```json
  "engines": {
    "homebridge": "^1.8.0 || ^2.0.0",
    "node": "^22.12.0 || ^24.0.0 || ^26.0.0"
  },
```

Users will see a green tick in the readiness check in the UI once they have installed a version of your plugin with this in the `engines`.