# Steps to integrate Transcoder into RP Music Server:
* [install-rp.sh] install packages (see transcoder readme)<br/>
`sudo apt install vorbis-tools  # oggenc`<br/> 
`sudo apt install lame`<br/>
`sudo apt install flac`<br/>
`sudo apt install python3-mutagen # alternative $ pip3 install mutagen`<br/>
`sudo apt install python3-pil  # alternative $ pip3 install pillow`<br/>
* [install-rp.sh] install transcoder executable<br/>
`wget https://raw.githubusercontent.com/markbaaijens/transcoder/master/transcoder.py -O /usr/local/bin/transcoder.py -q`<br>
`chmod +x /usr/local/bin/transcoder.py`
* [install-rp.sh] create settings-file /media/usbdata/config/transcoder/settings.json<br/>
`music_root_lossless= # Source folder containing lossless (flac) files`<br/>
`music_root_ogg= # If NO folder is given, no transcoding to ogg`<br/>
`music_root_mp3=  # If NO folder is given, no transcoding to mp3`<br/>
`ogg_quality= # If NO value is given, value comes from default of transcoder = 1`<br/>
`mp3_quality= # If NO value is given, value comes from default of transcoder = 128`<br/>
* [install-rp.sh] create bash script /usr/local/bin/transcode
  * stored in rpmusicserver/files/system
  * script reads from /media/usbdata/config/transcoder/settings.json and compiles the command on the fly
  * content (sample code)<br/>
`python3 /usr/local/bin/transcoder.py $music_root_lossless --oggfolder $root_ogg --logfolder /var/log`<br/>
`chmod 777 $music_root_mp3/* -R -f`<br/>
`chmod 777 $music_root_ogg/* -R -f`<br/>
* [install-rp.sh] create entries in /etc/crontab => install-rp.sh<br/>
`20 *    * * *   root    transcode  # Execute every hour`<br/>
`52 6    1 * *   root    rm /var/log/transcoder.log # Remove log every month`<br/>

# Discussion
* use .json or .sh as the settings file
  * json is the standard for settings, bu might be more difficult to manipulate in bash 
  * [Solutions](https://stackoverflow.com/questions/1955505/parsing-json-with-unix-tools)


