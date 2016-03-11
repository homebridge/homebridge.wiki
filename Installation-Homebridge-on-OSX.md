# Work in Progress

## How to automatically start Homebridge with `launchd`

* Create a launchd plist file for Homebridge in `~/Library/LaunchAgents`
    * Example name `com.homebridge.server.plist`

* Homebridge will now start automatically at boot and will restart if it crashes. 

* Run the following in a terminal to manually start homebridge background process:
    * `launchctl load ~/Library/LaunchAgents/com.homebridge.server.plist` 

* Run the following in a terminal to manually stop homebridge background process:
    * `launchctl unlaod ~/Library/LaunchAgents/com.homebridge.server.plist`

Contents of `com.homebridge.server.plist`:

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
        <key>EnvironmentVariables</key>
        <dict>
                <key>PATH</key>
                <string>/usr/local/bin/:$PATH</string>
        </dict>
    </dict>
    </plist>

