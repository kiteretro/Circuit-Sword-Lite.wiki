# WiFi Troubleshooting

## Connect using the wpa_supplicant.conf file
Due to keyboard and locale settings, it may be easier to create a text file with the wifi details in and load those in the wifi connection menu.

Insert SD into a PC, and create a file called `wpa_supplicant.conf` (warning, use Notepad++ or similar, normal notepad will not do, and may end up with a `.txt` extension, it must end in `.conf`) with the following contents:

```
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1

network={
    ssid="My Cool Network"
    psk="my9a$$w0rd"
    key_mgmt=WPA-PSK
}
```

## Collecting the log file
For most debug related to crashes, the /var/log/messages file is useful. This can be collected by doing:

1. Change the little switch on the back to "EXT-USB-EN" to ON in order to enable the full sized USB port
2. Plug in a USB keyboard
3. Press `F4` (to quit emulationstation)
4. Run the command `sudo cp /var/log/messages /boot/messages.txt`
5. Power off
6. Put SD in PC, and upload the `messages.txt` file you see there

# LCD Troubleshooting
This section contains everything to do with the LCD.

## Banding on display
Inspect LCD ribbon cable connector for bridges, they are very difficult to spot:
[LCD Banding fix](https://youtu.be/HbeHoqdrTOg)

# Button Troubleshooting
## Mode button is always pressed
Put kapton tape on the USB C connector and the mode button pins, as they may come in to contact. Alternatively use snips/file to make the mode button legs flush with PCB.

# Power Troubleshooting
This section contains everything to do with main power (e.g. won't turn ON).

# USB Troubleshooting
## My external USB port doesn't work
The external USB port is enabled by moving the switch "EXT-USB-EN" to ON (see [here](https://github.com/kiteretro/Circuit-Sword-Lite/wiki/Configuration-Switch-Usage) for details). The reason is that there is only 1x USB port on the Pi and the switch toggles it between the USB AUDIO chip, and the EXTERNAL USB port, meaning you can only choose one. By moving the switch, you will not get any audio until you move it back to the OFF position.

# Software Troubleshooting
This section contains everything to do with the software (e.g. retropie) and maybe some general advice on where to look for help.