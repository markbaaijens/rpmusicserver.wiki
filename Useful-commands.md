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

