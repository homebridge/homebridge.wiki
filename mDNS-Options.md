Homebridge ships with three mDNS Advertisers users can choose from.

### Bonjour HAP

Bonjour HAP is the default and legacy advertiser, it is not as efficient in terms of system resource usage and network traffic when compared to the other options.

### Ciao

Ciao is a [RFC 6763](https://tools.ietf.org/html/rfc6763) compliant `dns-sd` and advertising on multicast dns ([RFC 6762](https://tools.ietf.org/html/rfc6762)) library developed by Homebridge.

For non-Linux of users, `Ciao` should provide the best experience, however in some network setups it does not work and `Bonjour HAP` should be used instead.

### Avahi (Linux Only)

As of Homebridge 1.4.0 users running Linux can also choose the Avahi advertiser which uses the existing Avahi / dBus services.

For Linux users, `Avahi` should provide the best experience.

Note that your system must have the `avahi` and `dbus` services installed and enabled for this option to work.

## How To Set mDNS Advertiser

You can set the mDNS Advertiser from the "Homebridge Settings" section in the Homebridge UI:

<p align="center">
<img alt="homebridge network settings" src="https://user-images.githubusercontent.com/3979615/108574360-4ae2bb00-736b-11eb-9505-f9ae8faa0878.png" width="600px">
</p>

Alternatively, you can manually add this to the `config.json`:

```json5
{
  "bridge": {
    // ...
    "advertiser": "ciao"  // accepts "ciao" or "bonjour-hap" or "avahi"
  }
}
```

## How To Select Advertised Network Interfaces

If your Homebridge host has multiple network interfaces, it may be necessary to restrict, or manually choose, which interfaces are advertised by the mDNS services.

You can select the network interfaces Homebridge should advertise / listen from the "Homebridge Settings" section of the Homebridge UI:

<p align="center">
<img alt="homebridge network interface selection" src="https://user-images.githubusercontent.com/3979615/108574612-00ae0980-736c-11eb-9586-f8396360179b.png" width="600px">
</p>

Alternatively, you can manually add this to the `config.json`:

```json5
{
  "bridge": {
    // ...
    "bind": ["eth0"] // accepts an array of network interface names or IP addresses
  }
}
```
