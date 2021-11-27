[Feature status tags](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Feature-status-tags) | [Tagging in git for versioning](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Tagging-in-git) | [Questions and decisions](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Questions-and-decisions)

# Revision history 
(see revision.json in [master](https://github.com/markbaaijens/rpmusicserver/blob/master/revision.json) or [develop](https://github.com/markbaaijens/rpmusicserver/blob/develop/revision.json))

* 0.1
  * ~~[feature] Scripts for basic installation for first production version~~
* 0.2 (requires a re-install b/c changing the hostname has been moved to the burn-script)
  * ~~[infrastructure] Merge branch `research-web-interface`; move from `master` to `develop` as the default branch~~
  * ~~[feature] [Update command](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Update-command) - for inline updating~~
  * ~~[feature] [Change installation defaults](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Change-installation-defaults) => hostname = rpms password = rpms~~
  * ~~[feature] [Upgrade to Debian version 11 (bullseye), now: Buster](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Upgrade-to-Raspbian-version-11-Bullseye)~~
  * ~~[feature] [Webinterface API](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-API)~~
  * ~~[feature] Activate transmission; modify rc.local, update readme, add line to revision.json~~
  * ~~[bug] [approved] If updating from other than `master`, do not check versions~~
  * ~~[feature] [Transcoder integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Transcoder-integration)~~
  * ~~[bug] Renamed LMS from to 'RP Music Server'~~
  * ~~[feature] Splitted config-folder into /rpms/config for config and /rmps/logs for logs~~
  * [infrastructure] Release:
    * ~~Git: Rename tag v1.0 to v0.1~~
    * ~~Update CurrentVersion in revision.json & check for completeness~~
    * ~~Integration-test~~
    * ~~Git: Merge development to master~~
    * ~~Git: Tag v0.2~~

# Backlog
* 0.3
  * [feature] [new] Push system messages to Telegram
    * https://www.geeksforgeeks.org/send-message-to-telegram-user-using-python/
    * scans api-log for errors/404
    * system-events
      * boot, shutdown server
      * update-command
      * ssh-access
      * files transcoded by transcoder-log: transcoded to mp3: <> 0 || transcoded to ogg: <> 0 
      * backup start/end
  * [feature] [new] Prevent deleting Muziek & Downloads by setting minimal rights
  * [bug] [new] Time on Pi lags 1 hour
  * [bug] [approved] [Get script(s) running on Debora's 'Frankenstein' laptop](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bbug%5D-Get-script(s)-running-on-Debora's-'Frankenstein'-laptop)
  * [feature] [approved*] [Better logfile management](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Better-logfile-management)
  * [feature] [approved*] [Backup](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Backup)
* 1.0
  * [feature] [new] [Webinterface frontend (functional)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(functional))
  * [feature] [new] [DR14Tool integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-DR14Tool-integration)
* 1.1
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

