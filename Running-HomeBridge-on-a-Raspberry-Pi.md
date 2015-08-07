## Introduction

Running HomeBridge on a Raspberry Pi is straightforward. These instructions have been tested on a Raspberry Pi 2 with default Raspbian OS installed via NOOBS.

## Basic setup

```sh
sudo apt-get update
sudo apt-get upgrade
```

## Install Node

The easiest way to install Node is by using the prebuilt arm64 version hosted by a 3rd party:

```sh
echo "deb http://node-arm.herokuapp.com/ /" | sudo tee --append /etc/apt/sources.list
sudo apt-get update
sudo apt-get install node
node -v
```

## Install Avahi

This is required by the `mdns` package in `HAP-NodeJS` library.

```sh
sudo apt-get install libavahi-compat-libdnssd-dev
```

## Proceed as Usual

Now you can simply follow the instructions in the [README](/nfarina/homebridge) to install HomeBridge and start it up.