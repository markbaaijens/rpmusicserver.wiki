# Description
Logfiles tend to grow indefinitely, so once in a while they shoud be truncated to prevent a full disk

## Log clients
* Transcoder => /var/log
* Web-API => {location of web-interface}/api/logs/
* LMS /media/usbdata/config/docker/lms/logs

# Possible solution
* use logrotate to cut the logs (now done by a crontab entry)?
  * can logrotate handle other locations than /var/logs?

# Projects
## (1) Streamline log locations
## (2) Implement solution for truncing log files (logrotate?)
