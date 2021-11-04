# Description
Pulls the new code and installs it (just like a fresh install)

As we speak, the following commands are needed for installing RP Music server:<br/>
`wget https://github.com/markbaaijens/rpmusicserver/archive/refs/heads/master.zip -O /tmp/rpmusicserver.zip`<br/>
`unzip -d /tmp -o /tmp/rpmusicserver.zip`<br/>
`rsync -r /tmp/rpmusicserver-master/* pi@raspberrypi:/tmp/rpmusicserver`<br/>
`ssh pi@raspberrypi "sudo chmod +x /tmp/rpmusicserver/scripts/* && sudo /tmp/rpmusicserver/scripts/install-rp.sh" `<br/>

A subset of these commands must be given to the command _updateserver_.

# Implementation
* driver is a single bash command (/usr/local/bin/updateserver); this serves a wrapper around install-rp.sh
* update is NOT automatic, so it must be done manually
* issueing update by:
  * CLI/ssh
  * API/curl
  * browser
* all scripts, especially install-rp.sh must be idem-potent

# Projects

1. [Create bash command (/usr/local/bin/updateserver)](https://github.com/markbaaijens/rpmusicserver/projects/1)
