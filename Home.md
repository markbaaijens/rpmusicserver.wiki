# Revision history
* Milestone 1: first production version (Samba + LMS)
  * ~~script burn-image.sh: first production version~~
    * ~~remove all todo's~~
    * ~~remove temp scripts removablemedia.sh and show-disk-info.sh~~
    * ~~refactor around sdlabel~~
    * ~~BUG: touch-command is working but error message is shown~~
  * ~~script format-usbdisk.sh: first production version~~
    * ~~remove all todo's~~
  * ~~script install-rp.sh: first production version~~
    * ~~remove all todo's~~
  * ~~finish rc.local~~
  * ~~full installation plan in README.md~~
  * testing:
    * integration tests
    * get script(s) running on Debora's 'Frankenstein' laptop (burn-image.sh and format-usbdisk.sh)
* Milestone 2: extending
  * content: to be determined

# Backlog
* [feature] [approved*] [Update command](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Update-command) - for inline updating
* [feature] [new] [Webinterface API](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-API)
* [feature] [approved*] [Transcoder integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Transcoder-integration) - settings by cli
* [feature] [approved*] [Better logfile management](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Better-logfile-management)
* [feature] [new] [Backup](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Backup)
* [feature] [new] [Webinterface frontend](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend)
* [feature] [new] [DR14Tool integration](https://github.com/markbaaijens/transcoder/wiki/%5Bfeature%5D-DR14Tool-integration)
* [feature] [new] option for installing transmission
  * [bug] transmission container is starting on Pi but nothing happens (no web-interface)
    * already checked: rights/ownership on data/config-folder, PUID/GUID = 0, existence on config-folder/file
* [feature] [new] (install-rp.sh) install squeezelite
  * config in config file /media/usbdata/config/system.json
  * API squeezelite configuration

## Optional
* [feature] disable mysqueezebox.com
* [feature] flexible mounting (webinterface/copy fstab => usbdisk, etc.)
* [feature] (install-rp.sh) hostname ('raspberrypi' => 'rp')
* [feature] (install-rp.sh) users:
  * delete obsolete users like ubuntu, pi, etc.
  * create user 'user'(+ password)
  * change root-password


# Questions and decisions

* OS: raspian or ubuntu? => Raspian OS Lite (headless)
* is ssh present in a fresh install of raspian? => yes
  * however it must be activated with raspi-config (see below for automatic enabling before boot)
* enable SSH before boot? => yes
  * put a file 'ssh' into the boot-partion)
  * https://www.raspberrypi.org/forums/viewtopic.php?t=129727
* mount through fstab of rc.local? => fstab
* fixed ip-adres? => no 
  * access by hostname: samba => 'smb://raspberrypi', web-access => raspberrypi:9000, etc.
* swap-file? => no
* install by install-rp script when root password is not yet configured? => yes 
  * standard user/password in Raspian = pi/raspberry
* docker installation by standard repo? => yes
* config rp via raspi-config? => yes 
  * see activation ssh before boot
* backup? => yes (by web-interface)
  * control by webinterface
* create our own image? => no
  * scripts are easy peasy
* issue apt upgrade in crontab? => yes
* use predefined folder public/Muziek? => yes
* must public/Downloads be created manually or is this done by transmission? => no
  * folder IS created by transmission, but rights set that only the docker container has write permission
* enable wifi before boot? => no
  * https://www.raspberrypi-spy.co.uk/2017/04/manually-setting-up-pi-wifi-using-wpa_supplicant-conf/
* install extra packages? => no
  * present in Raspian OS Lite: htop, nano
* how to enable rc.local in Raspian? solved
  * chmod +x /etc/rc.local
* skip upgrade in install-script? => yes
  * this takes a long time; eventually, upgrade will be done through crontab
* how to enable/disable plugins by server-prefs? =? solved
  * removing the plugin-prefs is not enough
  * /prefs/plugin/state.prefs
* which LMS-plugins? => solved
  * AutoRescan
  * Scheduled rescan (at 2:00 am)
  * Radio
  * Material Skin

