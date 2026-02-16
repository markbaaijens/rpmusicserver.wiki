# Backup (remote)
Prepare a local disk
* format as (preferably) `fat32`
* label: `backup`

Connect the local disk to your workstation.

On your (Linux) PC:

    sudo nano /usr/local/bin/backupserver

Copy and paste the following text into the text-editor:

    #!/bin/bash
    sshpass -p rpms rsync --progress --delete -rtv --max-size=4GB --modify-window=2 --exclude Downloads \
	pi@rpms:/media/usbdata/user/* \
	/media/$USER/BACKUP/user
    sync

Note: when the server is not accessible by name, so `ping rpms` does not work, replace the `rpms` part in `pi@rpms:/media/usbdata/user/*` in the actual ip-address, for example `pi@192.168.2.11:/media/usbdata/user/*`

Save changes in the editor with `Ctrl-O` en the exit with `Ctrl-X`

Make the script executable:

    sudo chmod +x /usr/local/bin/backupserver

Execute:

    backupserver

# Check for existence of cover.jpg #transcoder
Find folders (album) which do not contain `cover.jpg`
    
    ssh pi@rpms

And then:

    find /media/usbdata/user/music/flac -type d -exec sh -c 'ls -1 "{}"|egrep -iq "^*\.flac$"' ';' '!' -exec sh -c 'ls "{}"|egrep -q "\cover.jpg$" ' ';' -print

# Check cover-image dimension #transcoder
Within RPMS, the norm for `cover.jpg` is 500 x 500. With this command, you can check your collection for these dimensions.

    ssh pi@rpms
    sudo apt install imagemagic   # If identify (from imagemagic) is not installed

And then:

    find /media/usbdata/user/music/flac -name "cover.jpg" -exec identify -format '%wx%h ' {} \; -exec echo {} \; | grep -v 500x500

