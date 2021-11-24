# Description
Integrate [Transcoder](https://github.com/markbaaijens/transcoder) into RP Music Server so that RP Music Server will automatically transcode file whenever there is a change in the losless-tree. User can set properties for source-tree, transcoding type (ogg/mp3) and quality levels).

# Steps to integrate Transcoder into RP Music Server
* [install-rp.sh] install packages (see transcoder readme)<br/>
`sudo apt install vorbis-tools  # oggenc`<br/> 
`sudo apt install lame`<br/>
`sudo apt install flac`<br/>
`sudo apt install python3-mutagen # alternative $ pip3 install mutagen`<br/>
`sudo apt install python3-pil  # alternative $ pip3 install pillow`<br/>
* [install-rp.sh] install transcoder executable
  * download from tag v1.0 of transcoder (must be applied)<br/>
`wget https://raw.githubusercontent.com/markbaaijens/transcoder/master/transcoder.py -O /usr/local/bin/transcoder.py -q`<br>
`chmod +x /usr/local/bin/transcoder.py`
* [install-rp.sh] copy settings-file to /media/usbdata/config/transcoder-settings.json and change values if needed<br/>
`sourcefolder = "" # Source folder containing lossless (flac) files`<br/>
`logfolder = /media/usbdata/config`<br/>
`oggfolder = "" # If NO folder is given, no transcoding to ogg`<br/>
`mp3folder = "" # If NO folder is given, no transcoding to mp3`<br/>
`oggquality = 0 # If NO value is given, value comes from default of transcoder = 1`<br/>
`mp3bitrate = 0 # If NO value is given, value comes from default of transcoder = 128`<br/>
* [install-rp.sh] create bash script /usr/local/bin/transcode
  * stored in rpmusicserver/files/system
  * content (sample code)
    * skip trancoder if no sourcefolder/oggfolder/mp3folder<br/>
`python3 /usr/local/bin/transcoder.py --settingsfile /media/usbdata/config/transcoder.json`<br/>
`chmod 777 $music_root_mp3/* -R -f`<br/>
`chmod 777 $music_root_ogg/* -R -f`<br/>
* [install-rp.sh] create entries in /etc/crontab<br/>
`20 *    * * *   root    transcode  # Execute every hour`<br/>
`#52 6    1 * *   root    rm /var/log/transcoder.log # Remove log every month`<br/>

# API
* view/change settings (/media/usbdata/config/transcoder.json)
  * api/ChangeSettingTranscoder/sourcefolder, should prefix with `/media/usbdata/user/Publiek/Muziek`
* view logfile (pseudo realtime)

# Usage
Modify /media/usbdata/config/transcoder/transcoder.json; first by hand, later by a web-interface. If no value for sourcefolder and either oggfolder or mp3folder is given, Transcoder does nothing. Quality-levels are optional: if no values are given, Transcoder resorts to its own defaults.

# Discussion
* use .json or .sh as the settings file? => json
  * json is the standard for settings, but might be more difficult to manipulate in bash [Possible solutions](https://stackoverflow.com/questions/1955505/parsing-json-with-unix-tools)
* use logrotate to cut the logs (now done by a crontab entry)?
  * can logrotate handle other locations than /var/logs? => use logrotate (handled in a different feature)
* log to /media/usbdata/config/transcoder.og instead of /var/log? => log to /media/usbdata/config/transcoder.log (concept: move away all settings and logs from the server it self)

# Projects
1. [install-rp.sh] install packages (see transcoder readme)<br/>
1. [install-rp.sh] install transcoder executable<br/>
1. [install-rp.sh] extend settings-file /media/usbdata/config/transcoder.json<br/>
1. [install-rp.sh] create bash script /usr/local/bin/transcode (makes use of transcoder.json)
1. [install-rp.sh] extend /etc/crontab
1. [API] view settings (/media/usbdata/config/transcoder.json)<br/>
1. [API] change settings (/media/usbdata/config/transcoder.json)<br/>
1. [API] view logfile (realtime)<br/>



