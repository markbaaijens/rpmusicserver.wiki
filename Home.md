# Questions and decisions

* OS: raspian or ubuntu? => Raspian
* is ssh present in a fresh install of raspian? => yes
  * however it must be activated with raspi-config (see below for automatic enabling before boot)
* enable SSH before boot? => yes
  * put a file 'ssh' into the boot-partion)
  * https://www.raspberrypi.org/forums/viewtopic.php?t=129727
* mount through fstab of rc.local? => fstab
* fixed ip-adres? => no 
  * access by hostname: samba => 'smb://pi', web-access => pi:9000, etc.
* swap-file? => no
* install by install-rp script when root password is not yet configured? yes 
  * standard user/password in Raspian = pi/raspberry
* docker installation by standard repo? => yes
* config rp via sudo raspi-config? => yes 
  * see activation ssh before boot
* backup? 
  * automatic when backup is hooked up to the pi
  * control by webserver
* create our own image?
* issue apt upgrade in crontab? yes
* use predfined folder public/music?
* must public/Downloads be created manually or is this done by transmission?
* enable wifi before boot?
  * https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf/
* install extra packages?
  * present in Raspian OS Lite: htop, nano
* how to enable rc.local in Raspian?

