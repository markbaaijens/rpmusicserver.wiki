# Description
User should be able to do a backup

# Implementation
* disk: type = exfat, label = usbbackup
* mount by fstab
* what is copied:
  * complete contents of usbdata-disk, starting in root '/'
* how to fire up:
  * bash-command: `backup-rpms`
  * API-call: api/DoBackup
  * [future] webserver (GUI)
* logging
  * log all backup-events with date/time to `/media/usbdata/config/backup.log`
  * log backup-details `/media/usbdata/config/backup-details.log`
    * is overwritten each time a backup starts
    * which files are backupped, etc.

# API
* start backup
* monitor progress (pseudo realtime, by tailing `backup-details.log`)
* show log
* extend api/GetDiskList with usbbackup-disk
