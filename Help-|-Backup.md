You can make a backup of all the data contained in your RPMS-server. You have the choice for a full, server-based backup. Or a remote backup, where your backup contains basically the data/user-part of RPMS. A proper backup is the basis for [disaster recovery](https://github.com/markbaaijens/rpmusicserver#disaster-recovery).

## Server-based backup 
The advantage of the server-based (local) backup is that the resulting backup is an identical copy of the data-disk, making it very easy to switch in case of a disaster. The disadvantage is that you have to have local access to the server (Pi) for attaching the backup-disk.

This backup will be done to a dedicated backup-disk, connected to the Pi itself, thus a server-based backup.

Note. Backups will be made automatically at night once the backup-disk is attached to the Pi.

### Steps to create a server-based backup
* format a disk dedicated for RPMS-backups (you only have to do this once):
  * connect your (empty) backup-disk to your PC
  * `wget https://github.com/markbaaijens/rpmusicserver/raw/master/scripts/format-usbdisk.sh -O /tmp/format-usbdisk.sh && chmod +x /tmp/format-usbdisk.sh && sudo /tmp/format-usbdisk.sh`
    * enter your (personal) password of the client-machine
  * follow the instructions to format as a BACKUP-disk
* engage the backup:
  * connect your backup-disk to the Pi
  * in the web-interface, under Backup, click Backup
  * disconnect backup-disk

### Viewing backup-data on the usbbackup-disk
In case of a server-based backup, your backup will be made to a separate backup-disk. You can view the data on this disk, either online or offline:

* for viewing _online_, the backup-disk has to be attached to the Pi. Simply point your file explorer to `smb://rpms/backup` and then you can view all the files on that disk.
* for viewing _offline_, the backup-disk has to be attached to your own PC or laptop. The backup-disk is formatted as ext4 so this format is natively supported on Linux, thus being plug-and-play. Windows however requires additional drivers for viewing ext-drives. And worse, MacOS does NOT support ext4 at all! (despite extX being open-source/open-standard).

## Disk-upgrade
If you want to upgrade your disk to a larger one without any loss of your user-data, but also without any loss of system-data/configuration. 

Create a backup on the new (larger) disk. After creating the new backup, you can use the backup-mechanism. Because the backup is an exact mirror of de data-disk, exchanging these two by renaming some labels, should do the trick. See [Data-disk crash]( https://github.com/markbaaijens/rpmusicserver#data-disk-crash)

## Remote backup
The advantage of the remote backup is that you can use a protocol at wish, be it ssh/rsync or syncthing (which is built-in in RPMS) or SMB. The disadvantage of a remote backup is that in case of a disaster, it is a lot more work to get up-and-running again.

Note that system-data is also present on the data-part ('Public') in the form of a file rpms-system.zip. Thus, as you backup the user-data, you also backup the system-files resulting in a full backup. 

For a backup using rsync over SSH, here is an example-script:<br>

`#!/bin/bash`<br/> 
`rsync --progress --delete -rtv --max-size=4GB --modify-window=2 \`<br/> 
`	pi@rpms:/media/usbdata/user/* \`<br/> 
`	/media/$USER/<disklabel of backup-disk>/backup/user`<br/> 
`sync`<br/> 

# Disaster Recovery
Disaster can come from anywhere: a broken Pi (very unlikely), a corrupt SD-card or a data-disk which gets broken. In each case, the solution within RPMS is very simple

## Broken Pi (very unlikely)
Steps to get back on track:
* obtain a new Pi which meets the system requirements (see above)
* swap the SD-card from the defect Pi
* connect your data-disk
* boot up the new Pi and you are ready to go

You may possibly need to [reconnect player(s)](https://github.com/markbaaijens/rpmusicserver#reconnect-players-after-lms-migration)

## Corrupt SD-card
Steps to get back on track:
* if the hardware is damaged, obtain a new card, otherwise, use the same card
* burn and install RPMS onto the card (see above for instructions)

* now you are ready to go

You may possibly need to [reconnect player(s)](https://github.com/markbaaijens/rpmusicserver#reconnect-players-after-lms-migration)

## Data-disk crash
_In case of a server-based backup_, you are 'lucky': b/c the backup-disk is an exact copy aka mirror of the data-disk and even of the same disk-type (ext4), you can simply swap them once the data-disk has been crashed. 

Steps to get back on track:
* shut down the Pi
* unplug the usbbackup-disk from the Pi
* unplug the usbdata-disk from the Pi
* plug the usbbackup-disk into your local machine
* rename the label of the backup-disk from `usbbackup` to `usbdata` 
  * for renaming the disk, use your favorite disk-tool (Disks, gparted, etc.)
* unplug the newly renamed disk (which is now `usbdata`) from your local machine
* connect the renamed disk to the Pi
* boot up the Pi
* check if everything is working correctly (smb, transcoding, lms, etc.) 

By now, the backup-disk has been automagically changed into a data-disk and you can go on from the last backup that you made.

Note. As a bonus, you might rename the original usbdata-disk from `usbdata` to `usbbackup` and plug it into the Pi. Then you can do your backups again, as usual.

_In case of a remote backup_, you have more work to do: 
* reformat a (new) disk for usbdata-usage (see instructions above)
* copy all data from the remote backup location to the data-disk under '/user'
* unzip rpms-system.zip (this file is present in the root of the data-backup)
* copy the contents of rpms-system.zip to /rpms
* attach the newly formatted and populated data-disk to the Pi
* reboot and you are back in business

Remember to make a backup to a new backup-disk immediately!

[Top](https://github.com/markbaaijens/rpmusicserver/wiki/Help)
