# Overview
This small guide will walk you through the basic steps of how the electronics work for the Circuit Sword Lite. The actual plastic hardware case used is pretty much open ended and entirely up to you, but there are guides on the right hand menu that will help in those areas. This section is specifically about the board and electronics.

# BATTERY POLARITY WARNING
```diff
- PLUGGING THE BATTERY IN THE WRONG WAY ROUND WILL CAUSE THE CHARGER TO BURN OUT
```
The battery connector polarity is very important as cheap cables often have the incorrect pinout. BEFORE plugging in a battery, check that the RED cable meets to the "+" of the connector, and the BLACK cable meets to the "-" of the connector. Plugging a cable in with the incorrect polarity will destroy the charging part of the Circuit Sword Lite and this is not covered under the 30 day warranty.

# Tools Needed
The following would be REALLY useful to have, and I would not recommend to continue without them:
* Kapton tape (electrical tape is NOT good enough)
* Side cutters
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
* Micro USB cable with [8mm long connector](https://www.aliexpress.com/item/8mm-Extra-Long-Micro-USB-Charging-Cable-For-Oukitel-K10000-K3-C8-Blackview-A7-A20-A30/32918770413.html)

## Complete Build Parts
* Case + buttons + membranes
* LCD lens/glass

# Electronics Guide
## 1. Basic sanity check

The first thing you should do is check that the board is safe and powers up without issue without anything connected. We can do this using ONLY the Circuit Sword Lite main PCB and a USB micro cable. DO NOT connect the Pi up yet, or battery, or back board, or **anything** else up to it yet.

1. Plug in the USB micro cable to the CS Lite board and the other end into a Computer/USB PSU/etc
2. The 'PG' RED LED should be lit (to the right of the battery connector) which indicates that the input USB power is good

_USB only_
[[images/CSL/TEST/P_USB_ONLY.jpg]]

3. Press and hold the 'power button' which is located to the RIGHT of the battery connector

A lot of LEDs should come on at this point. As soon as you release the button it should all power off again.

_USB and power button pressed_
[[images/CSL/TEST/P_USB_ON.jpg]]

4. Unplug USB cable, and plug in battery

_Battery only_
[[images/CSL/TEST/P_BATT_ONLY.jpg]]

5. Plug in USB cable
6. The PG and CHRG LEDs should be lit (CHRG may only light for a few minutes if the battery is full) which indicates that the battery charging chip is working ok. Note that the chip near the battery connector will get quite warm/hot when charging which is normal.

_USB and battery_
[[images/CSL/TEST/P_USB_BATT.jpg]]

7. Unplug the USB cable so that you only have the battery connected.
8. Press and hold the 'power button' which is located to the RIGHT of the battery connector. Note that the same LEDs (with the exception of the PG LED) will be lit up as in step #3

_Battery only and power button pressed_
[[images/CSL/TEST/P_BATT_ON.jpg]]

9. Connect up the LCD to the LCD connector, and using USB and/or battery (any combination), then hold the 'power button' on. The LCD should very briefly flash white and then likely hold this colour or show a dark grey. The important thing we are testing for there is that the backlight comes on. You may need to be in a darkened room to see it. If it is dim, you can use the config switches (seen at the bottom of this page or [here](https://github.com/kiteretro/Circuit-Sword-Lite/wiki/Configuration-Switch-Usage)) the make it brighter.

   With it on, you should leave it running for a few minutes to prove it is stable. Next to the "BL_OK" LED are a few chips and inductors, VERY carefully measure the temperature of these chips. If they are cool then all is well. In very rare cases the backlight can "flicker" rapidly and those chips can be BURNING hot (so be VERY careful when measuring the temperature). If either occur, please contact Kite immediately because the backlight chip is faulty.

Providing all the steps above have been carried out carefully and the LEDs have been noted correctly, then your CS Lite passed: USB power input, charging, running from battery, running from USB input, LCD backlight.

## 2. Soldering the Pi USB pads

The Circuit Sword Lite uses the Pi's USB port to connect to an internal USB sound chip (already integrated on the Circuit Sword Lite). It also uses this USB port to allow for the external facing full sized USB port to function (e.g. for USB keyboard or memory stick connections). In order to do this, we must solder a small wire from the Pi's test pads to a small 3pin connector (included).

This is best done BEFORE soldering the GPIO. The steps are as follows:

1. Cut the 3pin cable to length, so that you have approximately 40-60mm of cable.
2. Strip the ends
3. Tin the ends

_Cut, strip, and tin the wire_
[[images/CSL/BUILD/2_pi_wire_tin.jpg]]

4. Apply a small bit of kapton tape to cover the USB ground pads that are very easy to accidentally solder to
5. Tin the two USB pads with a SMALL amount of solder. Note that these pads are very small and close together, and are very easy to accidentally bridge together. If you do accidentally cause a solder bridge, simply add more fresh solder and 'wipe' it off using the side of the soldering iron in a swift but gentle motion.
6. Tin a ground pad

_Apply kapton tape to the selected areas_
[[images/CSL/BUILD/1_pi_kapton.jpg]]

7. Solder the USB pads and wires
8. Solder the ground pad and wire

_Solder the wires as per the picture_
[[images/CSL/BUILD/3_wire_solder.jpg]]

9. (Optional) Boot the Pi WITHOUT connecting the 3pin cable to the CS Lite, with a known working piece of software (e.g. the STOCK retropie) and plug in a USB keyboard to the __Pi micro USB__ and check it still works. If it does not, you have a short and need to re-do the work. Repeat so that you can still use the on board micro USB port for devices. This proves you have no shorts on your soldering and is very likely to work.

## 3. Soldering the Pi GPIO pins

The Circuit Sword Lite requires that the Raspberry Pi Zero or Zero W be soldered onto the board using it's GPIO pins. The Pi must be soldered upside down, so that when complete you are able to see the bottom side of the Pi.

_NOTE: If you buy the Pi Zero (W) **WITH a header** already soldered and attached, you can skip to step 4. However you should probably snip the pins shorter BEFORE soldering it to the board_

The easiest way to complete this is to follow the steps below:

1. With the Pi correct way up (so that you can see the USB/HDMI/SD/CPU/etc) place the GPIO headers in with the LONGER SIDE pins going into the holes. The effect we are going for is that the GPIO pins sticking UP from the CPU side of the Pi are as short as possible, so we do this by putting the LONGER side through the holes.

NOTE: It would be a **very** good idea to snip the long pins shorter right now before you solder them to the board. Shorter pins are a LOT easier to solder, and also if you are snipping them AFTER soldering, it is very easy to scratch the surface of the PCB with the snips, causing cut traces.

In the following images I had not cut them shorter, however you **really should** cut them shorter before continuing. Make sure the pins are all in line before soldering (with pliers you can push them into correct place if they have moved from the snipping).

_Longer side pins into the pi_
[[images/CSL/BUILD/4_header_place.jpg]]

2. Solder the end pins, making sure that the pins are pushed in fully

_End pins soldered only_
[[images/CSL/BUILD/5_header_one_solder.jpg]]

3. Solder the remaining pins

_Solder the pins row by row_
[[images/CSL/BUILD/6_header_more.jpg]]

_All long pins soldered_
[[images/CSL/BUILD/7_header_all.jpg]]

4. The Pi can now be placed face side down into the Circuit Sword Lite. Note that the position can vary depending on how you hold it, and the best way is to squeeze where the HDMI connector is, resulting in the Pi being flat, level, and parallel with the main PCB. The following images show the result that we are after:

_Top view_
[[images/CSL/BUILD/8_header_place2.jpg]]

_Right side view_
[[images/CSL/BUILD/9_header_parrallel.jpg]]

_Left side view_
[[images/CSL/BUILD/9a_header_parrallel2.jpg]]

Solder the end SINGLE pin first (so only one GPIO at each end), and double checking that it is level. If it is not, you can melt the solder on either end and adjust slightly. Once you are happy with the position, then proceed to solder the rest of the GPIO pins. The result must look neat like the following image:

_Nicely soldered and small pins_
[[images/CSL/BUILD/10_header_corners.jpg]]

5. The end result should look like the following:

_View of top GPIO pins_
[[images/CSL/BUILD/11_header_all.jpg]]

6. The CS Lite uses the 3.3v generated by the Pi itself to power a few things, so before continuing this should be checked. With the Pi now soldered to the board, remove everything that is connected so that you only have the Micro USB cable connected (and no SD in the Pi itself). Hold the 'power on' button and an additional LED will now be on to show that the 3.3v is working correctly.

_USB Connector_
[[images/CSL/BUILD/12_usb_conn.jpg]]

_Power on test_
[[images/CSL/TEST/P_PI_ON.jpg]]

7. Apply kapton tape to the exposed pins on the LCD side (to prevent shorts to the LCD which is mostly metal)

[[images/CSL/BUILD/11a_kapton.jpg]]

8. Connect up the LCD and back board and power switch board. Note that the power switch board connects to the BLACK/BLUE/GREEN cable, and not the other one.

The thin FPC ribbon cable plugs into the connector (which has a small flap that you lift up, and it hinges backwards over the white plastic) with the BLUE side FACING UP. This means that the shiny pin side is facing the PCB. The first insert can sometimes be a little tricky, but gently feeding it in and clamping down the flap should keep it secure in the connector.

_How to connect everything up_
[[images/CSL/BUILD/17_connect.jpg]]

9. Flash the latest custom SD card image from the ['releases' tab](https://github.com/kiteretro/Circuit-Sword-Lite/releases) and insert SD card and power on

10. At this point, it should boot! Run the [tester mode](https://github.com/kiteretro/Circuit-Sword-Lite/wiki/Running-in-TESTER-Mode) to check everything is configured correctly.

_LCD connected and powered on in tester mode_
[[images/CSL/BUILD/18_test.jpg]]

## 4. Soldering the back board

The back board has the volume wheel, full sized USB port, L/R button connections, and the power switch/mode board. It requires soldering of the spacers and soldering the mode button in place.

1. Break out spacers and line up so that the circled holes all line up (important as they are different sizes)

_Trim off the pokey-out bits too_
[[images/CSL/BUILD/13_bb_3.jpg]]

2. Place one spacer, solder one at a time

_Fill the hole with solder and melt to join them together on both sides_
[[images/CSL/BUILD/14_bb_2.jpg]]

3. Place other spacer, solder one at a time

_Repeat filling the holes_
[[images/CSL/BUILD/15_bb_1.jpg]]

4. Complete!

## 5. Power switch board

The power switch board only needs the mode button soldering. Depending how you are doing your build, you may want to do this before assembly or during (for example, if you are using a 3D printed power switch bracket, the instructions say to solder the pins AFTERWARDS).

1. Place mode button
2. Solder mode button pins
3. Using side cutters, trim the legs (failure to do so will result in them touching the USB C connector when closed, causing the 'mode button to be permanently held down')

[[images/CSL/BUILD/16_mode_btn.jpg]]

## 6. Configuration switches and their usage:

* `EXT-USB-EN` = When on, switches the Pi USB port to be connected to the FULL sized USB port on the back board. When off, the Pi USB port is connected to the internal USB sound chip.
* `VOL-MAX-EN` (labelled as `EXT-SWITCH` on production boards) = Toggles and internal test pad (seen on top right of image) to allow things like LEDs to be wired and then allowed to be turned on/off via switch.
* `BACKLIGHT-1` = Backlight adjustment brightness switch 1 (see table)
* `BACKLIGHT-2` = Backlight adjustment brightness switch 2 (see table)

[[images/CSL/CSL_SWITCHES.jpg]]

## 7. Back buttons

Included is a basic 'back button board' which is a double sided PCB with one side containing support for 2x buttons and the other for 4x buttons.

Installation instructions are COMING SOON!

Once you have chosen how to install the physical buttons, wiring them up is as simple as soldering the bare wires from the 'back board' up to the 'back button board'. The 'back board' has all the cables/wires labelled on the connector end, so read what it says in white text on the PCB and that will tell you the wires function.

The buttons work by 'shorting to ground (GND)', so literally anything that can close a connection between the button wire and the ground wire will register as a button input. You can use the SAME ground for many buttons, you can even use ANY ground found on the PCBs as they are all common with each other.

> Did you know that you can get the back button PCB files and order more copies by yourself? Check out the repository here: https://github.com/kiteretro/Circuit-Sword-PCBs/tree/master/CS_ORIGINAL_BACKBUTTONS_V1.0c
