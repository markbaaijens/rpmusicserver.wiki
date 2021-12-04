## Description
Auto-mount disk, auto-start backup, notification by LED. This notification-LED on RPMS-server informs the user in each step op the mount- and backup-process.

## Use-case
* Start: backup-LED is off
* User takes his USB backup-disk and connects it to the RPMS-server
* Disk is auto-mounted; LED turns on
* After auto-mounting, the backup is auto-started; LED starts blinking
* After backup, LED stops blinking and turns on, indicating backup has finished
* Disk is auto-unmounted; LED turns off, indicating drive has been unmounted
* User can safely disconnect the drive after LED has been turned off

## LED-functions
* LED = off => na harddisk present
* LED = on => harddisk mounted
* LED = blinking => backup in progress (switches to on when ready and to off after auto-unmount)

## Info
* LED-options
  * [Simple/cheap LED on pin](https://www.circuitbasics.com/how-to-control-led-using-raspberry-pi-and-python/)
  * [Blinkstick: USB-led, commercial](https://www.blinkstick.com/)
* Monitor mount events
  * [By polling /etc/mtab](https://unix.stackexchange.com/questions/170829/how-to-catch-mount-events-on-linux)
    * udev does not handle manual mounts
  * [By udev](https://www.tecmint.com/udev-for-device-detection-management-in-linux/)