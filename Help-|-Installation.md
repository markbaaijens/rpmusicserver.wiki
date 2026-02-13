Installing RPMS on your Pi can be done with a few simple steps, described below. But first, you should test your network if local DNS works.

# Steps to install RPMS on your Pi
* Install package(s) on your Linux PC:
  * `sudo apt-get install nmap`
    * enter your (personal) password of your PC  
* Download code:
  * `wget https://github.com/markbaaijens/rpmusicserver/archive/refs/heads/master.zip -O /tmp/rpmusicserver.zip && unzip -d /tmp -o /tmp/rpmusicserver.zip`
* Burn SD-card:
  * insert SD-card into your Linux PC
  * `sudo /tmp/rpmusicserver-master/scripts/burn-image.sh`
    * enter your (personal) password of your PC
  * Select a disk: choose the inserted SD-card
  * Select a type: choose P for Production
  * Select a language: choose your language
  * Do you want to continue burning on [chosen device]: type 'yes'        
* Format USB-drive for data:
  * connect USB-drive to your Linux PC
  * `sudo /tmp/rpmusicserver-master/scripts/format-usbdisk.sh`
    * enter your (personal) password of your PC
  * Select a disk: select the inserted USB-disk
  * Select a format-type: choose D for data-disk
  * Do you want to continue formatting [chosen device] as 'usbbackup': type 'yes'  
* First boot:
  * make sure your Pi is powered off
  * insert SD-card into your Pi
  * connect USB-drive to the Pi
  * connect the Pi to your network with a network cable 
  * power up the Pi
  * check if Pi is running: 
    * `watch nmap rpms`
    * wait until port 22 appears; exit with Ctrl-C
> If the Pi does not appear in the network, checkout [Troubleshooting](https://github.com/markbaaijens/rpmusicserver#troubleshooting), or more specific [Pi/rpms can only reached by ip-address](https://github.com/markbaaijens/rpmusicserver#pirpms-can-only-reached-by-ip-address)
* Installation:
  * `rsync -r /tmp/rpmusicserver-master/* pi@rpms:/tmp/rpmusicserver`
	  * password = raspberry  
  * `ssh pi@rpms "sudo chmod +x /tmp/rpmusicserver/scripts/* && sudo /tmp/rpmusicserver/scripts/install-rp.sh"`
	  * password = raspberry
  * notes:
    * after installation, password of user `pi` is changed to `rpms`
* Test access:
  * watch services to become active:
    * `watch nmap rpms`
    * wait until port 9000 appears; exit with Ctrl-C
  * RPMS (browser): http://rpms
  * LMS (browser): http://rpms:9000
  * Samba (file explorer): 
    * `smb://rpms`
  * Syncthing: http://rpms:8384
  * API: 
    * `curl rpms:5000`
  * SSH: 
    * `ssh pi@rpms`
    * password: rpms
* Engage:
  * copy music files to `smb://rpms/<music folder>`
  * hookup a Squeezebox player to your network
  * install a Android App like [Squeezer](https://play.google.com/store/apps/details?id=uk.org.ngo.squeezer)
  * review and make use of some useful [Custom LMS-settings](https://github.com/markbaaijens/rpmusicserver/wiki/Custom-LMS%E2%80%90settings)
  * enjoy!

[Top](https://github.com/markbaaijens/rpmusicserver#rp-music-server)

# Folder mapping
For several services within RPMS, the container-technology docker is used. Within docker, there is no direct link to the file-system, but this is achieved through a virtual folder which is set during installation. 

Normally, an end-user does not have to know about these virtual folders, but there are a few exceptions primarily around LMS and SyncThing, these specific cases are documented here. So when working on the inside of the docker-infrastructure, either LMS or SyncThing, refer to the virtual folders.

# Mapping of virtual folder to physical folders
* LMS: 
  * virtual docker-folder: `/music`
  * maps to physical folder: `/media/usbdata/user/music`
  * can be reached by Samba: `smb://rpms/[music]`
* SyncThing:
  * virtual docker-folder: `/user`
  * maps to physical folder: `/media/usbdata/user`
  * can be reached by Samba: -

Note. SyncThing maps to `/media/usbdata/user`, which is the root of all Samba-shares, `public`and `music`. Thus, you can sync any folder on any share with SyncThing.

## Example
If you want to sync your music-files, with Synthing:
* music-files reside in `/media/usbdata/user/music` 
* you can reach them by the file-share `smb://rpms/[music]`
* then, the docker-folder should be `/user/music`
