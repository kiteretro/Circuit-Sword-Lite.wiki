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

1. Cut the 3pin cable to length, so that you have approximately 60mm or cable.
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

_Left side view_
[[images/CSL/CSL_GPIO_3.jpg]]

_Right side view)
[[images/CSL/CSL_GPIO_5.jpg]]

_Nicely soldered and small pins_
[[images/CSL/CSL_GPIO_4.jpg]]

_View of top GPIO pins_
[[images/CSL/CSL_GPIO_1.jpg]]

_View of top GPIO pins_
[[images/CSL/CSL_GPIO_2.jpg]]







[[images/CSL/CSL_SWITCHES.jpg]]

