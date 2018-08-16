# Overview
This small guide will walk you through the basic steps of how the electronics work for the Circuit Sword Lite. The actual plastic hardware case used is pretty much open ended and entirely up to you, but there are guides on the right hand menu that will help in those areas. This section is specifically about the board and electronics.

_The main board_
[[images/CSL/CSL_MAIN_FRONT.jpg]]

# BATTERY POLARITY WARNING
The battery connector polarity is very important as cheap cables often have the incorrect pinout. BEFORE plugging in a battery, check that the RED cable meets to the "+" of the connector, and the BLACK cable meets to the "-" of the connector. Plugging a cable in with the incorrect polarity will destroy the charging part of the Circuit Sword Lite and this is not covered under the 30 day warranty.

# Tools Needed
The following would be REALLY useful to have, and I would not recommend to continue without them:
* Kapton tape (electrical tape is NOT good enough)
* Double sided sticky tape
* Double sided foam tape
* Screwdrivers/tools
* Digital Multimeter (seriously, they're cheap, I recommend on a budget the ANENG AN8008)
* Soldering iron
* USB micro Cable
* Dremel/rotary tool
* Files, drills, etc
* Sharp knife

# Parts Needed
The following are required to complete the electronics part:
* Raspberry Pi Zero or Zero W
* Micro SD card
* Battery with JST PH connector (double check pinout, needs to be the same as Adafruit)

## Complete Build Parts
* Case + buttons + membranes
* LCD lens/glass

# Electronics Guide
## 1. Basic sanity check

The first thing you should do is check that the board is safe and powers up without issue without anything connected. We can do this using ONLY the Circuit Sword Lite main PCB and a USB micro cable. DO NOT connect the Pi up yet, or battery, or back board, or connect **anything** else up to it.

1. Plug in the USB micro cable to the CS Lite board and the other end into a Computer/USB PSU/etc
2. The 'PG' RED LED should be lit (to the right of the battery connector) which indicates that the input USB power is good
3. Press and hold the 'power button' which is located to the RIGHT of the battery connector

A lot of LEDs should come on at this point. As soon as you release the button it should all power off again. (TODO: Picture of LEDs and their meanings)

4. Unplug USB cable, and plug in battery
5. Plug in USB cable
6. The PG and CHRG LEDs should be lit (CHRG may only light for a few minutes if the battery is full) which indicates that the battery charging chip is working ok. Note that the chip near the battery connector will get quite warm/hot when charging which is normal.
7. Unplug the USB cable so that you only have the battery connected.
8. Press and hold the 'power button' which is located to the RIGHT of the battery connector. Note that the same LEDs (with the exception of the PG LED) will be lit up as in step #3

Providing all the steps above have been carried out carefully and the LEDs have been noted correctly, then your CS Lite passed: USB power input, charging, running from battery, running from USB input.

## 2. Soldering the Pi USB pads

The Circuit Sword Lite uses the Pi's USB port to connect to an internal USB sound chip (already integrated on the Circuit Sword Lite). It also uses this USB port to allow for the external facing full sized USB port to function (e.g. for USB keyboard or memory stick connections). In order to do this, we must solder a small wire from the Pi's test pads to a small 3pin connector (included).

This is best done BEFORE soldering the GPIO. The steps are as follows:

1. Cut the 3pin cable to length, so that you have approximately 40-60mm of cable.
2. Strip the ends
3. Tin the ends
4. Apply a small bit of kapton tape to cover the USB ground pads that are very easy to accidentally solder to
5. Tin the two USB pads with a SMALL amount of solder. Note that these pads are very small and close together, and are very easy to accidentally bridge together. If you do accidentally cause a solder bridge, simply add more fresh solder and 'wipe' it off using the side of the soldering iron in a swift but gentle motion.
6. Tin a ground pad
7. Solder the USB pads and wires
8. Solder the ground pad and wire
9. Boot the Pi WITHOUT connecting the 3pin cable to the CS Lite, with a known working piece of software (e.g. the STOCK retropie) and plug in a USB keyboard to the __Pi micro USB__ and check it still works. If it does not, you have a short and need to re-do the work. Repeat so that you can still use the on board micro USB port for devices. This proves you have no shorts on your soldering and is very likely to work.
10. (Optional) It is possible to fully test your USB port by doing the following:
    1. Change the internal switch to "EXT-USB-EN" (to enable the external USB port)
    2. Plug in the back board with the FPC ribbon
    3. Plug in a USB keyboard to the back board
    4. Plug in the 3pin connector that you just soldered
    5. Plug in a Micro USB to the CS Lite, and another one to the Pi Zero
    6. Hold the 'power button' on, on the CS Lite to enable powering the external USB port
    7. If everything has worked out, the keyboard will function when the Pi has booted. If not, then there is an issue with your 3pin USB connector soldering
11. If you have changed the internal switch "EXT-USB-EN", then put it back to the 'off' position

_Finished USB connector_
[[images/CSL/CSL_USB_1.jpg]]

## 3. Soldering the Pi GPIO pins

The Circuit Sword Lite requires that the Raspberry Pi Zero or Zero W be soldered onto the board using it's GPIO pins. The Pi must be soldered upside down, so that when complete you are able to see the bottom side of the Pi.

The easiest way to complete this is to follow the steps below:

1. Using the included GPIO headers, break them into two rows of 20 pins (they are shipped as one long row of 40 pins)
2. With the Pi correct way up (so that you can see the USB/HDMI/SD/CPU/etc) place the GPIO headers in with the LONGER SIDE pins going into the holes. The effect we are going for is that the GPIO pins sticking UP from the CPU side of the Pi are as short as possible, so we do this by putting the LONGER side through the holes. Do this with only ONE row first, once complete then repeat for the second row.

_Longer side pins into the pi_
(TODO: get a picture here)

3. Solder the end pins, making sure that the pins are pushed in fully
4. Solder the remaining pins
5. Solder the second row of pins with steps 2-4

_All long pins soldered_
(TODO: get a picture here)

6. The Pi can now be placed face side down into the Circuit Sword Lite. Note that the position can vary depending on how you hold it, and the best way is to squeeze where the HDMI connector is, resulting in the Pi being flat, level, and parallel with the main PCB. The following images show the result that we are after:

_Right side view_
[[images/CSL/CSL_GPIO_3.jpg]]

_Left side view_
[[images/CSL/CSL_GPIO_5.jpg]]

Solder the end SINGLE pin first (so only one GPIO at each end), and double checking that it is level. If it is not, you can melt the solder on either end and adjust slightly. Once you are happy with the position, then proceed to solder the rest of the GPIO pins. The result must look neat like the following image:

_Nicely soldered and small pins_
[[images/CSL/CSL_GPIO_4.jpg]]

7. The end result should look like the following:

_View of top GPIO pins_
[[images/CSL/CSL_GPIO_1.jpg]]

_View of top GPIO pins_
[[images/CSL/CSL_GPIO_2.jpg]]

8. The CS Lite uses the 3.3v generated by the Pi itself to power a few things, so before continuing this should be checked. With the Pi now soldered to the board, remove everything that is connected so that you only have the Micro USB cable connected (and no SD in the Pi itself). Hold the 'power on' button and an additional LED will now be on to show that the 3.3v is working correctly.

TODO: image of 3.3v LED

9. Apply kapton tape to the exposed pins on the LCD side (to prevent shorts to the LCD which is mostly metal)

10. Connect up the LCD

11. Flash the latest custom SD card image from the ['releases' tab](https://github.com/kiteretro/Circuit-Sword-Lite/releases) and insert SD card and power on

12. At this point, it should boot! Run the tester mode (TODO: link here) to check everything is configured correctly.

## 4. Soldering the back board

The back board has the volume wheel, full sized USB port, L/R button connections, and the power switch/mode board. It requires soldering of the spacers and soldering the mode button in place.

1. Break out spacers

2. Place one spacer, solder one at a time

3. Place other spacer, solder one at a time

4. Complete!

(TODO: insert image)

## 5. Configuration switches and their usage:

* `EXT-USB-EN` = When on, switches the Pi USB port to be connected to the FULL sized USB port on the back board. When off, the Pi USB port is connected to the internal USB sound chip.
* `VOL-MAX-EN` (labelled as `EXT-SWITCH` on production boards) = Toggles and internal test pad (seen on top right of image) to allow things like LEDs to be wired and then allowed to be turned on/off via switch.
* `BACKLIGHT-1` = Backlight adjustment brightness switch 1 (see table)
* `BACKLIGHT-2` = Backlight adjustment brightness switch 2 (see table)

[[images/CSL/CSL_SWITCHES.jpg]]