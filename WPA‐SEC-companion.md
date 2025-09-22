# WPA-SEC companion
WPA-SEC companion allows you to automatically (on lite version of firmware) or manually send and receive handshake files from WPA_SEC 
[Check the website here](https://wpa-sec.stanev.org/)

## How to use it:
> In normal compilations:
> * Go into WPA-SEC Companion -> setup API Key
> * Use preffered method to type in you API key. If you don't have one, you can always get it [here](https://wpa-sec.stanev.org/?get_key)
> * Now, when you done your capture session, you can sync with server and check uploads for cracked results in WPA-SEC companion menu.

***

> In lite compilations:
> * Plug sd card from your device into pc and open `m5gotchi.conf` file
> * fill the `wpa_sec_api_key` with your api key and `lite_mode_wpa_sec_sync_on_startup` to sync all your handshakes an launch
> * if you want to see if any network got cracked, check `cracked.json` and if it exists, passwords in plain text from cracked networks will be stored there.
> * DO NOT touch `uploaded.json` as it is required for seamless experience.