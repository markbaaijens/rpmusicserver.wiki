Raspberry Pi Music Server, or in short: RPMS is built around a Raspberry Pi and [Lyrion Media Server or LMS](https://lyrion.org/), also known as Slimserver or Squeezebox, and serves as a streaming- and file-server. With RPMS, you can easily transform a Pi into a streaming/LMS server.

Installation is done with 3 scripts, without the need of a screen or keyboard to attach to the Pi. For this installation, only very limited technical knowledge is needed, after installation there is no configuration required, the installation takes about fifteen minutes. After installation, boot the Pi, connect a (Squeezebox) player and you can get started right away!

Note. Apart from the server, you also need a client or player which is a separate piece of hardware; this player must be connected to your audioset. For a player, you can choose the good old Logitech-hardware (known as Squeezebox), you can transform any PC or desktop into a player by loading `squeezelite`, or you can build a player, based a second Pi yourself.

# Who is RPMS intended for?
The target group for RPMS is anyone who would like to stream their local music collection with a certain level of audiophile aspiration, already in possession of a (good sounding) audioset, but does not have the knowledge or energy to be able to set up a server for LMS (anyone who have tried this in the past knows how difficult that can be...). Often, that person has already an affinity with LMS because of the possession of Squeezebox-equipment from the past.

For the one with a low audiophile bar or music interest, RPMS is less suitable, b/c of the hassle to acquire and maintain a local collection. That person is better off streaming from a service like Spotify or Tidal to a Bluetooth-speaker.

# What's in RPMS?
An overview of what RPMS currently has in it and can do:

* streaming server, provided by LMS: to stream music to a Squeezebox player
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