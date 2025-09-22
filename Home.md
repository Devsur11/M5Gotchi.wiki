# Welcome to the M5Gotchi wiki!

Here I'll provide to you necessary information to get you started using M5Gotchi.

## Basic knowledge
### How the M5Gotchi auto mode work?
In simplest way possible:
* scans networks nearby you
* picks one as target
* searches for any client visible to it
* disconnects this client from network and immediately enables sniffer to capture handshake
* client tries to connect to network, letting us capture his handshake
* (*_*) Got new handshake!
* repeat from step 1

### What are the limitations?
* Only works on 2.5ghz - esp32s3 does not allow 5ghz and 6ghz bands
* Scanning is limited to antenna range, witch can significantly impact effectiveness  

### What files/folders are required for M5Gotchi to work properly?
* `m5gotchi.conf` - main config file
* `personality.conf` - personality of M5Gotchi in auto mode
* `temp` folder - will be created if needed, do not touch any of files in it
* `uploaded.json` - WPA-SEC Companion file, handles preventing files to be send more than one time and wasting traffic
* `cracked.json` - WPA-SEC Companion file, needed for saving results from servers
* `moods` folder - handles custom faces
* `handshake` folder - stores handshakes
* `log.txt` - logger
You should not delete these files to ensure that M5Gotchi will work.

### Mood/activity system
Moods on home screen are not random - their appearance depend on your activity with the device. Here is what that means: if you are using you M5Gotchi a lot, it gets excited more and more but if you leave it alone to sit in you pocket it starts being sad, lonely and finally it takes a nap.

### What can and can't be customized?
You can customize the following elements of M5Gotchi:
* Name - via settings or config file
* Theme - via settings or config file
* Keyboard sound - via settings or config file
* Faces - this will be explained later
* Behavior in auto mode - this will be explained too
* in manual mode: beacon spam list
* Where you want logs to be stored - via settings or config file
* and more that is too niche to talk about here - so just explore menus.

What you can't customize:
* Phrases used by M5Gotchi - maybe in future
* home screen look - maybe with js plugins in future?
* sound (like custom tones) - this is not planned

## Known bugs
These are known bugs that don't even try to report - issue will be closed without any message from dev:
* using GO button sometimes may be laggy - this is caused by delays during auto mode operation
* ESC button in menu sometimes needs to be pressed more than 1 time to work - idk why?
* In some scenarios syncing with WPA_SEC after connecting to wifi can cause crashes - idk why?
* Github or any method of self-update will not work when using with launcher - not fixable.