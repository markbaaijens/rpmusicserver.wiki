[Feature status tags](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Feature-status-tags) | [Tagging in git for versioning](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Tagging-in-git) | [Questions and decisions](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Questions-and-decisions)

# Revision history 
(see [revision.json](https://github.com/markbaaijens/rpmusicserver/blob/master/revision.json))

## [1.0] First production version (Samba + LMS) - Current
* ~~[feature] Scripts for basic installation~~
## [1.1] Update & remote control by API/curl
* [infrastructure] ~~Merge branch `research-web-interface`; move from `master` to `develop` as the default branch~~
* [feature] [approved] [Update command](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Update-command) - for inline updating

* [feature] [approved] [Change installation defaults: hostname = rpms, password = rpms](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Change-installation-defaults)
* [feature] [approved] [Webinterface API](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-API)
* [bug] [approved] [Get script(s) running on Debora's 'Frankenstein' laptop](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bbug%5D-Get-script(s)-running-on-Debora's-'Frankenstein'-laptop)
* [feature] [new] Add extra packages on install: ncdu (disk utilization) + mc (midnight commander = character based file manager)
* [feature] [approved] ~~[Upgrade to Debian version 11 (bullseye), now: Buster](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Upgrade-to-Raspbian-version-11-Bullseye)~~

# Backlog
* [feature] [approved*] [2.0] [Transcoder integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Transcoder-integration) - settings by cli
* [feature] [approved*] [2.0] [Better logfile management](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Better-logfile-management)
* [feature] [new] [2.0] [Backup](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Backup)
* [feature] [new] [3.0] [Webinterface frontend (functional)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(functional))
* [feature] [new] [3.0] [DR14Tool integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-DR14Tool-integration)
* [feature] [new] [3.0] Option for installing transmission
  * [bug] transmission container is starting on Pi but nothing happens (no web-interface)
    * already checked: rights/ownership on data/config-folder, PUID/GUID = 0, existence on config-folder/file
* [feature] [new] [4.0] [Webinterface frontend (eye-candy)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(eye-candy))
* [feature] [new] [4.0] Disable mysqueezebox.com
* [feature] Integration of [fakeflac](https://github.com/mevdschee/fakeflac); tool should scan source-folder, calculate for each flac-file the 'fake-value' = 0 - 100 and produce a file like dr14.txt
* [feature] Install squeezelite
  * config in config file /media/usbdata/config/settings.json
  * API squeezelite configuration
* [feature] flexible mounting (webinterface/copy fstab => usbdisk, etc.)
* [feature] (install-rp.sh) users:
  * delete obsolete users like ubuntu, pi, etc.
  * create user 'user'(+ password)
  * change root-password
* [feature] Extra settings
  * API: modify IP address (raspi-config); stored in /media/usbdata/config/settings.json
  * API: modify wifi settings (raspi-config); stored in /media/usbdata/config/settings.json

