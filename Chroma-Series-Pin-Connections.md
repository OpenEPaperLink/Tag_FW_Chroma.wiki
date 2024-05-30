## CC1110F pin connections

The CC1110F pin connections are assumed to be common among all Chroma Tags,
but only Chroma74 and Chroma29 have verified.  

Note: there are some variations between different board revisions.

![cc1110_pinout](https://github.com/OpenEPaperLink/Tag_FW_Chroma/assets/4642629/0f462ccc-ff8d-4786-a6af-45ffa3c7e518)


| Pin | Pin name | usage | Notes |
| - | - | -|-|
| 1| P1.2 | EPD RESET | display pin 10
| 2| DVDD ||
| 3| P1.1 | EPD nCS | display pin 12|
| 4| P1.0 | EPD BUSY | display pin 9|
| 5| P0.0 | EPD BS1 | display pin 8|
| 6| P0.1 | TP6/TP16 ||
| 7| P0.2 | EPD nCS1 [See note 3](#notes) | display pin 1|
| 8| P0.3 | SPI EEPROM CLK|
| 9| P0.4 | SPI EEPROM MOSI|
| 10| DVDD
| 11| P0.5 | SPI EEPROM MISO|
| 12| P0.6 | EPD nEnable| [See note 2](#notes)
| 13| P0.7 | EPD D/nC | display pin 11|
| 14| P2.0 | EEPROM nCS ||
| 15| P2.1/DBG_DAT | TP3/TP13| Programmer interface |
| 16| P2.2/DBG_CLK | TP5/TP15 | Programmer interface|
| 17| P2.3/XOSC32_Q1 | 32.768 kHz crystal |
| 18| P2.4/XOSC32_Q2 | 32.768 kHz crystal |
| 19| AVDD 
| 20| XOSC_Q2 | Crystal oscillator pin 2 |
| 21| XOSC_Q1 | Crystal oscillator pin 1, or external clock input |
| 22| AVDD | Power (Analog) 2.0 V - 3.6 V analog power supply connection |
| 23| RF_P | RF Positive RF input signal to LNA in receive mode |
| 24| RF_N | RF Negative RF input signal to LNA in receive mode |
| 25| AVDD | Analog Power 
| 26| AVDD | Analog Power 
| 27| RBIAS | Analog I/O External precision bias resistor for reference current |
| 28| GUARD | Power (Digital) Power supply connection for digital noise isolation |
| 29| AVDD_DREG |Power (Digital) 2.0 V - 3.6 V digital power supply for digital core voltage regulator |
| 30| DCOUPL | Power decoupling 1.8 V digital power supply decoupling |
| 31| RESET_N | TP2/TP12 |
| 32| P1.7/USART1 RXD | TP9/TP19 |
| 33| P1.6/USART1 TXD | TP7/TP17 |
| 34| P1.5 | EPD D1/SDIN | display pin 14 |
| 35| P1.4 | [See note 1](#notes) ||
| 36| P1.3 | EPD DO/SCK | display pin 13|

## Chroma Test points

| Test Point | CC1110 Pin | Usage | Notes |
| - | :-: | -|-|
| TP2 / TP12 | 31| RESET_N | Programmer interface |
| TP3 / TP13|  15| P2.1/DBG_DAT |  Programmer interface |
| TP4 / TP14 | - | +VBAT   |
| TP5 / TP15 | 16| P2.2/DBG_CLK |  Programmer interface|
| TP6 / TP16 | 6| P0.1 | |
| TP7 / TP17 | 33| P1.6, USART1 TXD | Serial data from CC1110 |
| TP8 / TP18 | - | GND     |
| TP9 / TP19 | 32| P1.7, USART1 RXD | Serial data to CC1110 |
|TP10| - | J1.23 PREVGL | EPD supply for VCOM, VGL and VSL |
|TP11| - | J1.21 PREVGH |EPD supply for VGH and VSH |


## Port 0 bits
| Bit | Direction | Connection | notes|
| -| -| -| -|
|P0.0 | output | EPD BS1 | display pin 8|
|P0.1 | ? | TP6/TP16 | N/C other than test point AFAIK |
|P0.2 | output | EPD nCS1 [See note 3](#notes) |display pin 1 |
|P0.3 | output | SPI EEPROM CLK|
|P0.4 | output | SPI EEPROM MOSI|
|P0.5 | input | SPI EEPROM MISO|
|P0.6 | output | EPD nEnable| [See note 2](#notes)|
|P0.7 | output | EPD D/nC | display pin 11|

## Port 1 bits

| Bit | Direction | Connection | notes|
| -| -| -| -|
|P1.0 | input | EPD BUSY | display pin 9|
|P1.1 | output | EPD nCS | display pin 12|
|P1.2 | output | EPD nRESET | display pin 10|
|P1.3 | output | EPD DO/SCK | display pin 13|
|P1.4 | [See note 1](#notes)||
|P1.5 | output | EPD D1/SDIN | display pin 14 |
|P1.6 | output | /USART1 TXD | TP7/TP17 |
|P1.7 | input | /USART1 RXD | TP9/TP19 |

## Port 2 bits
| Bit | Direction | Connection | notes|
| -| -| -| -|
|P2.0 | output | EEPROM nCS ||
|P2.1/DBG_DAT | input | TP3/TP13| Programmer interface |
|P2.2/DBG_CLK | input | TP5/TP15 | Programmer interface|
|P2.3/XOSC32_Q1 | input | 32.768 kHz crystal |
|P2.4/XOSC32_Q2 | input | 32.768 kHz crystal |

## Notes

1. P1.4 is connected to R3 on issue 8 Chroma 29s with a note in the silkscreen
which says "fit on Chroma".  The resistor was NOT populated. The other end of
R3 goes to EPD pin 2 GDR which is N-Channel FET gate drive control.  Since P1.4
is SPI0's MISO it is not possible to read data from the EPD on this board rev.
<br><br>
P1.4 appears to be N/C on issue 9 Chroma 29s and the silkscreen note "fit on
Chroma" is not present.

2. The display enable circuitry was not present on early hardware revisions.

3. P0.2 is EPD nCS1 on the Chroma 42, it appears to be N/C on Chroma 29.