## New Guide Available

See the latest instructions on how to install Homebridge on a Raspberry Pi here: 

* [[Install Homebridge on Raspbian]]

---

## Install
`sudo -i`

`curl -sL https://deb.nodesource.com/setup_8.x | bash -`

`apt-get install -y nodejs npm libavahi-compat-libdnssd-dev`

`npm install -g --unsafe-perm homebridge`

## Plugins

`sudo npm install -g --unsafe-perm (name of plugin)`

## Start with boot

`sudo npm install -g pm2 --unsafe-perm`

`pm2 startup`

`pm2 start homebridge` ( `pm2 stop homebridge` to disable or exit )

`pm2 save`

## Apps for Windows 

Putty  ( SSH )
see documentation on how to activate ssh on your raspberry pi https://www.raspberrypi.org/documentation/remote-access/ssh/[here]

WinSCP ( SCP )