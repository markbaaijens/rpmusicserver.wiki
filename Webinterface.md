# Functions:
* power on/off server
* show/modify IP-adres (raspi-config)
* show/modify wifi settings (raspi-config)
* status/control docker images
* status disks (filling + health)
  * data- + backup-disk
* rescan LMS (full/partial) https://www.blisshq.com/music-library-management-blog/2014/12/16/three-ways-rescan-lms/
  * url: http://lms:9000/settings/index.html?p0=rescan
* squeezelite configuration ?
* backup
  * start backup (+ sync)
  * monitor progress (realtime)
* transcoder 
  * settings => media/usbdisk/config/transcoder
  * view logfile (realtime)

# Technical
* architecture: web-service (back-end/headless) & web-server (front-end)
* progressive interface
  * must adapt to small form factors like a phone
  * app might be obsolete (but fun to build!)
  