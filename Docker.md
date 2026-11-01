The following guides provide instructions showing how to run Homebridge in Docker on various platforms:

* [[How to setup Homebridge with Docker on Linux|Install Homebridge on Docker]]
* [How to setup Homebridge with Docker on a Raspberry Pi](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-Raspberry-Pi)
* [How to setup Homebridge with Docker on a Synology NAS](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-Synology)
* [How to setup Homebridge on a Synology NAS using DSM Package Center](https://github.com/homebridge/homebridge-syno-spk#how-to-install)
* [How to setup Homebridge with Docker on LibreELEC](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-LibreELEC)
* [How to setup Homebridge with Docker on QNAP](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-QNAP)
* [How to setup Homebridge with Docker on Unraid](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-Unraid)
* [How to setup Homebridge with Docker on TrueNAS Scale](https://github.com/homebridge/docker-homebridge/wiki/Homebridge-on-TrueNAS-Scale-24.10-or-later)

Homebridge **does not work** when running in Docker Desktop for Mac or Windows, because it cannot use host networking there ([details](https://github.com/homebridge/docker-homebridge/issues/570)). On a Mac or Windows PC, use the [[Virtual Machine|Install Homebridge on Virtual Machine]] instead.