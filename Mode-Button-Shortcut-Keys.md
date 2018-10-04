# Mode Button
The 'MODE' button has a couple of uses:

1. When the power switch is ON, it enables "button combos" to do certain actions (see below)
2. When the power switch is OFF, while the Pi is running, pressing the mode button will insta-kill the power! This is useful specifically if the Pi freezes or crashes, and is a way to force a power down (alternative would be to remove the battery)

## Button Combos
* MODE + A = WIFI ENABLE/DISABLE
* MODE + B = ON SCREEN KEYBOARD ENABLE/DISABLE

# New Style HUD
The new HUD features a number of neat features:
* Faster update rate
* Helpful overlay shown when MODE button is held down (showing which keys do what and including useful stats)
* On screen keyboard (for entering wifi passwords or in menus where you need the 'ESC' key or something)
* When analog volume is used it will pop up at the top the volume percentage when changed

_Idle normal use_

[[images/CSL/HUD_IDLE.png]]

_MODE button held down_

[[images/CSL/HUD_MENU.png]]

_On screen keyboard enabled_

[[images/CSL/HUD_OSK.png]]

## On Screen Keyboard
The keyboard allows simple input by sending key presses. Use the DPAD to move the cursor and A to send. No other keys have been implemented yet.