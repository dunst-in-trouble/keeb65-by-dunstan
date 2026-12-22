# pcb iteration

every version of the board, from a blank schematic to the one i ordered. screenshots in order.

the actual files are in [pcb/](pcb), or read the [schematic as a PDF](pcb/schematic.pdf).

## the schematic

dec 5 to 7. one sheet for each part of the keyboard, then all of them hooked together.

### dec 5: the RP2040

blank page. gotta start somewhere:

<img width="1906" height="1242" alt="image" src="https://github.com/user-attachments/assets/e43eac68-3a53-4781-b9cf-15f49220f19a" />

split it into 4 sheets: MCU, USB_Power, Matrix and Underglow:

<img width="1691" height="1187" alt="image" src="https://github.com/user-attachments/assets/43796d71-e6ac-4fd7-b674-3449a2125c4b" />

first parts down on the MCU sheet: the RP2040, its flash chip and the crystal:

<img width="1741" height="1230" alt="image" src="https://github.com/user-attachments/assets/8eb2b885-3f16-4d4c-8257-0ebe8adf3ec5" />

power and ground, first try with long wires:

<img width="1750" height="1212" alt="image" src="https://github.com/user-attachments/assets/f3248e55-127d-40d4-ba16-67147028d56a" />

swapped the long wires for power symbols, way cleaner:

<img width="1293" height="816" alt="image" src="https://github.com/user-attachments/assets/ccddb6b2-1a67-405b-aff5-d216ceb60692" />

decoupling caps added, but the labels are all on top of each other:

<img width="1592" height="805" alt="image" src="https://github.com/user-attachments/assets/b5f96422-183e-4c01-8d32-03e342565d98" />

spread the caps out so you can actually read them:

<img width="1646" height="742" alt="image" src="https://github.com/user-attachments/assets/dcf47888-c7d6-40a3-b85a-eb2a01ad95ba" />

crystal wired up with its load caps and a 1k resistor:

<img width="1420" height="1007" alt="image" src="https://github.com/user-attachments/assets/eec4cd06-37dd-4669-b428-15a12a832665" />

flash chip wired to the RP2040:

<img width="1272" height="593" alt="image" src="https://github.com/user-attachments/assets/61717437-6cb5-42cc-afe9-df050792042d" />

two buttons and their resistors, one on the flash chip and one on RUN:

<img width="910" height="633" alt="image" src="https://github.com/user-attachments/assets/0b99c9f6-6b20-4388-b5d6-6a966b0ae714" />

same thing, a little tidier:

<img width="1343" height="926" alt="image" src="https://github.com/user-attachments/assets/a83934db-460c-43f4-9914-bf71eea080fd" />

buttons named BOOTSEL and RESET, 27 ohm resistors on the usb lines, and test points for debugging:

<img width="1067" height="746" alt="image" src="https://github.com/user-attachments/assets/291623dd-5bf5-41ae-b124-be614c73cce0" />

main sheet with the first usb pins poking out:

<img width="1151" height="810" alt="image" src="https://github.com/user-attachments/assets/8b4f09cb-34e8-4440-be5b-21596984bb16" />

