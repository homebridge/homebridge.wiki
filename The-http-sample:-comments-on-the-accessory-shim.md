# Preamble
If you made to here, you probably want to create your own accessory, as your favorite toy doesn't yet show up in the list of shims.
The [http.js](https://github.com/nfarina/homebridge-legacy-plugins/blob/47520541156b820ce2c8e21d2ba4a0e761ffc36a/accessories/Http.js) is a very basic shim you can use for getting acquainted to the API. In this wiki page you'll find some hints on the code.
# Basics
An accessory has to export a function literally called `accessory`.
````javascript
module.exports = {
  accessory: HttpAccessory
}
````
The accessory needs a constructor, and some functionality in its prototype to work.
# Constructor
````javascript
function HttpAccessory(log, config) {
  this.log = log;

  // url info
  this.on_url = config["on_url"];
  this.off_url = config["off_url"];
  this.brightness_url = config["brightness_url"];
  this.http_method = config["http_method"];
}
````
The `log` object passed is a wrapper for console.log that puts your accessory name in front of the log output you create. So instead of a plain `console.log('whatever')` you should use `this.log('whatever');` in your accessory.
The `config`object is an array containing data from the *config.json* file in homebridge's main directory. You can define what's in your accessory's section. Have a look at the *config-sample.json*, it is pretty straightforward. Some hints for json files:
  - in doubt, put both name and value in quotes `"myOption":"myValue"`
     - numeric values, true, false, and arrays to not belong in quotes:
     - `"myPort": 8080,`
     - `"ofRelevance": false,`
     - `"myArrayOfThings": ["Apples","Peas","MacMinis","iPhone"],`
  - end lines with a comma, not a semicolon
  - comments do not really parse on all plattforms, do not try to use `//`
  - as always in case sensitive languages, pay attention to CASE!

# Functionality in the prototype using homebridge and HAP-NodeJS API
The sample introduces some demo helpers in lines 21 to 70, you can have a look at these later.
The main API usage starts with
`identify:` 
This is a function called when the user clicks on "identify device" in the iOS app.
`getServices:`
Here the magic begins. You have to implement a `getServices` function that returns an array of services. How that is done is shown in the example:
````javascript
  getServices: function() {

    // you can OPTIONALLY create an information service if you wish to override
    // the default values for things like serial number, model, etc.
    var informationService = new Service.AccessoryInformation();
````
Here the new service, an AccessoryInformation service is created using an template. You'll find these templates in https://github.com/KhaosT/HAP-NodeJS/blob/master/lib/gen/HomeKitTypes.js below the characteristics templates.
(BTW: there must only be one AccessoryInformation service per device)

The informationService then is filled with properties. The `Characteristic.NAME` objects are templates again from the file above. HAP-NodeJS creates new objects from these templates for you.
````javascript
    informationService
      .setCharacteristic(Characteristic.Manufacturer, "HTTP Manufacturer")
      .setCharacteristic(Characteristic.Model, "HTTP Model")
      .setCharacteristic(Characteristic.SerialNumber, "HTTP Serial Number");
````
Until now, your accessory cannot do anything. So let's add some functionality next:
````javascript
    var lightbulbService = new Service.Lightbulb();
````
creates a new service object from a `Lightbulb` template. Again, have a look at the file above, where all these templates are defined. You'll see there which functionality (called *Characteristics* here) the service must support and can optionally support.

The `Lightbulb` must support an `On` characteristic for switching the device an and off, so we do not have to add it with `new`, but as we want to add some code to it, we have to get its reference:
````javascript
    lightbulbService
      .getCharacteristic(Characteristic.On)
````
getCharacteristic searches for a name or template to match an existing service and returns it as object. So we can now access its methods and properties:
````javascript
    lightbulbService
      .getCharacteristic(Characteristic.On)
      .on('set', this.setPowerState.bind(this));
````
Here we add an event listener to the `set` event of the characteristic. 
:warning: PLEASE do not get confused with Characteristic.On, which is a template object, and getCharacteristic.on() which is a method for adding a listener to an event! :warning: 
This `set` event is called if iOS wants to set a value, or if a method called setValue is called in homebridge. (More to come on that)
The callback passed to the event listener is called if the event happens. As it is called from outside this object, we have to ensure that `this` references to the current `this` which is the instance of the accessory. To achieve that we `bind` the function (actually a new copy of the function) to the current `this`. Debugging is very time consuming if you're bound to the wrong `this`
In our example, the callback passed is a method called setPowerState defined further up in the example file. It is pretty straightforward and can be easily adapted to year needs, so we do not elaborate here on it.

Let's add another characteristics instead: A brightness control (if our light switch device is capable of dimming)
````javascript
    lightbulbService
      .addCharacteristic(Characteristic.Brightness)
      .on('set', this.setBrightness.bind(this));
````
As Brightness is an optional characteristic, it was not included into the template directly, we have to add it.


Finally return the services to the API as an array:
````javascript
    return [informationService, lightbulbService];
```` 





