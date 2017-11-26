# Work in Progress

## Install Xcode

* Go to the Mac App Store and install Xcode
    

## Install Node.js

* Download and install Nodejs (https://nodejs.org/en/download/)
    * LTS and Stable releases should both work

## Install Homebridge and any plugins

* Install Homebridge globally
    * `sudo npm -g install homebridge`

* Install plugins globally
    * `sudo npm -g install [name of plugin]`


 * （**If you cannot install homebgrdge after xcode and node.JS，look at this tip** ）
         after install xcode and nodejs ,cannot install homebridge ，Terminal error like
"ERR! node-gyp rebuild","Failed at the mdns@2.3.3 install script."
    *  open xcode and go to "xcode"-"open developer tool"-"more developer tool" & download "command line tools" according to your system version and reboot

* Create and edit the Homebridge configuration file `~/.homebridge/config.json`
    * Please refer to the [Homebridge Readme](https://github.com/nfarina/homebridge) and individual plugin instructions on creating the `config.json` file

* Run Homebridge from terminal to make sure everything is set up correctly
    * `homebridge`

## How to automatically start Homebridge with `launchd`

* Create a launchd plist file for Homebridge in `~/Library/LaunchAgents`
    * Example: `touch ~/Library/LaunchAgents/com.homebridge.server.plist`
    * Contents of file in section below

* Permissions must be correct on ~/Library/LaunchAgents/ folder and the ~/Library/LaunchAgents/com.homebridge.server.plist file. Replace username with your username for the following four commands.
    * `sudo chown username ~/Library/LaunchAgents/`
    * `sudo chown username ~/Library/LaunchAgents/com.homebridge.server.plist`
    * `chmod ~/Library/LaunchAgents/`
    * `chmod 600 ~/Library/LaunchAgents/com.homebridge.server.plist`

* Homebridge will now start automatically at boot and will restart if it crashes. 

* Run the following in a terminal to manually start Homebridge background process:
    * `launchctl load ~/Library/LaunchAgents/com.homebridge.server.plist` 

* Run the following in a terminal to manually stop homebridge background process:
    * `launchctl unload ~/Library/LaunchAgents/com.homebridge.server.plist`

* You can log the output of Homebridge to a file, just adapt the `/Users/username/.homebridge/logfile.log` in the following snippet to your liking. Ensure the full paths are always used.

## Contents of `~/Library/LaunchAgents/com.homebridge.server.plist`
(Replace username with your username in the plist):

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
            <string>/Users/username/.homebridge/logfile.log</string>
        <key>StandardErrorPath</key>
            <string>/Users/username/.homebridge/logfile.log</string>
        <key>EnvironmentVariables</key>
            <dict>
            <key>PATH</key>
                <string>/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
            <key>HOME</key>
                <string>/Users/username</string>
            </dict>
    </dict>
    </plist>

## Updating plugins

Periodically, Homebridge/plugins may be updated. To see if there are any updates you can run the following command to see what is available:

`npm -g outdated`

To update a particular plugin or Homebridge itself, run:

`sudo npm -g update [homebridge | name-of-plugin]`

To force an update, you can re-install it to force the latest version:

`sudo npm -g install [homebridge | name-of-plugin]`