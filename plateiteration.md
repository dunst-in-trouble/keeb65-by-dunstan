# plate iteration

the plate is the flat piece the switches click into. mine has to be custom since the board is bigger than a normal 65%.

## the layout

```
["Esc","1","2","3","4","5","6","7","8","9","0","-","=",{w:2},"Backspace","Home"],
[{w:1.5},"Tab","Q","W","E","R","T","Y","U","I","O","P","[","]",{w:1.5},"\\","PgUp"],
[{w:1.75},"Caps","A","S","D","F","G","H","J","K","L",";","'",{w:2.25},"Enter","PgDn"],
[{w:2.25},"Shift","Z","X","C","V","B","N","M",",",".","/",{w:1.75},"Shift","Up","End"],
[{w:1.25},"Ctrl",{w:1.25},"Win",{w:1.25},"Alt",{w:6.25},"","Alt","Fn","Ctrl","Left","Down","Right"]
```

Raw JSON ^ 

(there's a clean copy that loads in keyboard-layout-editor: [keeb65-kle.json](plate/keeb65-kle.json))

## picking a material

Turned the JSON into a DXF file ->

tried it in aluminum on SendCutSend first, $54 for one:

<img width="2878" height="1692" alt="image" src="https://github.com/user-attachments/assets/790592f4-5c24-418c-b61b-460a4da13a6b" />

wanted creamy and muted, so not aluminum (also more pricey)

so i looked at Hype Keyboards instead, since they cut plates in plastic:

<img width="2878" height="1687" alt="image" src="https://github.com/user-attachments/assets/81eff2a4-59dd-4ef5-a123-6e9f76b5b8a6" />

## checking that it fits

extruded in Onshape:

<img width="2878" height="1798" alt="image" src="https://github.com/user-attachments/assets/5bd58ec9-f18d-4ab5-b916-f6095d85069c" />

making it so i can cad it

plate sitting on top of the board:

<img width="2878" height="1687" alt="image" src="https://github.com/user-attachments/assets/142f3aab-48f1-46a2-b505-67c2895fc200" />

now with the full outline and mounting holes that match the pcb:

<img width="2878" height="1691" alt="image" src="https://github.com/user-attachments/assets/5771a613-fdaa-4380-acfd-b9eb094c92f2" />

## the final file

uploaded to Hype Keyboards, 319.9 x 111.2 mm:

<img width="1637" height="1612" alt="image" src="https://github.com/user-attachments/assets/81533670-ef2b-4207-a5a4-c6a1dcc86db3" />

that file is here: [keeb65-plate.dxf](plate/keeb65-plate.dxf)
