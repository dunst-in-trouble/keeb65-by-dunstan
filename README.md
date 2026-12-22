# keeb65 by dunstan

custom keeb from scratch. 65% layout, 68 keys, my own 4 layer pcb with a bare RP2040 on it, hot-swap switches, RGB underglow, and a cherry wood case.

i started this over winter break. before this i'd only made a 9 key macropad, so this one was a big jump. it's for my resume, but it's also going to be the keyboard i actually use every day.

![back of the keeb65 board](images/board-back.png)

*the back of the board, where all the parts go. sockets and the usb-c port don't have 3D models in this render, so you're seeing their pads.*

## where it's at

- [x] schematic
- [x] pcb placed, routed and ordered (dec 17, in production at JLCPCB)
- [x] plate and case designed
- [ ] boards show up, plug one in and see if it's alive
- [ ] QMK firmware
- [ ] cut the case, solder the sockets and LEDs, put it all together

so nothing here has been powered on yet. i'll update this when it is.

## how it got here

i took a screenshot every time something changed, so you can watch the whole thing come together:

- **[pcb iteration](pcbiteration.md)**: blank schematic to finished board, 44 screenshots
- **[plate iteration](plateiteration.md)**: the piece the switches click into
- **[case iteration](caseiteration.md)**: cherry wood frame, frosted acrylic floor
- **[materials list](materialslist.md)**: what it's costing me

## what's in it

| | |
| --- | --- |
| layout | 65%, 68 keys, wired as 5 rows x 15 columns |
| board | 4 layers, 320 x 111 mm. signals on the outside, a ground layer and a 3.3V layer inside |
| brain | RP2040, just the chip, with 16 MB of flash and a 12 MHz crystal |
| usb | usb-c with ESD protection |
| switches | Kailh hot-swap sockets, so no soldering to change switches |
| lights | 10 WS2812B LEDs around the edge, shining down |
| case | cherry wood frame, 5 mm frosted acrylic floor, about 6 degrees of tilt |

## stuff i had to figure out

- **where to put the RP2040.** there's no spare room on a 65%, so it's on the back, under the spacebar. that also keeps every part on one side, which makes it cheaper to have assembled.
- **the pins were backwards.** with the chip on the back, its pins came out in mirror order from the keys and the traces would've crossed everywhere. i reassigned 21 pins in the schematic so they leave the chip in the same order as the keys.
- **the usb cable would've hit the board.** the port sat half a millimeter too far in from the edge, so i cut a notch around it.
- **two chips were turned the wrong way** in JLCPCB's assembly preview, the RP2040 being one of them. fixed both before ordering.

## files

| folder | what's in there |
| --- | --- |
| [pcb/](pcb) | KiCad 10 project, the [schematic as a PDF](pcb/schematic.pdf), and [gerbers](pcb/production) |
| [plate/](plate) | plate DXF and the keyboard layout JSON |
| [case/](case) | case parts as STEP files, plus DXFs for cutting |

to open the board, open `custom keyboard.kicad_pro`. the switch footprints are from [marbastlib](https://github.com/ebastler/marbastlib).

## made with

KiCad, Onshape, SOLIDWORKS, ai03's plate generator, and JLCPCB for the boards. i used Claude to learn as i went, check my work and generate some of the DXF files. the schematic, placement and routing i did by hand.
