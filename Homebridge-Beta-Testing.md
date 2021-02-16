# How To Test Upcoming Changes

This page provides general instructions on how to install the beta version of Homebridge.

### Current Versions

<a href="https://www.npmjs.com/package/homebridge"><img title="current version" src="https://badgen.net/npm/v/homebridge?label=current version"></a>
<a href="https://github.com/homebridge/homebridge/wiki/Homebridge-Beta-Plugin-Status"><img title="npm version" src="https://badgen.net/npm/v/homebridge/beta?label=beta"></a>

### Change Version Using Homebridge UI:

You can change the Homebridge version from the Homebridge UI (v4.29.0 or later):

![change-homebridge-version](https://user-images.githubusercontent.com/3979615/96521915-15936700-12be-11eb-9826-f19b201d20db.gif)

Restart homebridge to take effect.


### Updates

If you are currently running a beta version of Homebridge you will receive an update notification in the [Homebridge UI](https://github.com/oznu/homebridge-config-ui-x) when a stable build is released with the changes from beta. You can safely update from beta back to stable from within the UI.

If you are currently running on a beta version and need to update to the latest beta version, you will need to do so via the command line using the command above.

### Plugins

See [[How to Install Alternate Plugin Versions]] for instructions on installing the beta versions of Homebridge plugins.

### To install the beta version (Command line):

```
sudo npm install -g --unsafe-perm homebridge@beta
```

Restart the service to take effect.

### To revert back to the latest stable version (Command line):

```
sudo npm install -g --unsafe-perm homebridge@latest
```

Restart the service to take effect.

