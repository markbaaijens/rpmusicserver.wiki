[Projects](https://github.com/markbaaijens/rpmusicserver/projects?query=%5BWebinterface+API%5D+sort%3Acreated-asc+is%3Aopen)

# Description
Provide a web-API where the user can monitor status of RP Music Server (using curl), like disks health and usage and activate certain actions like shutdown, reboot or update software.

# Functions
* info:
  * ~~Root api/~~
    * Return api-name
  * ~~Show Api info /api/GetApiList~~
    * a list of each API-call & description
  * ~~show machine-info api/GetMachineInfo~~
    * hostname
    * IP address
    * OS version
  * ~~show version info (from /etc/rpms/revision.json)~~
    * current version
    * date/time of revision.json
  * ~~show system resources /api/GetResourceInfo~~
    * memory total/used (percentage)
    * swap usage total/used (percentage)
    * uptime
    * average load (1, 5, 15 minutes)
    * first 5 processes, sorted by CPU usage
    * first 5 processes, sorted by memory usage
  * show LMS server info api/GetLmsServerInfo
    * LMS version
    * nr of songs
    * nr of artists
  * show list op players api/GetPlayerList
    * name
    * ip
    * model
    * modelname
    * isplaying
  * ~~show status disks (usage + health) api/GetDiskList~~
    * system, data- + backup-disk
    * usage: df -h /dev/xxx
    * health: sudo apt install smartmontools => smartcl /dev/xxx
  * ~~show all running docker containers api/GetDockerContainerList~~
  * ~~show log-info (x = number of last lines 'tail')~~
    * ~~api/GetUpdateLog/x => /media/usbdata/config/update.log~~
    * ~~apt/GetApiLog/x => => /media/usbdata/config/api.log~~

* commands: 
  * ~~update-command api/DoUpdateServer~~
  * ~~power off server api/DoHaltServer~~
  * ~~reboot server api/DoRebootServer~~

# Implementation
* architecture: web-service (back-end/headless) & web-server (front-end)
  * app is optional (but might be fun to build)
* log all calls
* all returned data in the form of json

# Research
* (branch research-web-interface)
* code does already return MachineInfo by curl

## Todo
* use standalone-server https://flask.palletsprojects.com/en/2.0.x/deploying/wsgi-standalone/#gunicorn

## Testing
* /
  * ApiName => rpms-api
* GetMachineInfo
  * HostName => rpms
  * IpAddress => xxx
  * OsCodeName => bullseye
* GetVersionInfo
  * Test if correct revision.json is used in production, should be /etc/rpms/revision.json
  * Test update timestamp-mechanism: on install, /etc/rmps/revision.json is touched
* GetUpdateLog/x
  * Test if last x lines are returned from /media/usbdata/config/update/log
* GetApiLog/x
  * Test if last x lines are returned from /media/usbdata/config/api/log
* GetResourceInfo
  * Test if resource-info is returned
* GetDockerContainerList
* DoUpdateServer
* api/DoHaltServer
* DoRebootServer



