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

## WORK IN PROGRESS