ran the electrical rules checker. so many errors (most of it is just pins i hadn't connected yet)

<img width="667" height="1215" alt="image" src="https://github.com/user-attachments/assets/ea5fe0fc-db9d-4f3f-aa99-f76776a3bc9b" />

### dec 6: usb, the key matrix and the lights

usb-c port, ESD protection chip, and the regulator that turns 5V into 3.3V:

<img width="1447" height="822" alt="image" src="https://github.com/user-attachments/assets/7840e16b-7075-4b2d-9ad5-3b056e747aba" />

one switch + one diode. now do that a bunch more times:

<img width="1137" height="805" alt="image" src="https://github.com/user-attachments/assets/39d0e06f-ca4d-4f9b-9a4e-ea95b84e59bc" />

full 5 x 15 grid:

<img width="1140" height="803" alt="image" src="https://github.com/user-attachments/assets/e7901f9f-6911-44ae-b10a-bfd634954d69" />

took out the spots a 65% doesn't have, so 68 keys left:

<img width="1475" height="1043" alt="image" src="https://github.com/user-attachments/assets/7cb33352-79ab-493c-a8a8-eb3b370e1060" />

same grid, lined up on the page:

<img width="1473" height="1038" alt="image" src="https://github.com/user-attachments/assets/099cd022-726f-4ef6-8088-ebe6345a33a1" />

rows and columns turned into proper sheet labels:

<img width="1818" height="728" alt="image" src="https://github.com/user-attachments/assets/5db57488-d5ab-4bab-82e9-fd990a6a2126" />

underglow: 10 RGB LEDs in a chain, with a level shifter in front since the LEDs want 5V data:

<img width="1835" height="585" alt="image" src="https://github.com/user-attachments/assets/3dd76468-c5f3-40e3-810b-fe4b73bbd256" />

### dec 7: hooking it all together

main sheet with everything connected:

<img width="1182" height="835" alt="image" src="https://github.com/user-attachments/assets/e6b5d971-db18-4a84-a8dc-0c6e181ad10e" />

every row, column and the LED data line has a pin on the RP2040 now:

<img width="1477" height="1046" alt="image" src="https://github.com/user-attachments/assets/b36f42f5-2b48-4c4b-8de6-16123fe9bbc7" />

## the board

dec 7 to 16. placed and routed by hand.

### dec 7: setup and switches

trace width rules for usb, power and everything else:

<img width="1522" height="422" alt="image" src="https://github.com/user-attachments/assets/1a46ed24-8bc3-4e2b-816b-241a87f49bfa" />

the 4 layer stackup, matched to what JLCPCB makes:

<img width="882" height="457" alt="image" src="https://github.com/user-attachments/assets/165c18e1-4869-4995-81c7-52deee26a81e" />

dumped everything onto the board and started lining up switches:

<img width="1202" height="851" alt="image" src="https://github.com/user-attachments/assets/2c7bccdd-fea5-46da-bbdc-0faae6bab4f2" />

all 68 switches in place:

<img width="1642" height="1157" alt="image" src="https://github.com/user-attachments/assets/5bf8cf8c-a782-43bd-aa1e-d08ff8372c2c" />

added the stabilizers for the big keys:

<img width="1873" height="637" alt="image" src="https://github.com/user-attachments/assets/84d79817-c5ac-45fa-92a9-b029a9d966e2" />

(these are the stabilizers on the schematic)

<img width="490" height="686" alt="image" src="https://github.com/user-attachments/assets/d4a08d42-e683-4d0f-96d9-307e673d4577" />

the hot-swap sockets were on the wrong side, so i flipped all of them to the back:

<img width="1093" height="773" alt="image" src="https://github.com/user-attachments/assets/8d5dc8f1-0600-4c62-b7f6-9d4bc679e966" />

a diode under every switch, and the RP2040, crystal and flash moving in under the spacebar:

<img width="1552" height="797" alt="image" src="https://github.com/user-attachments/assets/a22b9864-9f8a-43a9-8c7a-e577443eb8f3" />

### dec 8: board outline

board outline drawn, LEDs around the edge, usb-c at the top:

<img width="1370" height="968" alt="image" src="https://github.com/user-attachments/assets/5ef40367-6384-4a61-aa4c-4417da5624bc" />

LED caps flipped to the back too, so all the parts are on one side:

<img width="1572" height="527" alt="image" src="https://github.com/user-attachments/assets/0dca8145-2766-4168-89b2-5fb71b79c04f" />

mounting holes, and the first rows and columns routed:

<img width="1933" height="710" alt="image" src="https://github.com/user-attachments/assets/f83fb3ba-5089-4cf2-a886-fe4ac74a8b9b" />

### dec 9 to 11: the hard part

first look at it in 3D. starting to look like a keyboard:

<img width="1930" height="917" alt="image" src="https://github.com/user-attachments/assets/bc5453ae-d7db-43d9-81c7-af58c792ef88" />

traces around the RP2040 going in:

<img width="1137" height="802" alt="image" src="https://github.com/user-attachments/assets/90ea36d2-4bff-4261-bbe5-59f7596ba7da" />

looking at just the back layer:

<img width="2132" height="1511" alt="image" src="https://github.com/user-attachments/assets/ed806ce0-14b7-48ba-a8fa-fe31dfece589" />

zoomed in on the RP2040. crystal on the left, flash on the right, caps everywhere:

<img width="1827" height="792" alt="image" src="https://github.com/user-attachments/assets/9a143d99-5c97-4915-8ef6-782c797e2529" />

usb lines run from the port down to the chip:

<img width="1417" height="1005" alt="image" src="https://github.com/user-attachments/assets/fe74798b-d714-4782-aeb2-5925842f9c37" />

### dec 14 to 16: finishing the routing

rows and columns getting to the RP2040. i swapped a bunch of its pins around in the schematic so the traces wouldn't have to cross:

<img width="2116" height="1498" alt="image" src="https://github.com/user-attachments/assets/a2c00ba8-a8e3-45ee-ba6f-b4272ee83d41" />

LED data line running around the edge from light to light:

<img width="2525" height="957" alt="image" src="https://github.com/user-attachments/assets/ac47820a-6f5e-4304-9b36-a8a1814a9a01" />

thick 5V ring around the board to feed the LEDs, so now everything is connected. also signed it:

<img width="2116" height="1497" alt="image" src="https://github.com/user-attachments/assets/81bf8e9e-5fa7-46d9-a95f-a14564a277b2" />

same board, closer:

<img width="2420" height="832" alt="image" src="https://github.com/user-attachments/assets/7722e235-26fe-4862-82f6-3eae354367da" />

extra mounting hole next to the usb-c port, so plugging in a cable doesn't push on the board:

<img width="2421" height="838" alt="image" src="https://github.com/user-attachments/assets/5777d649-b6c3-4420-a0de-444358f74cbe" />

### what i ordered

the final board, rendered in KiCad (the sockets and usb-c port don't have 3D models here, so you just see their pads):

![back of the final board](images/board-back.png)

![front of the final board](images/board-front.png)
