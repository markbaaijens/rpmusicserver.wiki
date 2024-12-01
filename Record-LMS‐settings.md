`sudo kill-docker`  
`sudo rm -rf /media/usbdata/user/music/*`  
`sudo rm -rf /media/usbdata/rpms/config/docker/lms/*`  
`sudo start-docker`  

Static settings LMS:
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

TODO:
- activate Artist-information
- de-activate not useful plugins

rm -rf ~/source/rpmusicserver/files/config/lms/*
copy all files 
- in /media/usbdata/rpms/config/docker/lms
- to ~/source/rpmusicserver/files/config/lms
commit to git

Custom settings LMS (based on Material Skin):
- Settings, Server, Basic settings, Language: Nederlands
- Settings, Server, Rescan Music Library:
  - Rescan Timer: on
  - Set Rescan Time: 04:00 AM
  - Rescan Type: Clear library and rescan everything