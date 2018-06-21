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

The first thing we should do is check that the board is safe and powers up without issue. We can do this using ONLY the Circuit Sword Lite main PCB and a USB micro cable. DO NOT put the Pi in yet, or battery, or connect anything else up to it.

1. Plug in the USB micro cable to the board and into a Computer/USB/etc
2. The 'PG' RED LED should be lit (to the right of the battery connector)
3. Press and hold the 'power button' which is located to the RIGHT of the battery connector

A lot of LEDs should come on at this point. As soon as you release the button it should all power off again. (TODO: Picture of LEDs and their meanings)

4. Unplug USB cable, and plug in battery
5. Plug in USB cable
6. The PG and CHRG LEDs should be lit (CHRG may only light for a few minutes if the battery is full)

## 2. Soldering the Pi USB pads

The Circuit Sword Lite uses the Pi's USB port to connect to an internal USB sound chip (already on the Circuit Sword Lite). It also uses this USB port to go to the external facing full sized USB port (e.g. for USB keyboard or memory stick connections). In order to do this, we must solder a small wire from the Pi's test pads to a small 3pin connector, to allow easy connection to the Circuit Sword Lite.

This is best done BEFORE soldering the GPIO. The steps are as follows:

1. Cut the 3pin cable to length, so that you have approximately 40-60mm of cable.
2. Strip the ends
3. Tin the ends
4. Tin the two USB pads with a SMALL amount of solder. Note that these pads are very small and close together, and are very easy to accidentally bridge together. If you do accidentally cause a solder bridge, simply add more fresh solder and 'wipe' it off using the side of the soldering iron in a swift but gentle motion.
5. Tin a ground pad
6. Solder the USB pads and wires
7. Solder the ground pad and wire
8. Boot the Pi with a known working piece of software (e.g. the STOCK retropie) and plug in a USB keyboard to the Pi micro USB and check it still works. If it does not, you have a short and need to re-do the work. Repeat so that you can still use the on board micro USB port for devices.

_Finished USB connector_
[[images/CSL/CSL_USB_1.jpg]]

## 3. Soldering the Pi GPIO pins

The Circuit Sword Lite requires that the Raspberry Pi Zero or Zero W be soldered onto the board using it's GPIO pins. The Pi must be soldered upside down, so that when complete you are able to see the bottom side of the Pi.

The easiest way to complete this is to follow the steps below:

1. Using the included GPIO headers, break them into two rows of 20 pins (they are shipped as one long row of 40 pins)
2. With the Pi correct way up (so that you can see the USB/HDMI/SD/CPU/etc) place the GPIO headers in with the LONGER SIDE pins going into the holes. The effect we are going for is that the GPIO pins sticking UP from the CPU side of the Pi are as short as possible, so we do this by putting the LONGER side through the holes. Do this with only ONE row first, then repeat for the second.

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

Solder the end SINGLE pin first (so only one GPIO at each end), and double checking that it is level. If it is not, you can melt the solder and adjust slightly. Then proceed to solder the rest of the GPIO pins. The result must look neat like the following image:

_Nicely soldered and small pins_
[[images/CSL/CSL_GPIO_4.jpg]]

7. The end result should look like the following:

_View of top GPIO pins_
[[images/CSL/CSL_GPIO_1.jpg]]

_View of top GPIO pins_
[[images/CSL/CSL_GPIO_2.jpg]]

8. Apply kapton tape to these exposed pins (to prevent shorts to the LCD side)

9. Connect up the LCD

10. Flash the SD card image (TODO: add link to software) and insert SD card and power on

11. At this point, it should boot! Run the tester mode (TODO: link here) to check everything is configured correctly.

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