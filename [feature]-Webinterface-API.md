# Description
Provide a web-API where the user can monitor status of RP Music Server (using CLI), like disks health and usage and activate certain actions like shutdown, reboot or update software.

# Functions
* info:
  * show machine-info: hostname, IP address
  * show CPU and memory usage
    * all processors cpu
    * memory
    * swap
    * first 10 processes
  * show status disks (usage + health)
    * data- + backup-disk
    * usage: df -h /dev/xxx
    * health: sudo apt install smartmontools => smartcl /dev/xxx
  * show all running docker containers
  * show install info
    * CurrentVersion in revision.json
    * date/time of controller.py
* commands: 
  * update-command
  * power off server
  * reboot server

# Implementation
* architecture: web-service (back-end/headless) & web-server (front-end)
  * app is optional (but might be fun to build)
* log all calls
* all returned data in the form of json

## To be done when subsequent features are realised
* squeezelite configuration ?
  * stored in /media/usbdata/config/system.json
* backup
  * start backup (+ sync)
  * monitor progress (realtime)
* transcoder 
  * settings (/media/usbdata/config/system.json)
  * view logfile (realtime)

# Research
* (branch research-web-interface)
* code does already return MachineInfo by curl

## Todo
* start API-controller as sudo => pip3 must install globally!
* log all calls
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

# Projects
1. Finish research: provide working API in installed RP Music Server; merge code
1. Show machine-info: hostname, IP address (testing): /api/ShowMachineInfo
1. Show CPU and memory usage: /api/ShowResourceInfo
1. Show status disks (usage + health): /api/ShowDiskInfo
1. Show all running docker containers: /api/ShowDockerInfo
1. Show installation info: /api/ShowInstallationInfo
1. Command to power off server: /api/PowerOffServer
1. Command to reboot server: /api/RebootServer
1. Command to update-command: /api/UpdateServer


  