# Description
Pulls the new code and installs it (just like a fresh install)

As we speak, the following commands are needed for installing RP Music server:<br/>
`wget https://github.com/markbaaijens/rpmusicserver/archive/refs/heads/master.zip -O rpmusicserver.zip`<br/>
`unzip rpmusicserver.zip`<br/>
`rsync -r rpmusicserver-master/* pi@raspberrypi:/tmp/rpmusicserver`<br/>
`ssh pi@raspberrypi "sudo chmod +x /tmp/rpmusicserver/scripts/* && sudo /tmp/rpmusicserver/scripts/install-rp.sh"`<br/>

A subset of these command must be given to _update_. 

# Implementation
* motor is a single bash command (/usr/local/bin/rpmusicserver-update).
* update is NOT automatic, so it must be done manually
* issueing update by:
  * CLI
  * web-interface
* all scripts, especially install-rp.sh must be idem-potent

# Projects

## (1) Create bash command (/usr/local/bin/rpmusicserver-update)

### Description: 
Create a bash command so that a user/administrator can issue the update-command

### Acceptance criteria:
* Given a CLI-environment on RP Music Server (SSH or direct access)
* When a user issues a command rpmusicserver-update
* Then the latest software is downloaded from github and installed
(...)

