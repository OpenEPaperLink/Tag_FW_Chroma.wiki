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

## Logic Analyzer Connections for SPI Flash

![image](https://github.com/OpenEPaperLink/Tag_FW_Chroma/assets/4642629/9d3e3a20-3dfe-4a03-abb6-52c7798a3b57)

| Signal | SPI Flash pin | Logic Analyzer pin |
| -|-| -|
| Gnd | 4 | 1 |
| CS# | 1 | 2 |
| MISO | 2 | 3 |
| MOSI | 5 | 4 |
| SCLK | 6 | 5 |

