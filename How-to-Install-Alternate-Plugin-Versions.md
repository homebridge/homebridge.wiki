## Using the Homebridge UI

Using the [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x), it is possible to install a different version of any plugin you already have installed.

1. To do this, select the **Install Alternate Version** button on the plugin tile:

    <img width="600px" src="https://user-images.githubusercontent.com/3979615/95858648-1ea9a300-0da9-11eb-8aab-fd63f8324189.png">

2. Then select the version you want to install:

    <img width="400px" src="https://user-images.githubusercontent.com/3979615/95858714-384aea80-0da9-11eb-9241-446d08548d99.png">

3. Restart Homebridge (or the plugin bridge) to take effect.

## Using the Command Line

To install an alternate plugin version using the command line run, just append `@version` to the end of the regular command (don't include the `v` prefix):

```bash
$ sudo npm install -g --unsafe-perm homebridge-dummy@0.11.77
```

Restart Homebridge (or the plugin bridge) to take effect.

