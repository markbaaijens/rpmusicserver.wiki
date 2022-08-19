[Release a new version](https://github.com/markbaaijens/rpmusicserver/wiki/%5BInfo%5D-Release-new-version) | [Feature status tags](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Feature-status-tags) |  [Questions and decisions](https://github.com/markbaaijens/rpmusicserver/wiki/%5Binfo%5D-Questions-and-decisions)

# Revisions
(see revision.json in [master](https://github.com/markbaaijens/rpmusicserver/blob/master/revision.json) or [develop](https://github.com/markbaaijens/rpmusicserver/blob/develop/revision.json))

## Backlog

* 0.8
  * [bug] While formatting, the confirmation always is 'usbbackup' (despite choosing 'usbdata') [issue](https://github.com/markbaaijens/rpmusicserver/issues/95)
  * [bug] Sometimes, file rights issues comes to surface
    * solution
      * (crontab) 0  2 * * * root chmod 777 /media/usbdata/user/Publiek -R
    * cases:
      * User is unable to delete complete downloads from Samba-share (only transmission has rights on /Downloads/complete)
      * Sometimes a torrent will not start b/c no rights on /downloads/complete (that is the message in transmission/web)
  * Lower swappines (cat /proc/sys/vm/swappiness) to 1; despite 4 GB of RAM and using only 20%, swap is still used
    * cat /proc/sys/vm/swappiness
    * `if ([ $(grep -c 'vm.swappiness=1' /etc/sysctl.conf) -eq 0 ])`
    * `then`
    * `  sudo /bin/sh -c 'echo "vm.swappiness=1" >> /etc/sysctl.conf'`
    * `fi`
    * tested in production => solution works (swap-usage stays below 20%)
  * Implement synthing
    * expand /etc/rc.local with syncthing docker-container
    * web-interface: docker-page, resources-page, link to webpage
    * syncthing (operating under user pi = 1000) might have unsufficient rights for writing
      * (crontab) 0  2 * * * root chmod 777 /media/usbdata/user/Publiek -R
    * transcoder: exclude file .stfolder from folder clean-up
      * work-a-round /usr/local/bin/transcode: touch /media/usbdata/user/Publiek/Muziek/ogg/.stfolder
      * structural solution
        * (rpms) reimplement placement of transcoder-settings.json (by install-rp,sh)
          * exclude dry-run, verbose, logflder
        * (rpms) reimplement transcode bash-file (read settings from transcoder-settings.json, pass them as parameter)
        * (transcoder) remove feature transcoder-settings.json
        * (transcoder) implement extra parameter --ignore-files (multiple files separated by ;)
          * when clean-up, check if file at hand is contained in value of --ignore-files
        * (rpms) implement new parameter --ignore-files=/media/usbdata/user/Publiek/Muziek/ogg/.stfolder in transcode bash-file
  * ~[documentation] Troubleshooting/network~
  * ~~[doc] Document in readme if hostname ('rpms') cannot be resolved => access trough IP-address~~
* 0.9
  * [DR14Tool integration](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-DR14Tool-integration)
  * [bug] In weblog, frequent 'Starting new HTTP connection', seems to hang, use a [proper wsgi-server](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Proper-WSGI-production-server) like gunicorn
  * [bug] Swapping usbbackup to usbdata seems to works (web/disk-info shows a mounted disk) but no data is seen on /media/usbdata (by ssh); probably a rights issue
  * [bug] No command StartDocker
  * [doc] Explain connection between (Samba) smb://rpms/Publiek/Muziek and LMS-setting /music (= due to docker-nature/virtual drive)
  * [doc] Show url (in plain text) for transcoder-settings in readme
  * [doc] If hostname or ip of rpms does not show up, mention to connect a display and keyboard to the pi (readme)
  * [bug] [web] Link to revision list should open a new tab (incorporate target="_blank" in class "external-link"?)
  * [web] If hostname cannot be resolved, change external links to lms + transmission (etc.) to ip-address instead of name
  * [web] Show OS-number and bit-variant (32/64-bit)
  * [web] Show Home next to icon
  * [web] Generic:
    * Display hourglass on long running operations (Services)
    * Auto-update data like average load, services, cpu-temp, backup-status, etc.
    * Prevent flickering, pre-load css-file (maybe obsolete once bootstrap is used)
  * [web] Navigation
    * Move Services and Docker to the back
    * Horizontal navigation-bar https://www.w3schools.com/css/css_navbar_horizontal.asp
    * Bread-crumbs
  * [web] Commands
    * Rename Commands to Tasks
    * Show task as button (css); see github for inspiration
      * https://www.w3schools.com/css/css3_buttons.asp
    * Show confirmation-dialog for each task
    * Rename 'HaltServer' tp 'StopServer'
  * [web] Provide a confirmation-dialog for each task (to prevent accidental activation)
  * [web] Show Info
    * Show checkmark/cross after VersionOverride
    * Show memory after with RpModel, delimiter is a dot
    * All resources: 
      * 10GB <small>5% used</small> of 200GB
      * show gauge
    * Show checkmark in green and cross as red
  * [web] Transcoder: 
    * replace edit-icon with button
    * show prefix of foldername small and separated from user-value
    * transcoder-log: extra entry for showing only transcoded files
      * cat /media/usbdata/rpms/logs/transcoder.log | grep 'transcoding file' | tail -n 20
      * add parameter searchTerm in logic/TailFromFile
    * task 'Transcode now' on 'Tasks' and 'Transcoder' pages
    * transcoder-log: extra entry for showing error entries; search for 'an error occured during transcoding'
  * [web] Backup
    * Make backup more prominent, in a separate page/menu-item
    * implement/use logic/GetBackupInfo()
    * Get date/time of last executed backup (read from backup.log); show history as log-output
      * cat /media/usbdata/rpms/logs/backup.log | grep 'executing backup' | tail -n 1 | cut -c1-19
      * add parameter searchTerm in logic/TailFromFile; or create special purpose=function
      * extend api/GetBackupInfo
  * [web] Log-pages
    * show download-button
    * links/radiobutton/combobox for number of lines, default = 20; remove '0 20 50 100' from calling pages
    * Auto-refresh log-pages
  * [web] Disks: 
    * show unmounted disks (as a separate item)
    * mount-button to mount all (unmounted) disks; reload samba docker-image if needed (usbbackup)
    * combine size & used (like resources)
    * combine device & mountpoint: "DeviceName /dev/sda1 mounted at /media/usbdata"
  * [web] LMS
    * Show list of players, url to local site (like pyCorePlyer) if available
  * [web] Transform Home to dashboard 
    * datadisk-usage (gauge)
    * memory-usage (gauge)
    * avaerage load (graphical indicator); change to cpu% (average over all cpu's?)
    * can update (move other info to separate page)
    * Transcoder active yes/no
    * Button for backup
  * [web] Eye-candy
    * Proper and shorter labels everywhere
    * Remove tooltips to be more touch-friendly
      * CanUpdate (several pages)
      * AverageLoad
      * Transcoder/edit
    * Darkmode (prevent flickering)
  * [web] Misc
    * When opened from a shortcut in Android, [open without addressbar](https://stackoverflow.com/questions/44535687/add-website-to-home-screen-without-address-bar)
    * Faster execution of service-detection (takes 3s now)
      * execute nmap-command once, store result
    * Export list of music-library to a file for sharing (make use of DR14Tool)
      * commandline 'tree'? Shows the physical structure (may not be needed); maybe as an option?
* 0.10
  * Samba-share for usbbackup-disk; read-only, only expose /media/usbbackup/user/Publiek
    * [bug] USB-drive for backup (ext2) does not automount (with the same settings, the same drive DOES mount on the MSI)
    * [bug] samba-share on backup does detect a unmount, but not a mount; samba should be restarted (sudo docker kill lms && sudo /etc/rc.local)
    * udev => 
      * https://opensource.com/article/18/11/udev
      * https://www.tecmint.com/udev-for-device-detection-management-in-linux/
    * simple solution: create a task + link for mounting and restarting samba/docker
  * Automatic update of docker-images; log to docker-update.log; by crontab
    * Detect new version: https://stackoverflow.com/questions/26423515/how-to-automatically-update-your-docker-containers-if-base-images-are-updated
    * Update:
      * sudo stop [container-name]  # Container is automatically removed thorough the -rm start-parameter
      * sudo pull [registry-name]
      * [start container]
  * Move documentation to ReadTheDocs (feeded from a separate github-repo dedicated for documentation)
    * https://docs.readthedocs.io/en/stable/tutorial/
  * Use caching (60s) for api/web https://flask-caching.readthedocs.io/en/latest/; GetVersionInfo, Root
  * Provide feedback in update-log from install-rp.sh while updating; let update-script do the reboot instead of install
* 1.0
  * [web] dark mode, eye candy (bootstrap?) 
    * https://pythonhosted.org/Flask-Bootstrap/basic-usage.html 
    * https://www.youtube.com/watch?v=PE9ZGniSDW8 ( user {{ super }}
    * https://www.youtube.com/watch?v=BKoiXBxUIX0
    * Themes https://bootswatch.com/slate/
    * Icons https://icons8.com/icons
      * halt, reboot, etc.
* 2.0
  * [Push notifications to Telegram](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Push-notifications-to-Telegram)
  * [Enhanced backup: auto-mount disk, auto-start backup, notification by LED](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Enhanced-backup-(auto-mount,-auto-start,-notification))
  * [Webinterface frontend (eye-candy)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(eye-candy))
  * Create a Android-app/deskop client using crossplatform python package [kivy](https://kivy.org/#home)
    * [Kivy-tutorial](https://www.youtube.com/watch?v=bMHK6NDVlCM&list=PLzMcBGfZo4-kSJVMyYeOQ8CXJ3z1k7gHn&index=1); use kivy-language for a css-
like design
    * [Android-app with kivy](https://www.youtube.com/watch?v=6gNpSuE01qE)
    * [Rebuild WhatsApp with kivy](https://www.youtube.com/watch?v=PaaVaBNIFnM)
  * cloud-backup (fase 1: dedicated pi at a private location (bandwidth throtteling! fase 2: rented location at a data centre)
  * Prevent deleting Muziek by setting minimal rights
  * Integration of [fakeflac](https://github.com/mevdschee/fakeflac); tool should scan source-folder, calculate for each flac-file the 'fake-value' = 0 - 100 and produce a file like dr14.txt
* obsolete
  * Use NFS (parallel to Samba) for file sharing (might be must faster in transfer/metadata)
    * https://blog.ruanbekker.com/blog/2020/09/20/setup-a-nfs-server-with-docker/
  * Disable mysqueezebox.com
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

## Past
* 0.7
  * ~~[bug] Fixed font-size to have a uniform appearance~~
  * ~~Some small cosmetic updates to web~~
  * ~~[bug] Do not exclude `Downloads` on backup; b/c otherwise, backup is *not* a mirror of the data-disk~~
  * ~~[bug] Update-script cannot handle version-numbers > 9
  * ~~[bug] logrotate is (still) to agressive, does not respect setting of minimal file-size; thus creating empty log-files~~
  * ~~[bug] Timestamp of last update was not in local time~~
  * ~~Expose revision.json through web~~
  * ~~[documentation] Extend readme with troubleshooting-section, steps when migrating from an existing LMS-server~~
* 0.6
  * ~~Choice for development installation, hostname = `rpmsdev`~~
  * ~~Faster reboot/halt by first killing docker-containers~~
  * ~~Enhance readme, commands for transcoder- and backup-progress, extended disaster-recovery~~
  * ~~[Webinterface frontend (functional)](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Webinterface-frontend-(functional))~~
  * ~~Install nmap as standard tool~~
  * ~~Service-detection (api + web)~~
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
* 0.3
  * ~~[bug] Time on Pi lags 1 hour~~
  * ~~[Better logfile management](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Better-logfile-management)~~
  * ~~[Backup - server-based](https://github.com/markbaaijens/rpmusicserver/wiki/%5Bfeature%5D-Backup---server-based)~~
  * ~~Extend api/GetMachineInfo with RpModel and CpuTemp~~
  * ~~Kill docker-containers for faster reboot after install~~
  * ~~Document system requirements~~
  * ~~[bug] Remove filter in disk-detection in burn-script; remove default~~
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
* 0.1
  * ~~Scripts for basic installation for first production version; functions: LMS & Samba~~


