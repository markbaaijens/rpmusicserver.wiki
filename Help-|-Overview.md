Raspberry Pi Music Server, or in short: RPMS is built around a Raspberry Pi and Logitech Media Server (LMS), also known as Slimserver or Squeezebox, and serves as a streaming and file server. With RPMS, you can easily transform a Pi into a streaming/LMS server.

Installation is done with 3 scripts, without a screen or keyboard. For this only very limited technical knowledge is needed, after installation no configuration is required, the installation takes about fifteen minutes. After installation the Pi boots, connect a Squeezebox player and you can get started right away!

# Who is RPMS intended for?
The target group for RPMS is anyone who would like to stream their local music collection or online via Spotify or Tidal with a certain potential audiophile aspiration, but does not have the right knowledge or energy to be able to set up a server like LMS. Often that person already has an affinity with LMS because of the possession of Squeezebox equipment as a player/endpoint.

For the one where the audiophile bar is low, RPMS is less suitable when streaming a local collection given the many necessary file actions such as CD ripping to feed RPMS; the person is better off streaming from Spotfy or Tidal (via RPMS). Or with a product like Sonos/Spotify or a Bluetooth speaker (of reasonable quality).

# What's in RPMS?
An overview of what RPMS currently has in it and can:

* streaming server/LMS: to stream music to a Squeezebox player
* file server/NAS: which makes disk space available in your local network
* a web interface: to view and operate all aspects of rpms
* collection-export to a file: for sharing your collection with others
* an integrated backup: with so-called [disaster-recovery](https://github.com/markbaaijens/rpmusicserver#disaster-recovery) so that you are up-and-running again in minutes after a disk crash; without data loss and without having to re-configure anything
* integrated sync-server called [Synthing](https://syncthing.net/): to sync files, server-to-server or server-to-desktop back and forth, for example for sharing music files, backup your local data or copying transcoded files to your phone
* automatic update of the main functions of RPMS, i.e. LMS and SyncThing: you always have the latest-and-greatest versions, automatically
* a [Transcoder](https://github.com/markbaaijens/transcoder): to transcode files from flac to ogg or mp3
* an integrated update: literally via one push of a button you can bring RPMS to the latest version
* a REST-API: with which you can let other clients such as an app on your phone or desktop communicate with RPMS

# What's left in RPMS?
[In the pile](https://github.com/markbaaijens/rpmusicserver/milestones?direction=asc&sort=title&state=open) are still integration of a tool to measure compression (dr14_tmeter, loudness-wars), integration with a tool to detect fake-flacs, push notifications to Telegram, an app for your phone and a provision to unlock the backup via Samba and much more. We realize this with about 4 developers who are engaged in this project.

# RPMS is not a player/end-point!
For clarity... RPMS only takes care of the de server side of the streaming. For the client (also called player or end-point), I have for myself the [piDAC](https://zelfbouwaudio.nl/forum/viewtopic.php?t=30388) conceived, based on piCorePlayer/Squeezelite. This is done from the philosophy of strict separation of responsibilities, the client wants to keep you as clean and light as possible to prevent pollution. But of course you can also connect your old familiar Squeezebox hardware. Or your own piDAC-like solution, can all.....

# Why not take piCorePlayer as a basis for Samba/LMS?
piCorePlayer is fantastic software, not for nothing it forms the basis for my piDAC. You can also use piCorePlayer to rig an LMS and Samba server, so why not do that? In my experience, you need more technical knowledge than is the case with RPMS; for the target group of RPMS, the interested layman, that technical approach goes just a little too far. Moreover, the possib