# Personality:
Personality changes the way in whitch M5Gotchi running auto mode react and behaves. Here I'll quickly go through each one (with explanation, if its name its not self-explanatory):
* nap_time - changes nap time between attacks
* delay_after_wifi_scan
* delay_after_no_networks_found
* delay_after_attack_fail - delay after failing to capture handshake
* delay_after_successful_attack
* deauth_packets_sent
* delay_after_deauth - delay before listening for EAPOL packets
* delay_after_picking_target
* delay_before_switching_target
* delay_after_client_found - delay before deauthing detected client of attacked ap
* sound_on_events - sound when captured handshake
* deauth_on
* handshake_wait_time - how long to wait for valid eapol capture
* add_to_whitelist_on_success - (on handshake capture success)
* add_to_whitelist_on_fail
* activate_sniffer_on_deauth - normally EAPOL sniffer is activated after deauth to prevent crashes, this allows EAPOL sniffer to work during deauth attack
* client_sniffing_time - time for at least 1 client to be discovered by device
* deauth_packet_delay - delay between individual deauth packets
* delay_after_no_clients_found - the same as client_sniffing_time

Personality data is being saved on `personality.json` file on sd card root. Here is an example of mine:
```
{
  "nap_time": 10000,
  "delay_after_wifi_scan": 100,
  "delay_after_no_networks_found": 3000,
  "delay_after_successful_attack": 5000,
  "deauth_packets_sent": 80,
  "delay_after_deauth": 150,
  "delay_after_picking_target": 500,
  "delay_before_switching_target": 3000,
  "delay_after_client_found": 10000,
  "sound_on_events": true,
  "deauth_on": true,
  "handshake_wait_time": 10000,
  "add_to_whitelist_on_success": true,
  "add_to_whitelist_on_fail": false,
  "activate_sniffer_on_deauth": false,
  "client_sniffing_time": 15000,
  "deauth_packet_delay": 150,
  "delay_after_no_clients_found": 0,
  "delay_after_attack_fail": 2000,
  "client_discovery_timeout": 10000
}
```

If you're on lite mode compilations, use your favorite text editor to change values, in normal compilations it is recommended to use device menu to edit it.
Only edit these values if you know what you're doing - don't expect me to tell you anything.
If you break something, you'll need to factory reset your M5Gotchi using settings, or set values like in my example.  