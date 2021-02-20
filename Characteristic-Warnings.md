This page contains the possible characteristic warnings and errors you may see in the Homebridge log.

> :warning: **These warnings / errors do not indicate a problem with Homebridge, but with offending plugin. Any issues should be directed to the plugin's project page, not the Homebridge project.**

## This plugin slows down Homebridge...

If you see this message in the logs it means the plugin was very slow to respond from a request to get the current status or update the state of an accessory. Plugins that respond slowly can impact the responsiveness of the entire bridge.

👤 **If you're an end user, you should report this issue to the plugin developer.**
* Moving slow plugins to a [[Child Bridge|Child Bridges]] can prevent it from impacting other plugins.

🧑‍💻 **If you're the plugin developer:**

* Make sure the `callback()` is called. 
* Make sure you are catching any possible exceptions and still calling the `callback()` even if an error occurred.
* If the action does take some time to complete, adjust your plugin code to return the `callback()` instantly, and call [characteristic.updateValue](https://developers.homebridge.io/HAP-NodeJS/classes/characteristic.html#updatevalue) once the action has completed.

## This plugin generated a warning from the characteristic...

If you see this message in the log, the plugin attempted to set an invalid value for a certain characteristic. Setting invalid values can cause HomeKit to stop talking to Homebridge resulting in accessories going into "Not Responding" state.

👤 **If you're an end user, you should report this issue to the plugin developer.**
* Run Homebridge in debug mode `(-D)` to provide the developer with the full stack trace.

🧑‍💻 **If you're the plugin developer:**

* Ensure you are only setting valid values.
* Valid values for each characteristic type are available here: https://developers.homebridge.io/
* Check that you don't set `null` or `undefined` values when they are not supported. 
* You can get a full stack trace to see where this exception was thrown by starting Homebridge in debug mode (`-D`).

## This plugin threw an error from the characteristic...

If you see this message in the log, the plugin threw an unhandled exception while processing the SET or GET request for the characteristic.

👤 **If you're an end user, you should report this issue to the plugin developer.**
* Run Homebridge in debug mode `(-D)` to provide the developer with the full stack trace.

🧑‍💻 **If you're the plugin developer:**
* Make sure you catch and handle any potential exception that may be thrown while processing your plugin's GET or SET handlers.
* You can get a full stack trace to see where this exception was thrown by starting Homebridge in debug mode (`-D`).

