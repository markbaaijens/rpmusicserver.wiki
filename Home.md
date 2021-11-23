[Feature status tags](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Feature-status-tags) | [Tagging in git for versioning](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Tagging-in-git) | [Questions and decisions](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Questions-and-decisions)

# Revision history 
(see revision.json in [master](https://github.com/markbaaijens/rpmusicserver/blob/master/revision.json) or [develop](https://github.com/markbaaijens/rpmusicserver/blob/develop/revision.json))

* 0.1
  * ~~[feature] Scripts for basic installation for first production version~~
* 0.2 (requires a re-install b/c changing the hostname has been moved to the burn-script)
  * ~~[infrastructure] [done] Merge branch `research-web-interface`; move from `master` to `develop` as the default branch~~
  * ~~[feature] [done] [Update command](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Update-command) - for inline updating~~
  * ~~[feature] [done] [Change installation defaults](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Change-installation-defaults) => hostname = rpms password = rpms~~
  * ~~[feature] [done] [Upgrade to Debian version 11 (bullseye), now: Buster](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Upgrade-to-Raspbian-version-11-Bullseye)~~
  * ~~[feature] [done] [Webinterface API](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-API)~~
  * [bug] Time on Pi lags 1 hour
  * [infrastructure] Release:
    * Git: Rename tag v1.0 to v0.1
      * https://stackoverflow.com/questions/1028649/how-do-you-rename-a-git-tag
    * Update CurrentVersion in revision.json & check for completeness
    * Git: Merge development to master
    * Git: Tag v0.2

# Backlog
* 0.3
  * [bug] [approved] [Get script(s) running on Debora's 'Frankenstein' laptop](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bbug%5D-Get-script(s)-running-on-Debora's-'Frankenstein'-laptop)
  * [feature] [approved*] [Transcoder integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Transcoder-integration) - settings by cli
  * [feature] [approved*] [Better logfile management](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Better-logfile-management)
  * [feature] [approved*] [Backup](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Backup)
* 1.0
  * [feature] [new] [Webinterface frontend (functional)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(functional))
  * [feature] [new] Option for installing transmission
    * [bug] transmission container is starting on Pi but nothing happens (no web-interface)
      * already checked: rights/ownership on data/config-folder, PUID/GUID = 0, existence on config-folder/file
      * test if updating the os to bullseye does make a difference
* 1.1
  * [feature] [new] [DR14Tool integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-DR14Tool-integration)
  * [feature] [new] [Webinterface frontend (eye-candy)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(eye-candy))
* other
  * [feature] [new] Disable mysqueezebox.com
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

