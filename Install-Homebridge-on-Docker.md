[comment]: <> (PLEASE DO NOT UPDATE THESE INSTRUCTIONS UNLESS YOU HAVE TESTED THE CHANGE THOROUGHLY!)

This guide provides step-by-step instructions to show you how to install Homebridge on Docker as a service so it will automatically start on boot.

- [Prerequisites](#prerequisites)
- [Install Homebridge](#install-homebridge)
  * [Step 1: Ensure Docker Compose is installed](#step-1-ensure-docker-compose-is-installed)
  * [Step 2: Create Docker Compose Manifest](#step-2-create-docker-compose-manifest)
  * [Step 3: Start Homebridge](#step-3-start-homebridge)
- [Manage and Configure Homebridge](#manage-and-configure-homebridge)
  * [Using the command line](#using-the-command-line)
  * [With the Homebridge Config UI X plugin](#with-the-homebridge-config-ui-x-plugin)
- [Major Node.js Version Updates](#major-nodejs-version-updates)
- [Configuration Reference](#configuration-reference)

# Prerequisites

Before you get started, make sure you have the following ready:

* A Linux host with [Docker installed](https://docs.docker.com/install/) or a NAS that supports Docker.
* Homebridge **does not work** when running in Docker for Mac or Docker for Windows due to [this](https://github.com/docker/for-mac/issues/68) and [this](https://github.com/docker/for-win/issues/543).

### Synology, Unraid, or QNAP NAS Users:

* [Homebridge with Docker on Synology DSM](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Synology)
* [Homebridge with Docker on QNAP Container Station](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-QNAP)
* [Homebridge with Docker on Unraid](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Unraid)

### Portainer Users:

* [Homebridge with Docker using Portainer](https://github.com/oznu/docker-homebridge/wiki/Homebridge-on-Portainer)

### Firewalla Gold Users:

* [Running Homebridge on Firewalla Gold with Docker](https://github.com/oznu/docker-homebridge/wiki/Running-Homebridge-on-Firewalla-Gold)

# Install Homebridge

The [Homebridge Docker image](https://github.com/oznu/docker-homebridge) supports `amd64`, `arm32v6` and `arm64v8` host architectures. The correct image for your system will automatically be downloaded.

## Step 1: Ensure Docker Compose is installed

[Docker Compose](https://docs.docker.com/compose/install/) is the easiest way to start and maintain your Homebridge Docker image. Make sure you have the latest version of the `docker-compose` command installed on your system.

See https://docs.docker.com/compose/install/ for instructions.

## Step 2: Create Docker Compose Manifest

After ensuring Docker Compose is installed create a new file named `docker-compose.yml` that contains the following:

```yml
version: '2'
services:
  homebridge:
    image: oznu/homebridge:latest
    container_name: homebridge
    restart: always
    network_mode: host
    environment:
      - TZ=Australia/Sydney
      - PGID=1000
      - PUID=1000
      - HOMEBRIDGE_CONFIG_UI=1
      - HOMEBRIDGE_CONFIG_UI_PORT=8080
    volumes:
      - ./homebridge:/homebridge
```

For more details on the environment options see the [oznu/docker-homebridge project page](https://github.com/oznu/docker-homebridge).

## Step 3: Start Homebridge

Run the following command to start the Homebridge Docker container:

```
docker-compose up -d
```

# Manage and Configure Homebridge

## Using the command line

To view your pairing QR code, you'll need to view the logs. To do this run this command:

```shell
docker logs -f homebridge
```

To edit your `config.json` file you can use the `nano` text editor:

```shell
# run this command from the same directory you created the docker-compose.yml file in
sudo nano homebridge/config.json
```

After making any changes to your `config.json` you need to restart Homebridge:

```shell
sudo docker restart homebridge
```

To install plugins:

```shell
# ** IMPORTANT **
# Do not use the -g or --global flags when installing plugins for Homebridge Docker!

docker exec homebridge npm install homebridge-dummy
```

To remove plugins:

```
docker exec homebridge npm uninstall homebridge-dummy
```

## With the Homebridge Config UI X plugin

The [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x) will allow you to install, remove and update plugins, modify the Homebridge `config.json` and restart Homebridge, and view the logs right from your web browser.

If you chose to enable [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x), go to `http://<ip of machine>:8080` in your browser.

For example, `http://192.168.1.20:8080`.

To find the IP address of your machine you can also run the following from the machine you ssh’d into firewalla from:

```
ping fire.walla
```

The default username is **admin** with password **admin**.

<p align="center">
  <img width="600px" src="https://user-images.githubusercontent.com/3979615/71886653-b16d3f80-3190-11ea-9ff8-49dc4ae4fff0.png">
</p>

Review the [Configuration Reference](#configuration-reference) at the bottom of this guide.

# Major Node.js Version Updates

To upgrade Node.js you will need to download the latest version of the Docker image. This can be done using the following commands:

```shell
# run these commands from the same directory you created the docker-compose.yml file in
docker-compose pull
docker-compose up -d
```

After running these commands your Homebridge Docker container will automatically restart if there was an update available.

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Homebridge using the instructions below.

|                       | File Location / Command                      |
|-----------------------|----------------------------------------------|
| **Config File Path**  | `/homebridge/config.json` (inside container) |
| **Storage Path**      | `/homebridge` (inside container)             |
| **Restart Command**   | `docker restart homebridge`                  |
| **Stop Command**      | `docker stop homebridge`                     |
| **Start Command**     | `docker start homebridge`                    |
| **View Logs Command** | `docker logs -f homebridge`                  |