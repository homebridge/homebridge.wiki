# Introduction #
This wiki covers what is required to install and setup Homebridge on macOS Sierra.

I got this installation working on a mac Mini (2012)     
8GB RAM     
180 GB SSD

Issues that I experienced during the installation are detailed at the bottom of this Wiki.

# Setup #
Ideally install Homebridge on a mac which is powered all the time.

I repurposed my mac Mini solely for Homebridge and therefore ran a fresh installation of the OS. If you are already running macOS Sierra and would like to rebuild you can get information on the process from the [Apple Support Site](https://support.apple.com/en-gb/ht204904).

I setup my mac so that it automatically [logs on](https://support.apple.com/en-us/HT201476) when it is booted and so that it doesn't lock after a period of time. This will ensure that Homebridge is available all the time.

## Software Components ##
Xcode - Can be installed from the App Store - This **must** be installed before Node.js

[Node.js](https://nodejs.org/en/download/) - Download and Install the Latest Stable Version

# Installation #
If you have installed Xcode for the first time. Open it and accept the Licence Agreement and then Quit the application.
## Homebridge ##
1. Run the following command in Terminal to install Homebridge globally     
`sudo npm install -g --unsafe-perm homebridge`     
_Note: using --unsafe-perm will help prevent getting any permission errors._
2. Run the following command in Terminal to check that homebridge has been installed and is able to run     
`homebridge`
3. Press `ctrl`+`c` to stop Homebridge.

## config.json File ##
1. Using the [config-sample.json](https://github.com/nfarina/homebridge/blob/master/config-sample.json) file, create your `config.json` file.
2. Copy the `config.json` file into the `~/.homebridge/` folder. _Open finder press `shift`+`cmd`+`G`._

## .plist File ##
1. Create a file named `com.homebridge.server.plist` using a text editor.
2. Add the following to the contents:
```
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
            <string>/usr/local/bin/homebridge</string>
            <string>-I</string>
        </array>
        <key>StandardOutPath</key>
                <string>/path/to/logfile.log</string>
        <key>StandardErrorPath</key>
                <string>/path/to/logfile.log</string>
        <key>EnvironmentVariables</key>
        <dict>
                <key>PATH</key>
                <string>/usr/local/bin/:$PATH</string>
        </dict>
    </dict>
    </plist>
```
3. Copy the `com.homebridge.server.plist` to `~/Library/LaunchAgents`.  _Open finder press `shift`+`cmd`+`G`._

* To stop Homebridge running, run the following command in Terminal:
     * `launchctl unload ~/Library/LaunchAgents/com.homebridge.server.plist`

* To start Homebridge running, run the following command in Terminal:
     * `launchctl load ~/Library/LaunchAgents/com.homebridge.server.plist`

## Plugins ##
1. Run the following command in Terminal to install [plugins](https://www.npmjs.com/search?q=homebridge-plugin) globally     
`sudo npm install -g --unsafe-perm homebridge-[plugin]`     
_Note: using --unsafe-perm will help prevent getting any permission errors._
2. Configure `config.json` file.

# Conclusion #
Homebridge should now be ready for a connection from the Home App on your iOS Device.
***

# Issues #
- `config.json` file error    
     - Make sure that you have used a plain text editor when editing your `config.json` file. mac TextEdit will apply incorrect formatting for json files. I use [Sublime Text](https://www.sublimetext.com/3).

- Homebridge doesn't appear to be running in the background.     
     - Make sure that you have copied the correct `.plist` file to the correct place.     
     - Make sure the account running Homebridge (the account used to install) has access to the log file folder. Listed in the `.plist file.` If you can't browse to this folder using the account follow this [Apple Support](https://support.apple.com/kb/PH19061?locale=en_GB).

- Homebridge is running but not showing up in the Apple Home App.
     - This can sometime happen when you are trying to re-add a deleted Homebridge from the Home App,
     - Open the `config.json` file and adjust the `"username":` value - I normally just + 1 to the end of it.
***