# Check cover-image dimension #transcoder
Within rpms, the standard for cover.jpg is 500 x 500. With this command, you can check your collection for these dimensions:  

    ssh pi@rpms
    sudo apt install imagemagic    
    cd [collection-folder]
    find -name "cover.jpg" -exec identify -format '%wx%h ' {} \; -exec echo {} \; | grep -v 500x500

# Check for existence of cover.jpg #transcoder
    find . -type d -exec sh -c 'ls -1 "{}"|egrep -iq "^*\.flac$"' ';' '!' -exec sh -c 'ls -1 "{}"|egrep -iq "^*\cover.(jpg)$" ' ';' -print


