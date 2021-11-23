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
  * ~~show LMS server info api/GetLmsServerInfo~~
    * LMS version
    * nr of songs
    * nr of artists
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
* ~~/~~
* ~~GetMachineInfo~~
* GetApiList
  * BUG Nothing is shown
  * `import pathlib`
  * `pathlib.Path(__file__).parent.resolve()`
* GetVersionInfo
  * Test 
    * if correct revision.json is used in production, should be /etc/rpms/revision.json
    * update timestamp-mechanism: on install, /etc/rmps/revision.json is touched
  * BUG No output
    * `/etc/rmps/revision.json` => `/etc/rpms/revision.json`
  * BUG Location of revision.json in debug should be relative to module, not current folder (see GetApiList)
* ~~GetUpdateLog/x~~
* ~~GetApiLog/x~~
* GetLmsServerInfo
  * BUG {"message":"name 'url' is not defined"} => deleted line: `url = "http://rpms:9002/jsonrpc.js"`
* GetResourceInfo
  * uptime
    * Pi => 06:39:12 up 0 min,  1 user,  load average: 2.64, 0.73, 0.25
    * mark-hp-laptop => 07:37:07 up 0 min,  1 user,  load average: 1,72, 0,50, 0,17
  * BUG uptime | awk '{print $10}' should be 9
  * BUG uptime | awk '{print $11}' should be 10
  * BUG uptime | awk '{print $12}' should be 11
  * BUG UptimeInDays => Uptime
  * BUG Uptime => append with value-descriptor (min/days/etc.) `uptime | awk '{print $4}'`
* ~~GetDockerContainerList~~
* GetDiskList
  * BUG Healty for "/dev/mmcblk0p2" not working => device not found => remove Healthy
  * BUG Healty for "/dev/sda1" (usbdata) not working => SMART Health Status: OK <> PASSED => remove Healthy
  * BUG 9 disks (should be 3) => init disks on GetDiskList()
    * disks.clear()
* DoUpdateServer
  * BUG Should be async (nohup)
* DoHaltServer
  * BUG Should be async (nohup) => curl: (52) Empty reply from server
* DoRebootServer
  * BUG Should be async (nohup)



