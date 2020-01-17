This guide provides step-by-step instructions to show you how to install Homebridge on macOS as a service so it will automatically start on boot/login.

- [Prerequisites](#prerequisites)
- [Installing Homebridge](#installing-homebridge)
  * [Step 1: Install Homebrew](#step-1-install-homebrew)
  * [Step 2: Install Node.js and Homebridge](#step-2-install-nodejs-and-homebridge)
  * [Step 3: Create Default config.json](#step-3-create-default-configjson)
  * [Step 4: Create Launchctl Service](#step-4-create-launchctl-service)
  * [Step 5: Start Homebridge](#step-5-start-homebridge)
- [Manage and Configure Homebridge](#manage-and-configure-homebridge)
  * [Using the command line](#using-the-command-line)
  * [With the Homebridge Config UI X plugin](#with-the-homebridge-config-ui-x-plugin)
- [Major Node.js Version Updates](#major-nodejs-version-updates)
- [Configuration Reference](#configuration-reference)

# Prerequisites

Before you get started, make sure you have the following ready:

* A computer running a recent version of macOS.
* Access to the terminal. You can find the **Terminal** app using launch pad. You will need the ability to copy and paste commands from this guide into the terminal.
* This guide is intended to be used on machines that do not yet have Homebridge installed. Please make sure you remove any existing installations of Homebridge before you get started.

# Installing Homebridge

## Step 1: Install Homebrew

[Homebrew](https://brew.sh/) is a package manager for macOS. You may be prompted to install some xcode utilities, ensure this completes successfully before proceeding to the next step.

```shell
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

## Step 2: Install Node.js and Homebridge

Install Node.js using `brew`:

```shell
brew install node
```

Now install Homebridge:

```
npm install -g --unsafe-perm homebridge@latest
```

If you want to be able to manage your Homebridge instance using a web based GUI, also install the [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x) plugin now:

```
npm install -g --unsafe-perm homebridge-config-ui-x@latest
```

## Step 3: Create Default config.json

Your Homebridge `config.json` file is located at `~/.homebridge/config.json`. Ensure the `~/.homebridge` folder exists by running this command:

```
mkdir -p ~/.homebridge
```

Please select **one** of the options below to create the initial `config.json` file on your system:

<details>
<summary>Click here to configure just Homebridge.</summary>
<br>

Use the following command to create the default `config.json` file:

> **Copy and paste this entire block into the terminal as one command, then press enter!**<br>
> **Do not use a text editor. This template includes variables that get populated by bash as the command is executed.**

```shell
cat >/Users/$(whoami)/.homebridge/config.json <<EOL
{
    "bridge": {
        "name": "Homebridge",
        "username": "CB:22:3D:E2:CE:31",
        "port": 51826,
        "pin": "033-44-254"
    },
    "accessories": [],
    "platforms": []
}
EOL
```

</details>

<details>
<summary>Click here to configure Homebridge with Homebridge Config UI X support.</summary>
<br>

Use the following command to create the default `config.json` file:

> **Copy and paste this entire block into the terminal as one command, then press enter!**<br>
> **Do not use a text editor. This template includes variables that get populated by bash as the command is executed.**

```shell
cat >/Users/$(whoami)/.homebridge/config.json <<EOL
{
    "bridge": {
        "name": "Homebridge",
        "username": "CB:22:3D:E2:CE:31",
        "port": 51826,
        "pin": "033-44-254"
    },
    "accessories": [],
    "platforms": [
        {
            "name": "Config",
            "port": 8080,
            "auth": "form",
            "log": {
                "method": "file",
                "path": "/Users/$(whoami)/.homebridge/homebridge.log"
            },
            "platform": "config"
        }
    ]
}
EOL
```
</details>

## Step 4: Create Launchctl Service

Ensure the `~/Library/LaunchAgents` folder exists:

```
mkdir -p ~/Library/LaunchAgents
```

Use the command below to create the required `~/Library/LaunchAgents/com.homebridge.server.plist` file:

> **Copy and paste this entire block into the terminal as one command, then press enter!**<br>
> **Do not use a text editor. This template includes variables that get populated by bash as the command is executed.**

```shell
cat >/Users/$(whoami)/Library/LaunchAgents/com.homebridge.server.plist <<EOL
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>RunAtLoad</key>
        <true/>
    <key>KeepAlive</key>
        <true/>
    <key>Label</key>
        <string>com.homebridge.server</string>
    <key>ProgramArguments</key>
        <array>
             <string>$(which homebridge)</string>
             <string>-I</string>
        </array>
    <key>StandardOutPath</key>
        <string>/Users/$(whoami)/.homebridge/homebridge.log</string>
    <key>StandardErrorPath</key>
        <string>/Users/$(whoami)/.homebridge/homebridge.log</string>
    <key>EnvironmentVariables</key>
        <dict>
        <key>PATH</key>
            <string>/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
        <key>HOME</key>
            <string>/Users/$(whoami)</string>
        </dict>
</dict>
</plist>
EOL
```

## Step 5: Start Homebridge

Start the `launchctl` service. This will ensure Homebridge starts on boot:

```shell
launchctl load ~/Library/LaunchAgents/com.homebridge.server.plist
```

To stop Homebridge:

```
launchctl unload ~/Library/LaunchAgents/com.homebridge.server.plist
```

# Manage and Configure Homebridge

## Using the command line

To view your pairing QR code, you'll need to view the logs. To do this run this command:

```
tail -f ~/.homebridge/homebridge.log
```

To edit your `config.json` file you can open the `~/.homebridge/config.json` file in a code editor of your choosing ([VS Code](https://code.visualstudio.com/) is a good option with syntax checking).

**Do not edit the `config.json` file using the macOS TextEdit app or other word processors as this will corrupt the file.**

After making any changes to your `config.json` you need to restart Homebridge:

```shell
launchctl load ~/Library/LaunchAgents/com.homebridge.server.plist
launchctl unload ~/Library/LaunchAgents/com.homebridge.server.plist
```

## With the Homebridge Config UI X plugin

The [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x) will allow you to install, remove and update plugins, modify the Homebridge `config.json` and restart Homebridge, and view the logs right from your web browser.

If you chose to install [Homebridge Config UI X](https://github.com/oznu/homebridge-config-ui-x), go to `http://localhost:8080` in your browser. The default username is **admin** with password **admin**.

# Major Node.js Version Updates

To upgrade Node.js run:

```
brew upgrade node
```

After doing a major update to Node.js you may need to rebuild certain plugins:

```shell
cd $(npm -g prefix)/lib/node_modules
npm rebuild
```

# Configuration Reference

This table contains important information about your setup. You can use the information provided here as a reference when configuring or troubleshooting your environment after setting up Homebridge using the instructions below.

|                       | File Location / Command                                                  |
|-----------------------|--------------------------------------------------------------------------|
| **Config File Path**  | `~/.homebridge/config.json`                                              |
| **Storage Path**      | `~/.homebridge`                                                          |
| **Restart Command**   | Run the stop and start commands                                          |
| **Stop Command**      | `launchctl unload ~/Library/LaunchAgents/com.homebridge.server.plist`      |
| **Start Command**     | `launchctl load ~/Library/LaunchAgents/com.homebridge.server.plist`    |
| **View Logs Command** | `tail -f ~/.homebridge/homebridge.log`                                      |