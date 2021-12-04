## Description
Auto-mount disk, auto-start backup, notification by LED

## LED-functions
* LED = off => na harddisk present
* LED = on => harddisk mounted
* LED = blinking => backup in progress (switches to on when ready and to off after auto-unmount)

## Info
* [Simple/cheap LED on pin](https://www.circuitbasics.com/how-to-control-led-using-raspberry-pi-and-python/)
* [Blinkstick: USB-led, commercial](https://www.blinkstick.com/)
* [Monitor mount-events](https://unix.stackexchange.com/questions/170829/how-to-catch-mount-events-on-linux)
  * udev does not handle manual mounts