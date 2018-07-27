- Base

sudo apt-get update 
sudo apt-get upgrade
curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
sudo apt-get install -y nodejs
sudo apt-get install libavahi-compat-libdnssd-dev
sudo npm install -g --unsafe-perm homebridge

------------------------------------------------------------------
- Install Apps 

sudo npm install -g --unsafe-perm (name of plugin)

------------------------------------------------------------------

- Start with boot

sudo npm install -g pm2 --unsafe-perm
pm2 startup
copy the said command
pm2 start homebridge ( pm2 stop homebridge to disable or exit )
pm2 save

------------------------------------------------------------------

Apps for Windows 

Putty  ( SSH )
WinSCP ( SCP )