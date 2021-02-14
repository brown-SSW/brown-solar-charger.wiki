goals:
* receive data from mqtt
* save data into a database
* create and publicly serve .json file of data


Raspberry Pi OS Lite on pi 4B
add ssh file to boot
add wpa_supplicant.conf to boot
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US

network={
 ssid="chicken"
 psk="bawkbawk"
}

```
