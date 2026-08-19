- mkdir /media/usbdata/music/flac
  - place Audiohile Dreams-albums in the folder
- transcoder, settings 
  - from flac 
  - to transcoded-ogg
- configure Playlist-folder in LMS (https://github.com/markbaaijens/rpmusicserver/issues/187)
  - go to LMS, Settings, Server, Playlistfolder and enter /playlist 
- connect hub to the SyncThing RPMS-network
  - on the new device, change hostname
    - `sudo nano /etc/hostname` => rpms2
    - `sudo nano /etc/hosts` => rpms2
    - `sudo reboot`
  - on the new device, change name of the device in Syncthing
    - Synching, Settings, Name: rpms-xyz
  - on the new device, copy ID of that device
    - Syncthing, Actions, Display ID, Copy
  - add the new device to Syncthing, rpms-mark
    - Syncthing, External devices, Add
    - Device-ID: paste the device-ID
    - Name: rpms-xyz
    - on the new device: confirm the popup
  - on the new device, create folder `hub` in `smb://rpms4/muziek`
  - sync hub
    - on syncthing rpms-mark
      - select folder `music-hub`
      - Modify, Share
      - add rpms-xyz
    - on the new device: 
      - confirm the popup for adding the folder
      - Location: `/data/music/hub`
  - on the new device, change hostname to `rpms`
   
    





