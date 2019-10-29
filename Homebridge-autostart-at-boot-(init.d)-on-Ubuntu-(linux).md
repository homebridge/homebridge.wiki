## New Guide Available

See the latest instructions on how to install Homebridge on a Ubuntu or Debian Linux here: 

* [[Install Homebridge on Debian or Ubuntu Linux]]

---

Tested on Ubuntu 14.04 (LTS)

Make sure homebridge is installed and running without errors.
With normal installation homebridge is installed in /usr/bin.
 

Step 1 SSH to server. Become superuser: 

    ssh user@myserver.com
	sudo -s
	
Step 2 create new user: 

	useradd --system homebridge
	
Step 3 create new directory and copy config.json and set rights: 

	mkdir /var/homebridge
	cp -R ~/.homebridge/* /var/homebridge
	chmod -R 0777 /var/homebridge 
	
Step 4 Create new start script homebridge in init.d directory:

	vi /etc/init.d/homebridge

---> paste default script from here: [https://raw.githubusercontent.com/fhd/init-script-template/master/template](https://raw.githubusercontent.com/fhd/init-script-template/master/template)
---> modify the dir,cmd and user so the homebridge file looks like (Note: when running on hassbian line 13 of this code was cmd="DEBUG=* /usr/local/bin/homebridge -U /var/homebridge"):
	
	#!/bin/sh
	### BEGIN INIT INFO
	# Provides: Homebridge
	# Required-Start:    $remote_fs $syslog
	# Required-Stop:     $remote_fs $syslog
	# Default-Start:     2 3 4 5
	# Default-Stop:      0 1 6
	# Short-Description: Start daemon at boot time
	# Description:       Enable service provided by daemon.
	### END INIT INFO
	
	dir="/var/homebridge"
	cmd="DEBUG=* /usr/bin/homebridge -U /var/homebridge"
	user="homebridge"
	
	
Step 5 set rights for the new init script file and install:

	chmod 755 /etc/init.d/homebridge
	update-rc.d homebridge defaults
	
Step 6 start, stop or test service:

	service homebridge start
	service homebridge stop
	service homebridge status
	
Step 7 Check logfiles and pid. Now You can check the logfiles. You can find them in the standard /var/log directory.

	tail /var/log/homebridge.log
	tail /var/log/homebridge.err
	
	If homebridge is running you will find a pid file: /var/run/homebridge.pid
	
Step 8 Change config.json
	Make changes to your config file. Don't forget to restart homebridge after you made the changes.
	
	As superuser: service homebridge restart
	
	 
