# General interface
* The main 8x8 grid contains pads that send MPE pitch-fluid notes and aftertouch (EDO notes)
* The top button row allows transposing, accessing menus, and exiting the EDO mode.
* The right button row is used to navigate in submenus.

The ```EXIT``` button (last of top row) switches the Launchpad X to its original functioning, but keeps it connected to all MIDI devices connected. There is currently no other way to come back to EDO mode than rebooting the Raspberry Pi.

The first menu ```MPE SETTINGS``` is about the connected synth. The second menu ```LAYOUT SETTINGS``` is about the Launchpad X. The 8x8 grid's pad colors and notes depend on the configuration set in the second menu.

**Transposition** mostly functions like the Launchpad X's normal operation. The blue buttons (top row 1 and 2) shift the octave up and down, and the pink buttons (top row 3 and 4) shift the notes by one increment. Of course, the increment is not the semitone but depends on the divisions of octave (except in 12 EDO). Minor difference the normal mode: changing these settings will interrupt notes currently played.

![General layout](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%2013%20-%20300%20ppi.png?raw=true)

# MPE SETTINGS

The ```MPE SETTINGS``` page does not have submenu. Its single page has three areas:
* The first two rows represent the MIDI channels from 1 to 16. Each can be independently enabled or disabled, except channels 1 and 16 that cannot be enabled. Enabled channels are used to round-robin the notes.
* The fourth row represents four settings for the pitch range: 12, 24, 48 and 96 semitones. It must match the setting in the connected synth. 48 is the default value.
* The bottom-right pad disables the **help**. By default, menu values are followed by a short text flashing on the pads, to help you understand what you are doing. Once you know the menus and/or you find it annoying, disable it here.

Hit this menu's button (top row pad 5) to exit it.

![MPE Settings](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%2014%20-%20300%20ppi.png?raw=true)

Different synths may for require different settings. For instance, the Modal Skulpt uses a pitch range of 48 semitones, while the Haken ContinuuMini uses a pitch range of 96 semitones. Some synths allow you to set the value you want. 48 is recommended by the MPE norm.

**How to hear that the pitch range is wrong:** with an EDO that is not 1, 12 or a multiple of 12 (for ex. 17), hit a whole row of pads from left to right, successively. The pitches should sound equally separated, regular, homogeneous (although it might sound dissonant). If it sounds that certain pads are too low or too high, then the pitch range setting needs to be changed.

Note: I am pretty sure my implementation is not exactly the MPE norm. I had to learn all of that and I have certainly made mistakes.

# LAYOUT MENU

The ```LAYOUT MENU``` has three submenu that can be accessed from the right button column:
* ```EDO``` sets the divisions of the octave
* ```ROW``` sets the pads offset between one row and the following
* ```COLOR``` sets which notes to display

Hit this menu's button (top row pad 6) to exit it.

# LAYOUT: EDO SUBMENU

![EDO submenu](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%2012%20-%20300%20ppi.png?raw=true)

![ROW submenu](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%2015%20-%20300%20ppi.png?raw=true)

![COLOR submenu](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%2016%20-%20300%20ppi.png?raw=true)

![Harmonic ratios layout](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%201%20-%20300%20ppi.png?raw=true)

![Harmonic ratios names on layout](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%202%20-%20300%20ppi.png?raw=true)

![Off, white, color, info](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%203%20-%20300%20ppi.png?raw=true)

![Ratios complements](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%204%20-%20300%20ppi.png?raw=true)

![Circle of ratios](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%205%20-%20300%20ppi.png?raw=true)

![EDO 5](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%206%20-%20300%20ppi.png?raw=true)

![EDO 9](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%207%20-%20300%20ppi.png?raw=true)

![EDO 12](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%208%20-%20300%20ppi.png?raw=true)

![EDO 17](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%209%20-%20300%20ppi.png?raw=true)

![EDO 19](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%2010%20-%20300%20ppi.png?raw=true)

![EDO 22](https://github.com/jacomyma/edo-pi-lpx/blob/master/resources/Artboard%2011%20-%20300%20ppi.png?raw=true)
