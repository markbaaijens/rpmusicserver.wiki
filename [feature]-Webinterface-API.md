# Description
Provide a web-API where the user can monitor status of RP Music Server (using CLI), like disks health and usage and activate certain actions like shutdown, reboot or update software.

# Functions
* show machine-info: hostname, IP address
* show CPU and memory usage
* status disks (usage + health)
  * data- + backup-disk
  * usage: df -h /dev/xxx
  * health: sudo apt install smartmontools => smartcl /dev/xxx
* power off server
* reboot server
* status/control docker images
* update-command
* modify IP address (raspi-config) 
  * stored in /media/usbdata/config/system.json
* modify wifi settings (raspi-config)
  * stored in /media/usbdata/config/system.json
* log all calls

## To be done when subsequent features are realised
* squeezelite configuration ?
  * stored in /media/usbdata/config/system.json
* backup
  * start backup (+ sync)
  * monitor progress (realtime)
* transcoder 
  * settings (/media/usbdata/config/system.json)
  * view logfile (realtime)


# Technical
* architecture: web-service (back-end/headless) & web-server (front-end)
  * app is optional (but might be fun to build)

# Research
* (branch research-web-interface)
* code does already return MachineInfo by curl

## Todo
* find out how to install and start
* start API-controller as sudo => pip3 must install globally!
* settings by settings.json
  * rename api-settings.json to settings.json
  * each settingname has a pretext: Api, Transcoder, etc.
  * API parameters:
    * ApiLogFileName
    * ApiLogFileSize
    * ApiLogBackupCount
    * ApiDebug 
  * Transcoder parameters:
    * TranscoderSourceFolder
    * .....
* install-script:
  * copy settings.json to /media/usbdata/config
  * modify settings
    * ApiDebug = False
    * ApiLogFileName = /media/usbdata/config/api.log
  * copy web-interface/api  => /usr/local/bin/rpmusicserver/web-interface
* rc.local
  * start API-controller
  * parameter for location of settings

  