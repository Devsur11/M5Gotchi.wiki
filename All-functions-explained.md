# Manual mode
* Turn on/off - 
controls wifi status
* select network - 
allows user to select network for further testing
* Clone & Details - 
displays details about wifi and allows to clone it's SSID to use with evil portal
* Access point -> Phishing form - 
Simple fake google login page
* Access point -> Beacon spam - 
spams fake ssid's, from pre-defined list or from user-made one
* Access point -> AP mode - 
Turns device into an router
* Deauth - 
Searches for clients in selected wifi, then deauths it
* Sniffing -> Mac sniffing - 
Sniff for mac addresses on selected channel
* Sniffing -> EAPOL sniffing - 
Sniff for EAPOL packets on selected channel
# Auto mode
* Turn on
* Turn off
* Whitelist - 
Edit networks that M5Gotchi will not attack. Input here only name of the network. You need to reboot for changes to take effect.
* Handshakes - 
Preview all handshakes stored on sd card
* Personality - 
Explained in different page
# WPA-SEC companion
Explained in another page
# Settings
* Pwnagotchi on boot - auto mode enable on boot
* Change hostname - change displayed name
* Theme - Pick black theme, white theme or create you own using RGB color palette
* Skip EAPOL Check - skip integrity check before saving handshake - may lead to uncrakeble/corrupted files
* Display brightness
* Sound - disables sound system-wide
* Connect to wifi
* GO button function - chose if GO button dims the screen, or changes pwnagotchi mode 
* Log to SD - enables/disables logging to `log.txt` file on sd card
* Update system
* Factory reset - deletes all config files. Does not delete `handshake` folder
* About
* Power off - puts esp32 into deep sleep mode
* Reboot
