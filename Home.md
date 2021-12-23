[Feature status tags](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Feature-status-tags) | [Tagging in git for versioning](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Tagging-in-git) | [Questions and decisions](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Questions-and-decisions)

# Revision history 
(see revision.json in [master](https://github.com/markbaaijens/rpmusicserver/blob/master/revision.json) or [develop](https://github.com/markbaaijens/rpmusicserver/blob/develop/revision.json))

* 0.6
  * ~~Choice for development installation, hostname = `rpmsdev`~~
  * Faster reboot/halt: define bash-script kill-docker, then reboot-server & halt-server which execute kill-docker; redefine api-calls DoHaltServer & DoRebootServer; use kill-docker script also in install-script
  * Extend readme
    * command for viewing transcoder-progress
    * command for viewing detailed backup-progress
    * extend disaster-recovery: 
      * corrupt sd card (software/hardware): (buy card) - burn - install
      * broken Pi: buy new Pi, swap SD-card
  * Prevent deleting Muziek by setting minimal rights
  * [documentation] Extend readme with troubleshooting-section
    * Steps when migrating from an existing LMS-server; reconfigure all clients (not autodetected by RPMS; except piCorePlayer)
    * Steps when hostname cannot be found
  * Samba-share for usbbackup-disk; read-only, only expose /media/usbbackup/user/Publiek
    * [bug] USB-drive for backup (ext2) does not automount (with the same settings, the same drive DOES mount on the MSI)
    * [bug] samba-share on backup does detect a unmount, but not a mount; samba should be restarted (sudo docker kill lms && sudo /etc/rc.local)
    * udev => 
      * https://opensource.com/article/18/11/udev
      * https://www.tecmint.com/udev-for-device-detection-management-in-linux/
* 0.5
  * ~~[bug] Very slow formatting of backup-disk (ext2); format as ext4~~
  * ~~[bug] api/ is an array of nodes within a node; should be array of nodes~~
  * ~~[bug] In api-calls for modifying transcoder-settings: remove setting-name in request-data; simplify api-names~~
  * ~~[bug] In api/GetDiskList, remove '%' in UsedPercentage; return as int~~
* 0.4
  * ~~[bug] In readme, instructions for formatting backup-disk pointed to burn-image script~~
  * ~~[bug] Wrong mountpoint for backup-disk so disk could not be found~~
  * ~~api/GetDiskList: DiskStatus => IsOnline~~
  * ~~[bug] Install nmap on client-machine in readme as a separate step~~
  * ~~Reformat transcoder-section in readme: change setting by api-call via curl; link to LMS-settings~~
  * [infrastructure] Release:
    * ~~Update CurrentVersion in revision.json & check for completeness~~
    * ~~Integration-test~~
    * Git: Merge development to master
    * Git: Merge master to development (master must not be behind develop)
    * Git: Tag v0.4
* 0.3
  * ~~[bug] Time on Pi lags 1 hour~~
  * ~~[Better logfile management](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Better-logfile-management)~~
  * ~~[Backup - server-based](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Backup---server-based)~~
  * ~~Extend api/GetMachineInfo with RpModel and CpuTemp~~
  * ~~Kill docker-containers for faster reboot after install~~
  * ~~Document system requirements~~
  * ~~[bug] Remove filter in disk-detection in burn-script; remove default~~
  * [infrastructure] Release:
    * ~~Update CurrentVersion in revision.json & check for completeness~~
    * ~~Integration-test~~
    * ~~Git: Merge development to master~~
    * ~~Git: Merge master to development (master must not be behind develop)~~
    * ~~Git: Tag v0.3~~
* 0.2 (requires a re-install b/c changing the hostname has been moved to the burn-script)
  * ~~[infrastructure] Merge branch `research-web-interface`; move from `master` to `develop` as the default branch~~
  * ~~[Update command](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Update-command) - for inline updating~~
  * ~~[Change installation defaults](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Change-installation-defaults) => hostname = rpms password = rpms~~
  * ~~[Upgrade to Debian version 11 (bullseye), now: Buster](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Upgrade-to-Raspbian-version-11-Bullseye)~~
  * ~~[Webinterface API](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-API)~~
  * ~~Activate transmission; modify rc.local, update readme, add line to revision.json~~
  * ~~[bug] If updating from other than `master`, do not check versions~~
  * ~~[Transcoder integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Transcoder-integration)~~
  * ~~[bug] Renamed LMS to 'RP Music Server'~~
  * ~~Splitted config-folder into /rpms/config for config and /rmps/logs for logs~~
  * [infrastructure] Release:
    * ~~Git: Rename tag v1.0 to v0.1~~
    * ~~Update CurrentVersion in revision.json & check for completeness~~
    * ~~Integration-test~~
    * ~~Git: Merge development to master~~
    * ~~Git: Tag v0.2~~
* 0.1
  * ~~Scripts for basic installation for first production version; functions: LMS & Samba~~

# Backlog
* 0.7
  * [DR14Tool integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-DR14Tool-integration)
* 1.0
  * [Webinterface frontend (functional)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(functional))
* 1.1
  * [Push notifications to Telegram](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Push-notifications-to-Telegram)
  * [Enhanced backup: auto-mount disk, auto-start backup, notification by LED](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Enhanced-backup-(auto-mount,-auto-start,-notification))
  * [Webinterface frontend (eye-candy)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(eye-candy))
  * Create a Android-app/deskop client using crossplatform python package [kivy](https://kivy.org/#home)
    * [Kivy-tutorial](https://www.youtube.com/watch?v=bMHK6NDVlCM&list=PLzMcBGfZo4-kSJVMyYeOQ8CXJ3z1k7gHn&index=1); use kivy-language for a css-
like design
    * [Android-app with kivy](https://www.youtube.com/watch?v=6gNpSuE01qE)
    * [Rebuild WhatsApp with kivy](https://www.youtube.com/watch?v=PaaVaBNIFnM)
* other
  * [documentation] Disaster-recovery: burn sd-card, format usbdata-disk, copy all (user)data from usbbackup to usbdata
  * [Proper-WSGI-production-server](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Proper-WSGI-production-server)
  * Disable mysqueezebox.com
  * Integration of [fakeflac](https://github.com/mevdschee/fakeflac); tool should scan source-folder, calculate for each flac-file the 'fake-value' = 0 - 100 and produce a file like dr14.txt
  * Install squeezelite
    * config in config file /media/usbdata/config/settings.json
    * API squeezelite configuration
  * Flexible mounting (webinterface/copy fstab => usbdisk, etc.)
  * (install-rp.sh) users:
    * delete obsolete users like ubuntu, pi, etc.
    * create user 'user'(+ password)
    * change root-password
  * Extra settings
    * API: modify IP address (raspi-config); stored in /media/usbdata/config/settings.json
    * API: modify wifi settings (raspi-config); stored in /media/usbdata/config/settings.json

