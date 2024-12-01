For a good first-time user-experience, some default settings of LMS are changed. These settings are stored in the git-repo and wil be installed (copied) by the install-process so can be picked up by LMS. After the install-process, these settings live their own life, settings a user makes will NOT be overwritten.

In this page, the process of recording the initial LMS-settings is described.

## TODO
- activate Artist-information?
- de-activate not useful plugins?

## Clean LMS config-folder
`sudo kill-docker`  
`sudo rm -rf /media/usbdata/user/music/*`  
`sudo rm -rf /media/usbdata/rpms/config/docker/lms/*`  
`sudo start-docker`  

## Static settings LMS
- Settings, Manage Plugins:
  - activate 'Material Skin' (3rd party)
  - activate 'AutoRescan' (3rd party)
- Settings, Interface, Web Interface: Material Skin
- Settings, Server, Basic settings:
  - Media Library Name: RP Music Server
  - Playlists Folder: /playlist
- Settings, Server, Interface:
  - Show Artist With Album: Enabled
  - Show Year With Album: Enabled

## Move new settings to rpms-repo
- `rm -rf ~/source/rpmusicserver/files/config/lms/*`  
- copy all files 
  - in /media/usbdata/rpms/config/docker/lms
  - to ~/source/rpmusicserver/files/config/lms
- commit to git

## Custom settings LMS (based on Material Skin)
- Language
  - Settings, Server, Basic settings, Language: Nederlands
- Auto-rescan
  - Settings, Server, Rescan Music Library:
    - Rescan Timer: on
    - Set Rescan Time: 04:00 AM
    - Rescan Type: Clear library and rescan everything
  - Notes
    - this will correct any scan-errors b/c the complete collection gets a rescan
    - quirk: all client must be reset by refreshing the page, which is quite annoying
- Music and Artist Information
  - Settings, Server, Manage Plugins
    - activate 'Music and Artist Information'
