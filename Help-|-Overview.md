# What is Raspberry Pi Music Server?

Raspberry Pi Music Server, or in short: RPMS is built around a Raspberry Pi and [Lyrion Media Server (LMS)](https://lyrion.org/), also known as Slimserver or Logitech / Squeezebox. It serves as a all-in-one / plug-and-play solution (streamer, filesharing, player), for playing music from local files, or from online streaming services like Spotify, Tidal, etc.

Installation, configuration and operation of RPMS is quick and easy, the hardware is low-cost (most of the costs are in de disks) and very compact, the audio-quality and functionality rivals most commercial, (very) expensive streamers. It is install-and-forget b/c updates for LMS and the core-system are done fully automatic in the background (with use of docker-technology), so you have always the latest-and-greatest. 

If you look for a streamer, for local and online streaming, look no further than RPMS!

# Get started

You need:
1. A Pi with RPMS installed
2. Audioset with an analog or USB-input
3. Phone, tablet or laptop for controlling LMS/RPMS, by an app or browser (see Controllers below)

Start streaming: 
* connect the RPMS-server with a cable into your network
* connect the device to your audioset, either by the headphones-jack or USB
* install a LMS-app: Lyrion (on Android) or LyrPlay (on iOS)
  * find the server-address (auto-discovery)
* configure the (builtin) LocalPlayer by the RPMS web-interface
* discover the Music-fileshare on your desktop and copy some music-files to that share
* choose and configure a controller (phone, tablet, laptop)

... and start enjoying your music!

# LMS is for local and online streaming
The origins of LMS (pre-2000) predates online streaming like Spotify or Tidal, so it is originally based on local streaming which plays files which are stored on the server itself. 

> But LMS is going with the flow, so besides local streaming you can now also stream online, from Spotify, Tidal, Qobus, etc. with a few extra plugins. The advantage of online streaming through LMS is that you do not need a different app for controlling the specific stream, say Tidal, but in integrates fully into the existing LMS-interface, one interface to rule them all!

The advantage of streaming local files is that you always know to which version you are listening to: the original release, a remaster, etc. b/c you have put the files yourself onto the system. And, LMS or local streaming in general does not need a (live) internet connection, unlike online streaming!

With online-streaming, there are several problems:
* the streaming company presents you one version, while often not telling which version it actually is
* the material may be changed over time (replaced by a remaster for example), again often without telling you
* the stream may be tinkered with by adding filters, compression, etc.; horrific for audiophiles...
* the streaming-company may delete an album or a complete artist from the catalog; in that case, you obviously cannot listen anymore to the preferred music; this problem is impossible with local streaming, the music is yours, is locally stored and stays on your own system... 
* obviously, if the internet connection goes down, online streaming stops playing; with local streaming, your playing keeps playing...

The obvious disadvantage of local streaming is that you have to fill your local collection with files, preferably lossless (flac). The first source is ripping your CD-collection, this is a tedious process which costs a lot of time. But: it is a one time job, so once the CD's are ripped into files, you are done. 

Another source is to interchange files between peers, mostly other users of RPMS, thereby becoming a social aspect. To make this process easier, RPMS has several tools like collection-report (for providing peers with information about your collection). And a builtin sync-mechanism so you can interchange files fast, freely and directly, peer-to-peer.

## Players
LMS is just a streaming-server and needs a player (also known as endpoint) which connect to your audioset. Luckily RPMS contains a LocalPlayer to transform RPMS into an all-in-one solution. But RPMS is far more flexible in the player-usage:

* ****LocalPlayer from RPMS****
  * RPMS has a LocalPlayer built-in, which can be configured to connect directly to your audioset by means of the mini-jack audio-output. For higher quality, you can use USB to connect to a (high-quality) DAC, or by using a USB to coax/toslink-converter to make a connection to your (high-end) DAC.
* ****Squeezebox-hardware****
  * You can also use a separate player by using Logitech / Squeeezebox-hardware, they integrate seamlessly into the RPMS-infrastructure. If you choose the good old Logitech-hardware, although discontinued, you can still buy them second hand. See [here](https://lyrion.org/players-and-controllers) for an overview of Logitech Players.
* ****Dedicated audio-hardware****
  * As Squeezebox-hardware is aging, new dedicated players for LMS arise which are a drop-in replacement for the classic Logitech-players like the Logitech Duet or Radio. Some examples: WiiM audio-player (several models) or the Polyvection DAC32. Without fiddling, just buy such a player and connect it with ease to the LMS-server.
* ****Common compter hardware (DIY)****
  * You can transform any PC, laptop, or desktop into a player by loading `squeezelite`. Or you can build a dedicated player, based on another Pi and install `piCorePlayer` onto that, a device like that can be called a piPlayer or piDAC, depending on the outputs, digital or analog. Both are drop-in replacements for Logitech-players. 

# For who is RPMS intended?
RPMS can serve many audiences, from audio enthusiasts to casual listeners. 

## Audio enthusiasts

For most, RPMS is for the audio enthusiast who would like to stream their local music collection, who is already in the possession of a (good sounding) audioset, but does not have the skill or energy to be able or willing to set up a streaming-server like LMS. 

RPMS can serve as a (low cost) stand-in replacement of most (expensive) commercial streamer-hardware and rival it's quality level, providing an external DAC is used. RPMS can level up to the functionality of those streamers b/c it can do offline *and* online streaming, connecting to all the popular streaming-services like Spotify, Tidal, Qobus, etc. Advantage of RPMS vs commercial (online) streamers, besides the price is that for RPMS (LMS), you only have one interface, so you do not need an app for every streaming-service.

Anyone who have tried to install LMS in the past knows how difficult that can be, the goal for RPMS is to simplify this daunting task. And often, that person has a affinity with LMS because of the possession of Squeezebox-equipment: LMS has a long history from the late 90-ties, you can still by Squeezebox-hardware second hand...

## Casual listeners

For the one with a low audiophile bar or music interest, who listens occasionally to a streaming-service, say Spotify, over a more moderate audioset or even a Bluetooth-speaker, RPMS can also be interesting. That is b/c RPMS can serve as a one-stop shopping device for listening to music: just hookup the RPMS-device to any speaker with it's LocalPlayer (plug-and-play), configure LMS for Spotify and you can start listening to your music right away, you only need the RPMS-server itself and nothing else. Of course, you can later add some local files to stream offline, further enhance your musical experience...

## Controllers for LMS / RPMS
RPMS does not have an hardware-interface (keyboard/mouse/display) for controlling LMS or RPMS, so you will need a separate device for that. On that device, you can use a specific app, or just use a browser.

### LMS
You can use:
* on iOS: Lyrplay-app (free / auto-detect)
* on Android: Lyrion-app (free / auto-detect / auto-connect)
* on the Linux-laptop: Melodion (free / auto-detect / auto-connect)
* on all devices: you can use any browser by pointing to http://rpms:9000

These are just examples, based on personal preference. See [here](https://lyrion.org/extensions/applications/) for a complete overview of LMS-controllers.

### RPMS
* point your browser to http://rpms:9000

# What's in RPMS?
An overview of what RPMS currently has in it and can do:

* ****Easy to install****
  * executing 3 scripts is all it takes, it is almost zero-conf (for now you'll need a Linux-PC, but we are working on it)
* ****Easy to use****
  * RPMS is designed with the user in mind, technical details are almost all hidden
* ****Streaming-server****
  * provided by Lyrion Music Server (LMS), to stream music to a Squeezebox player
* ****LocalPlayer****
  * by using the built-in player, there is no need for an extra, external player; however, if you wish you can use Squeezebox-players, or create your own (high-end) players, for example with another Raspberry Pi
* ****File-server****
  * like a NAS, it makes disk space accessible in your local network
* ****Web-interface****
  * to view and control all aspects of RPMS
* ****Collection-report****
  * for sharing info about your collection with others
* ****Server backup****
  * all data is always mirrored to a second disk, if one fails, you can easily swap disks; equipped with so-called [disaster-recovery](https://github.com/markbaaijens/rpmusicserver#disaster-recovery) so that you are up-and-running again in minutes after a disk crash; without data loss and without having to re-configure anything
* ****Syncing****
  * with [Synthing](https://syncthing.net/), to sync files, server-to-server or server-to-desktop back and forth, for example for sharing music files, backup your local data or copying transcoded files to your phone
* ****Automatic function update (LMS and SyncThing)****
  * you always have the latest-and-greatest versions for LMS and Syncthing, automatically, brought to you by using docker-technology
* ****Transcoder****
  * to [transform](./Help-|-Transcoder) files from flac to ogg or mp3 to save space; you can then copy them (by using the builtin SyncThing) to other devices such as your phone or laptop to listen to them offline
* ****System update****
  * literally via one push of a button you can bring RPMS to the latest version
* ****Flac health-check****
  * do a health-check on your music-files: find corrupt files and repair them
* ****API****
  * so you can let other clients such as an app on your phone, script or desktop talk with RPMS

# Why not use piCorePlayer for LMS?
It is noted that `piCorePlayer` is fantastic software, it indeed forms the basis for players based on a Pi. 

You can also use `piCorePlayer` to setup a LMS and Samba server, so why not do that? In my experience, you need far more technical knowledge for installation / configuration than with RPMS; for the target group of RPMS, the interested music lover, that technical approach goes just a little too far. 

RPMS on the other hand emphasizes simplicity. And as a bonus, RPMS has some functions over `piCorePlayer` like a transcoder of flac-scan which have much value to an end-user.

[Top](./Help)