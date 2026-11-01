## Using the Homebridge UI

Using the [Homebridge UI](https://github.com/homebridge/homebridge-config-ui-x), it is possible to install a different version of any plugin you already have installed.

1. To do this, open the **Plugin Actions** menu on the plugin tile and select **Manage Version**:

    <img width="600px" src="https://github.com/homebridge/homebridge/assets/43026681/40f09c85-8499-4e8b-8f00-1c2ddb931b64">

2. Then select the version you want to install:

    <img width="400px" src="https://github.com/homebridge/homebridge/assets/43026681/b4507b74-e29d-49d6-a75e-5a4a12bb0076">

3. Restart Homebridge (or the plugin bridge) to take effect.

## Using the Command Line

To install an alternate plugin version using the command line, just append `@version` to the end of the regular command (don't include the `v` prefix).

If you used the Raspberry Pi image, the Debian / Ubuntu `apt` package or the Synology package:

```bash
$ sudo hb-service add homebridge-dummy@2.1.3
```

If you installed Homebridge with `npm install -g` (for example on macOS, Red Hat or Arch):

```bash
$ sudo npm install -g homebridge-dummy@2.1.3
```

Restart Homebridge (or the plugin bridge) to take effect.
