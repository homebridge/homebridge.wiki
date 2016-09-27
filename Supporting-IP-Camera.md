This wiki documents how to add IP Camera support for your plugin.

**Due to the protocol limitation, user will needs to pair with camera separately.**

For homebridge 0.4 or later (API version 2.1), a plugin can publish camera by invoking ``api.publishCameraAccessories(pluginName, [PlatformAccessory])``.

Regarding how to handle the stream and setting up the camera with accessory, please refer to [this wiki page](https://github.com/KhaosT/HAP-NodeJS/wiki/IP-Camera) under HAP-NodeJS.

An example plugin can be found at [here](https://github.com/KhaosT/homebridge-camera-ffmpeg).