Raspberry Pi Music Server, or in short: RPMS is built around a Raspberry Pi and [Lyrion Media Server (LMS)](https://lyrion.org/), also known as Slimserver or Logitech / Squeezebox, and serves as a streaming- and file-platform. 

Installation is simply done with 3 scripts, without the need of a screen or keyboard to be attached to the Pi. For this installation, very limited technical knowledge is needed, after installation there is no configuration required, the installation takes only about fifteen minutes. After installation, boot the Pi, connect a (Squeezebox) player which is connected to your audioset and you are good to go!

# What do I need for a complete streaming-system?
1. A Pi with RPMS installed, as the streaming-server
2. Audioset with an analog or digital input, depending on the output of the player

## Players
LMS is just a server and needs a player which connecs to your audioset. Luckely RPMS contains a LocalPlayer to transform RPMS into an all-in-one solution. But RPMS is far more flexible in the player-usage:

1. RPMS has LocalPlayer built-in, wich can be configured to connect directly to your audioset by means of the miniJack audio-output. For higher quality, you can use USB to connect to a (high-quality) DAC, or by using a USB to coax/toslink-converter.

2. You can also use a separate player by using Logitech / Squeeezebox-hardware, they integrate seamlessly into the RPMS-infrastructure. If you choose the good old Logitech-hardware (also known as Squeezebox) which you still can buy second hand.

3. You can transform any PC or desktop into a player by loading `squeezelite`. Or you can build a dedicated player, based on another Pi and install `piCorePlayer` onto that, a device like that can be called a piPlayer or piDAC, depending on the outputs, digital or analog. Both are drop-in replacements for Logitech-players. 

Overview of [Logitech Players](https://lyrion.org/players-and-controllers)

# For who is RPMS intended for?
> The target audience for RPMS is the audiophile enthusiast who would like to stream their local music collection, already in possession of a (good sounding) audioset, but does not have the skill or energy to be able or willing to set up a streaming-server like LMS

Anyone who have tried to install LMS in the past knows how difficult that can be, the goal for RPMS is to simplify this daunting task. And often, that person has a affinity from the past with LMS because of the possession of Squeezebox-equipment from the past: LMS has a long history from the late 90-ties...

For the one with a low audiophile bar or music interest, RPMS is less suitable, b/c of the hassle to acquire and maintain a local collection. That person is better off streaming from a service like Spotify or Tidal to a Bluetooth-speaker.

# What's in RPMS?
An overview of what RPMS currently has in it and can do:

* ****Easy to install**** - executing 3 scripts is all it takes, it is almost zero-conf (for now you'll need a Linux-PC, but we are working on it)
* ****Easy to use**** - RPMS is designed with the user in mind (technical details are almost all hidden)
* ****Streaming-server**** - provided by LMS, to stream music to a Squeezebox player
* ****LocalPlayer**** - by using the built-in player, there is no need for an extra, external player
* ****File-server**** - like a NAS, it makes disk space accessible in your local network
* ****Web-interface**** - to view and control all aspects of RPMS
* ****Collection-export to a file**** - for sharing your collection with others
* ****Integrated backup**** - with so-called [disaster-recovery](https://github.com/markbaaijens/rpmusicserver#disaster-recovery) so that you are up-and-running again in minutes after a disk crash; without data loss and without having to re-configure anything
* ****Integrated sync-server**** - with [Synthing](https://syncthing.net/), to sync files, server-to-server or server-to-desktop back and forth, for example for sharing music files, backup your local data or copying transcoded files to your phone
* ****Automatic update of core functionality (LMS and SyncThing)****-  you always have the latest-and-greatest versions, automatically, brought to you by using docker-technology
* ****Transcoder**** - to [transform](./Help-|-Transcoder) files from flac to ogg or mp3 to save space
* ****Integrated update**** - literally via one push of a button you can bring RPMS to the latest version
* ****Integrated flac-scan**** - search for errors in your music-files and repair them
* ****API**** - so you can let other clients such as an app on your phone, script or desktop talk with RPMS

# Why not use piCorePlayer for LMS?
It is noted that `piCorePlayer` is fantastic software, it indeed forms the basis for players based on a Pi. 

You can also use `piCorePlayer` to setup a LMS and Samba server, so why not do that? In my experience, you need far more technical knowledge for installation / configuration than with RPMS; for the target group of RPMS, the interested music lover, that technical approach goes just a little too far. 

RPMS on the other hand emphasizes simplicity. And as a bonus, RPMS has some functions over `piCorePlayer` like a transcoder of flac-scan which have much value to an end-user.

[Top](./Help)