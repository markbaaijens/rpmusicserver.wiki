# Description
Logfiles tend to grow indefinitely, so once in a while they should be truncated to prevent a full disk
https://www.digitalocean.com/community/tutorials/how-to-manage-logfiles-with-logrotate-on-ubuntu-16-04

## Log clients
* Transcoder => /media/usbdata/rpms/logs/transcoder.log
* Web-API => /media/usbdata/rpms/logs/api.log
* Update-command => /media/usbdata/rpms/logs/update.log
* LMS /media/usbdata/rpms/config/docker/lms/logs
* Transmission => no log files found

# Possible solution
* use logrotate to cut the logs (now done by a crontab entry)?
  * can logrotate handle other locations than /var/logs?

# Projects
1. ~~Streamline log locations~~
1. Implement solution for truncating log files (logrotate?)
