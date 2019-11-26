**This page is frustratingly incomplete!**  It badly needs information on the differences between old-style and new "dynamic" platforms, when you'd prefer one over the other, how their automatically saved configuration data are handled, and what new functions are required for the platform to add/remove/validate accessories dynamically.  A basic example that discovers accessories at runtime and checks them against the cached list of accessories, adding/removing from the cached accessory list, and updating their internal configs as needed would be very helpful.  In particular best practices for merging information from `config.json` with what is cached in the dynamic accessories would be useful as well. 

***

# On programming Platforms
This is the second attempt to write a short API documentation. I once started a version 0.1 doc, and, oops, a year passed by and it was useless due to the new plugin system that came with 0.2  
Now, again a year later, we have 0.4 and a system for dynamic platforms.  

## Interface
Though JavaScript does not have the concept of formal [interface](https://en.wikipedia.org/wiki/Protocol_(object-oriented_programming))s, the idea to provide a function that requires to have a defined set of operators/parameters is commonly used.

For homebridge, the plugin module needs to export a function that accepts an object parameter (for the API to be passed). That function's sole task is to make the plugin known to homebridge.

From the sample platform:
```javascript 
module.exports = function(homebridge) {
  console.log("homebridge API version: " + homebridge.version);
  // Accessory must be created from PlatformAccessory Constructor
  Accessory = homebridge.platformAccessory;
  // Service and Characteristic are from hap-nodejs
  Service = homebridge.hap.Service;
  Characteristic = homebridge.hap.Characteristic;
  UUIDGen = homebridge.hap.uuid;
  // For platform plugin to be considered as dynamic platform plugin,
  // registerPlatform(pluginName, platformName, constructor, dynamic), dynamic must be true
  homebridge.registerPlatform("homebridge-samplePlatform", "SamplePlatform", SamplePlatform, true);
}
```
The second function the plugin module needs is the plugin platform constructor:
### function *YourPlatform* (log, config, api)  
which get passed the three parameters  
`log`: the platforms logging function. Call log('String') to get properly formatted log outputs  
`config`: the platform's config.json section as object  
`api`: the homebridge API (again, if homebridge is >= 0.2, undefined below that)
```javascript
function SamplePlatform(log, config, api) {
  log("SamplePlatform Init");
  var platform = this;
  this.log = log;
  this.config = config;
  this.accessories = [];
  ...
```
Dynamic platforms get all their accessories cached. To work with these cached accessories, the platform gets called for each accessory read from the cache on homebridge startup:  
### function *YourPlatform*.prototype.configureAccessory(accessory)  
the parameter accessory is of the type PlatformAccessory
**tbc**


## API
That being said, we now need to look at the API closer, which will be passed to the function as parameter `homebridge`. I personally do not think that's the wisest choice of naming, so I will refer to the homebridge API as API here.

### API.hap
exposes the HAP-NodeJS entirely. Commonly required are
### API.hap.Characteristic
the prototype of all characteristics. Subtypes for each characteristic type are available.
### API.hap.Service
the prototype of all services. To create a new *Lightbulb* service, you can use `new API.hap.Service["Lightbulb"]` or `new API.hap.Service.Lightbulb`.
### API.hap.uuid
#### API.hap.uuid.generate(data)
generates a UUID from given data, returns a *string*
#### API.hap.uuid.isValid(uuidString)
validates an uuidString and returns *boolean*
#### API.hap.uuid.unparse(buffer)
returns an uuidString from a binary buffer representing an UUID


**tbc**


## Events
### didFinishLaunching

**tbc**




## THIS DOC IS WORK IN PROGRESS