_Click_ ⯈ _to expand_

## How do I force the Circuit Sword Lite to shut down?
Turn the power switch "OFF" then press the "mode" button

## How do I install Circuit Sword Lite Software updates?
1. Enable SSH and check that the Circuit Sword Lite is connected to Wi-Fi then log in to the Raspberry Pi Zero using SSH
2. Run the command `cd Circuit-Sword-Lite` then run the command `sudo ./update.sh`

## How do I connect to Wi-Fi without typing out a password?
Insert your Circuit Sword Lite SD card into a PC then create a file called `wpa_supplicant.conf` using “Notepad++” that contains the text below (insert your own country, ssid and psk)
```
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="My Network Name"
    psk="mypassword"
    key_mgmt=WPA-PSK
}
```

## How do I hide the battery icon?
1. Enable SSH and check that the Circuit Sword Lite is connected to Wi-Fi then log in to the Raspberry Pi Zero using SSH
2. Open the file `/lib/systemd/system/cs-hud.service` by running the command `sudo nano /lib/systemd/system/cs-hud.service` then change

```ExecStart=/home/pi/Circuit-Sword-Lite/cs-hud/cs-hud```

to

```ExecStart=/home/pi/Circuit-Sword-Lite/cs-hud/cs-hud -s```

3. Press `CTRL` and `X` then press `ENTER` to save
4. Run the command `sudo reboot`

## How do I enable the USB port?
<details>
<summary>Turn on the switch labelled below (NOTE: ENABLING THE USB PORT WILL DISABLE SOUND)
</summary>
<br />
[[images/CSL/FAQ_USBEXT.jpg]]
<br />
</details>

## How do I add more status LEDs?
<details>
<summary>Use the solder pads labelled below (circuit diagram provided)
</summary>
<br />
[[images/CSL/FAQ_LEDs.jpg]]
<br />
</details>

## Can’t find the answer you’re looking for?
Check out the [support forum](https://www.sudomod.com/forum/viewforum.php?f=51) or e-mail kite@kiteretro.com