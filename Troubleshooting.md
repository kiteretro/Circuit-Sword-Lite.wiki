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

1. Plug in a USB keyboard
2. Press `F4` (to quit emulationstation)
3. Run the command `sudo cp /var/log/messages /boot/messages.txt`
4. Power off
5. Put SD in PC, and upload the `messages.txt` file you see there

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
This section contains everything to do with USB devices (e.g. the USB HUB, Arduino, USB Audio, External USB, etc).

# Software Troubleshooting
This section contains everything to do with the software (e.g. retropie) and maybe some general advice on where to look for help.