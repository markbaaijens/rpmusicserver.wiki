- mkdir /media/usbdata/music/flac
  - place Audiohile Dreams-albums in the folder
- transcoder, settings 
  - from flac 
  - to transcoded-ogg
- configure Playlist-folder in LMS (https://github.com/markbaaijens/rpmusicserver/issues/187)
  - go to LMS, Settings, Server, Playlistfolder and enter /playlist 
- connect server to the SyncThing RPMS-network
  - from rpms-mark
  - change hostname
    - `sudo nano /etc/hostname` => rpms2
    - `sudo nano /etc/hosts` => rpms2
    - `sudo reboot`
  - change name of the new device in Syncthing
    - Synching, Settings, Name: rpms-xyz
  - copy ID of the new device
    - Syncthing, Actions, Display ID, Copy
  - add the new device to Syncthing, rpms-mark
    - Syncthing, External devices, Add
    - Device-ID: paste the device-ID
    - Name: rpms-xyz
    - on the new device: confirm the popup
  - create folder `hub` in `smb://rpms4/muziek`
  - sync hub
    - syncthing rpms-mark
    - select folder `music-hub`
    - Modify, Share
    - add rpms-xyz
    - on the new device: confirm the popup
      - Location: `/data/music/hub`
   
    





