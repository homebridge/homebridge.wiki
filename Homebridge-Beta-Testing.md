# How To Test Upcoming Changes

This page provides general instructions on how to install the beta / test version of Homebridge.

### Current Versions

<a href="https://www.npmjs.com/package/homebridge"><img title="npm version" src="https://badgen.net/npm/v/homebridge?label=latest"></a>
<a href="https://github.com/homebridge/homebridge/wiki/Homebridge-Beta-Plugin-Status"><img title="npm version" src="https://badgen.net/npm/v/homebridge/beta?label=beta"></a>

### To install the beta version:

```
sudo npm install -g --unsafe-perm homebridge@beta
```

Restart the service to take affect.

### To revert back to the latest stable version:

```
sudo npm install -g --unsafe-perm homebridge@latest
```

Restart the service to take affect.

### Updates

If you are currently running a beta version of Homebridge you will receive an update notification in the [Homebridge UI](https://github.com/oznu/homebridge-config-ui-x) when a stable build is released with the changes from test. You can safely update from beta back to stable from within the UI.

If you are currently running on a betaversion and need to update to the latest beta version, you will need to do so via the command line using the command above.



