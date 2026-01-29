## Logic Analyzer Connections for EPD

![cc1110_pinout](https://github.com/OpenEPaperLink/Tag_FW_Chroma/assets/4642629/0f462ccc-ff8d-4786-a6af-45ffa3c7e518)

| Signal | EPD pin | CC1110 pin | Logic Analyzer pin | Notes |
| -|-| -| - |-|
| GND | 18 |  - | 1 |
| MOSI | 14 | 34  | 2 |
| CLK | 13 | 36  | 3 |
| nReset |10 | 1  | 4 | Optional |
| nCS | 12 | 3  | 5|
| Busy | 9 | 4  | 6|
| D/nC | 11 | 13  | 7|
| nEnable | x | 12 | 8| Optional |
| nCS1 | 1 | 7 | 9| Only Needed on some<br> models with dual EPD<br>controllers (Chroma42)

The logic analyzer can be connected to the tag either by soldering tiny wires to the PCB.

It seems easier to solder wires to the SOCs pins than to the EPD cable's connection point.

<a href="https://github.com/user-attachments/assets/f3891602-e643-4193-a078-b9e46ee56e6c">
<img src="https://github.com/user-attachments/assets/f3891602-e643-4193-a078-b9e46ee56e6c" width=50%></a>

The logic analyzer can also be connected to the tag by using a "Spider board" to probe the connections.

Probing the EPD cable's connection point with a spider board is possible but difficult, the next time
I'll try probing the SOC pins instead.

Note: PCBs from other manufactures often use a connector for the EPD, these 
are MUCH easier to probe since the connector has a small ridge of plastic 
between the pins which aids the alignment.

<a href="https://github.com/user-attachments/assets/75b2499d-61d4-4f59-a4be-cc784f485953">
<img src="https://github.com/user-attachments/assets/75b2499d-61d4-4f59-a4be-cc784f485953" width=50%></a>

Eventually I removed the EPD from a Chroma29 controller and replaced it with a 
24 pin FFC connector.

This plus a breakout board fabricated from two 24 pin
FFC to .1 inch ribbon cable adapters provided the easiest way to connect a
logic anaylzer found to date.

<a href="https://github.com/user-attachments/assets/2fc6c9de-af7c-40bb-827b-1eb2bce755f7">
<img src="https://github.com/user-attachments/assets/2fc6c9de-af7c-40bb-827b-1eb2bce755f7" width=50%></a>

## Logic Analyzer Connections for SPI Flash

![image](https://github.com/OpenEPaperLink/Tag_FW_Chroma/assets/4642629/9d3e3a20-3dfe-4a03-abb6-52c7798a3b57)

| Signal | SPI Flash pin | Logic Analyzer pin |
| -|-| -|
| Gnd | 4 | 1 |
| CS# | 1 | 2 |
| MISO | 2 | 3 |
| MOSI | 5 | 4 |
| SCLK | 6 | 5 |
