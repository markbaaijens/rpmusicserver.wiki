#!/bin/bash

export LC_ALL=C  # Set localisation to English, needed for correct sorting, so '/' is not ignored  

source_folder="/run/user/1000/gvfs/smb-share:server=rpms.local,share=muziek/flac"

if [ ! -d "$source_folder" ]; then
    echo "Sourcefolder '$source_folder' does not exist."
    exit
fi

check_all="0"
if [ "$1" = "all" ]; then
    check_all="1"
fi

echo $source_folder

IFS=$'\n'; set -f  # Work-a-round for spaces in file- or folder-names
for folder in $(find "$source_folder" -mindepth 1 -maxdepth 3 -type d -printf '%p\n' | sort -k1); do
    echo "$folder"
        
    rm -f $folder/dr14.txt  # Remove result from previous dr-meter, to prevent duplicates
    
    if [ $(find "$folder" -maxdepth 1 -type f -name 'dr*.txt' | wc -l) -eq 0 ] || [ "$check_all" = "1" ] ; then
        if [ $(find "$folder" -maxdepth 1 -type f -name '*.flac' | wc -l) -gt 0 ]; then
            rm -f $folder/dr14*.txt        
            dr14meter "$folder"
        fi
    fi
done
unset LC_ALL  # Reset console output to default language 

exit
