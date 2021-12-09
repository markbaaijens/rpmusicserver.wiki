# Description
User should be able to do a server-based backup. Meaning, the backup-disk is hooked up with the server, not a client machine. Server-based backup has the advantage of being much faster, in copying itself but also in transferring meta-data (seconds instead of minutes).

# Implementation
* disk-type choice 
  * https://www.howtogeek.com/73178/what-file-system-should-i-use-for-my-usb-drive/
  * exfat is not (yet) natively supported under Ubuntu 20.04 b/c it is proprietary
    * https://askubuntu.com/questions/100278/how-do-i-install-and-mount-an-exfat-partition
    * gparted cannot format exfat
  * fat32 cannot backup files > 4 GB
    * universal access by all OS'es; no rights issues
  * NTFS is too much Windows-like
  * ext3/4
    * journaled, not suitable for mobile disks
    * rights issues when mounted as non-root
    * cannot be read in Windows without loading drivers
  * ext2 cannot be mounted by default on Windows
    * https://www.diskinternals.com/linux-reader/access-linux-ext2-or-ext3/
    * ext cannot be accessed by MacOS or Windows (only with specific drivers)
    * rights issues when mounted as non-root
  * => ext2 it should be (by exposing backup-data as samba-share, disktype becomes mostly irrelevant)
* format disk: type = fat32, label = usbbackup 
  * [wipedisk]
  * [todo] mkfs.ext2 -F -L 'usbbackup' '/dev/sda1'
  * sudo fatlabel /dev/sda1 usbbackup
  * samba
    * mkdir -p /media/mark/usbbackup/backup/server/publiek
    * sudo chmod 777 -R /media/mark/usbbackup
  * direct
    * sudo chmod 777 -R /media/mark/usbbackup
  * sample code to backup through samba:
    * `rsync --verbose --progress --delete --update -rta --modify-window=2 --max-size=4GB /run/user/$UID/gvfs/smb-share:server=msi\,share\=public/* /media/mark/usbbackup/backup/server/publiek --exclude /Downloads`
    * `sync`
* mount by /etc/fstab
  * [create mountpout by mkdir]
  * LABEL=usbbackup /media/usbbackup ext2 auto,nofail 0 0 
* backup by rsync:
  * `rsync --verbose --progress --delete --update -rta /media/usbdata/* /media/usbbackup --exclude Downloads --exclude lost+found`
* what is copied:
  * complete contents of usbdata-disk, starting in root '/'
* how to fire up:
  * bash-command: `backup-server`
    * mount usbbackup-disk
    * backup (rsync)
    * safe disconnect `sync`
  * API-call: api/DoBackup
  * [future] webserver (GUI)
* logging
  * log all backup-events with date/time to `/media/usbdata/config/backup.log`
  * log backup-details `/media/usbdata/config/backup-details.log`
    * is overwritten each time a backup starts
    * which files are backupped, etc.

# API
* start backup `api/DoBackup`
  * must be given as async (use `nohup`) to end the call as soon as possible
* monitor progress `api/GetBackupDetails` (pseudo realtime, by tailing `backup-details.log`)
* show log backup.log `api/GetBackupLog/x`
* extend `api/GetDiskList`

# Projects
* ~~test if etx2 is readable across Linux, Windows en MacOS => no, but backup-data will be exposed by samba~~
* ~~test ext2 automount~~
* extend script format-uskdisk.sh for formatting usbbackup-disk
  * fat32
    * [todo] mkfs.ext2 -F -L 'usbbackup' '/dev/sda1'
    * sudo fatlabel /dev/sda1 usbbackup
  * ext2 
    * mkfs.ext2 -F -L 'usbbackup' '/dev/sda1'
* extend /etc/fstab
  * fat32: LABEL=usbbackup /media/usbbackup vfat auto 0 0 
    * => auto-mount is NOT working
  * ext2: LABEL=usbbackup /media/usbbackup ext2 auto 0 0 
* create command `backup-server` in $source/files/usr/local/bin
  * fat32
    * sudo mount -a
    * sudo rsync --verbose --progress --delete --update -rt /media/usbdata/* /media/usbbackup --exclude Downloads --exclude lost+found
    * => gives lots of trouble with rights issues while syncing; note that the 'a' option (-rta) has already been removed due to these problems
  * ext2 
    * rsync --verbose --progress --delete --update -rta /media/usbdata/* /media/usbbackup --exclude Downloads --exclude lost+found
  * sync
* install backup-server file in /usr/local/bin
* implement logging
  - event-based
  - details
* implement API as described



