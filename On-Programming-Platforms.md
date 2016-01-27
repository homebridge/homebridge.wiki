**outdated with homebridge 0.2.0**
This wiki page needs refurbishing as the API has somewhat changed with the new plugin system. Basically you need a new function "on top" that registers your platform with homebridge. While this page has not been updated, please refer to the sample accessory for the outline of the requirements.


***


 
# Preamble
If you got tired coding single shims for accessory types you might want to program a platform shim.
You should have been through the [sample https shim](https://github.com/nfarina/homebridge/wiki/The-http-sample:-comments-on-the-accessory-shim) at least!

# Platforms
The main difference between an accessory shim and a platform shim is that a platform shim returns a bunch of accessories at once. Ideal is this in cases where the accessories allow a form of automated discovery, as in the Sonos platform, which I took as a basis for this Wiki page.
But even if you do not have an auto-discovery available, the platform shim can nevertheless be an alternative to single shims 
  - if the configuration is placed outside config.json (*why should that be?*)
  - if they share a common set of properties, such as addresses, credentials etc.
  - if in a bright and distant future everything will be asynchonous...
  

# Skeleton of a platform shim
````javascript
/** Sample platform outline
 *  based on Sonos platform
 */

var types = require("HAP-NodeJS/accessories/types.js");
//var hardware = require('myHardwareSupport'); //require any additional hardware packages

function MyPlatform(log, config){
    this.log = log;
    this.config = config;
    this.property1 = config.property1;
    this.property2 = config.property2;
};

MyPlatform.prototype = {
    accessories: function(callback) {
        this.log("Fetching myPlatform devices.");
        var that = this;
        
        
        // iterate through all devices the platform my offer
        foundDevice = some strange thing returning you devices;
        // for each device, create an accessory
        
        //create array of accessories
        var myAccessories = [];
        
        for each foundDevice {
        	// instantiate and push to array
        	if (foundDevice  === type1) {
        		myAccessories.push(new myAccessoryType1(parameters));
        	} elseif (type2) {
        		myAccessories.push(new myAccessoryType2(parameters));
        	} //etc.
        	
        };	
        // if done, return the array to callback function
        callback(myAccessories);
    }
};
        

// the signature of the constructor has to be adopted to the accessory you need in your platform! 
// These are the first lines from the sonos platform
function myAccessoryType1(log, config, device, description /* add or remove parms as you need*/ ) {
	
    this.log = log;
    this.config = config;
    this.device = device;
    this.description = description;
    // more initialization if required

}

myAccessoryType1.prototype = {
		// see https shim wiki page for details. Accessory definition is discussed there.
}

// more

module.exports.platform = myPlatform;
````
# Async callbacks during discovery
As happened with the Sonos platform shim, asynchronous multiple callbacks can get hard to catch, if you do not know upfront how many devices will be discovered, and your API call back for each device.

In Sonos lately a timeout event was used to return the array, so the callback is not placed *below* the gathering code but prepared before:

````javascript
        // collector array for the devices from callbacks
        var devicesFound = [];
        // tell the sonos callbacks if timeout already occured
        var timeout = false;
        
        // the timeout event will push the accessories back
        setTimeout(function(){
            timeout=true;
            callback(devicesFound);
        }, this.discoveryTimeout);
        
        
        sonos.search(function (device) {
            that.log("Found device at " + device.host);

            device.deviceDescription(function (err, description) {
                if (description["zoneType"] != '11' && description["zoneType"] != '8') { // 8 is the Sonos SUB
                    var roomName = description["roomName"];
                    
                    if (!roomNamesFound[roomName]) {
                        roomNamesFound[roomName] = true;
                        that.log("Found playable device - " + roomName);
                        if (timeout) {
                            that.log("Ignored: Discovered after timeout (Set deviceDiscoveryTimeout parameter in Sonos section of config.json)");
                        }
                        // device is an instance of sonos.Sonos
                        var accessory = new SonosAccessory(that.log, that.config, device, description);
                        // add it to the collector array
                        devicesFound.push(accessory);
                    }
                    else {
                        that.log("Ignoring playable device with duplicate room name - " + roomName);
                    }
                }
            });
        });
````
In `homebridge-platform-wemo` the configuration file contains an option to specify the number of devices that are expected and if that number is not detected the `homebridge` process is Errored to force a rescan to ensure that the user's Homekit configuration isn't broken. That module's [README](https://github.com/rudders/homebridge-platform-wemo) explains more. A revision to that module will shortly see the addition of persisting the previous configuration so this ugly forced restart is not necessary.


## THIS DOC IS WORK IN PROGRESS