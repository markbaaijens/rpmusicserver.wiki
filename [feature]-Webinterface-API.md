# Description
Provide a web-API where the user can monitor status of RP Music Server (using CLI), like disks health and usage and activate certain actions like shutdown, reboot or update software.

# Functions
* info:
  * show machine-info: hostname, IP address
  * show version info (from revision.json)
    * current version
    * history
    * date/time of controller.py
  * system resources
    * memory total/used (percentage)
    * uptime
    * system load
    * swap usage total/used (percentage)
    * first 10 processes, sorted by CPU usage
![top command](https://www.booleanworld.com/wp-content/uploads/2017/09/top1.png?ezimgfmt=ng:webp/ngcb20)

  * show LMS server info
    * LMS version
    * nr of songs
    * nr of artists
  * show list op players
    * name
    * ip
    * model
    * modelname
    * isplaying
  * show status disks (usage + health)
    * system, data- + backup-disk
    * usage: df -h /dev/xxx
    * health: sudo apt install smartmontools => smartcl /dev/xxx
  * show all running docker containers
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
* use standalone-server https://flask.palletsprojects.com/en/2.0.x/deploying/wsgi-standalone/#gunicorn

# Projects
1. [Provide working API in installed RP Music Server; merge code from research-branch](https://github.com/markbaaijens/rpmusicserver/projects/3)
1. [Create a test-framework, based on bash & curl (see transcoder for inspiration)](https://github.com/markbaaijens/rpmusicserver/projects/4)
1. [Show machine-info: hostname, IP address (testing): /api/GetMachineInfo + test](https://github.com/markbaaijens/rpmusicserver/projects/5)
1. [Show version-info: current version/history: /api/GetVersionInfo + test](https://github.com/markbaaijens/rpmusicserver/projects/6)
1. [Show resources (CPU and memory usage): /api/GetResourceInfo + test](https://github.com/markbaaijens/rpmusicserver/projects/7)
1. [Show LMS server info: /api/GetLMSServerInfo + test](https://github.com/markbaaijens/rpmusicserver/projects/8)
1. [Show list of players: /api/GetPlayerList + test](https://github.com/markbaaijens/rpmusicserver/projects/9)
1. [Show status disks (usage + health): /api/GetDiskInfo + test](https://github.com/markbaaijens/rpmusicserver/projects/10)
1. [Show all running docker containers: /api/GetDockerInfo + test](https://github.com/markbaaijens/rpmusicserver/projects/11)
1. [Command to power off server: /api/DoPowerOffServer + test](https://github.com/markbaaijens/rpmusicserver/projects/12)
1. [Command to reboot server: /api/DoRebootServer + test](https://github.com/markbaaijens/rpmusicserver/projects/13)
1. [Command to update-command: /api/DoUpdateServer + test](https://github.com/markbaaijens/rpmusicserver/projects/14)

Ad 1. 
* webserver is installed and configured by install-script
* webserver is started at boot
* all calls are logged
* command `curl localhost:5000` returns: `{ "name": "rpmusicserver-api" }`



  