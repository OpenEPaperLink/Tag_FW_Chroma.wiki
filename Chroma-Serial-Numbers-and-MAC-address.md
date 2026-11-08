## Displaydata TAG Serial Numbers and MAC address

The tag's serial number (SN) is printed on the label on the back of the tag
and in barcode format on the label and the front or side of the display.

The SN has 11 characters consisting of 2 letters, 8 digits and one letter.
For example "JM10339094B".

The first two letters of the SN appear to indicate the model of the display
including if the display is BWR or BWY.

| First 2 Letters | Model | Notes |
| - | - | - |
| GA | EPOP900 | Older LCD type, not an EPaper display |
| JA | BWR Chroma 29 |
| JF | BWY? Chroma 29 |
| JN | BWR Chroma 37 |
| JC | BWR Chroma 42 |
| JD | BWR Chroma 60 |
| JG | BWY Chroma 21 |
| JJ | BWY Chroma 60 | Same CC1110 FW & UC8159 waveform as JD|
| MJ | Chroma 21 | CC1310 SOC |
| LD | Chroma 21 | CC1310 SOC |
| JH | BWY Chroma 42 |
| JL | BWR Chroma 74 |
| JM | BWY Chroma 74 |
| KA | BW Aura 29 |
| ME | Chroma 29 | CC1310 SOC |
| MS | Chroma 74H+ | CC1310 SOC |
| SR | BWY Chroma Aeon 75 |CC1310 SOC |

Initally it was believed that the first digit indicated if the 
TAG includes hardware support for disconnecting power from the EPD when it 
is not being used.  

This turns out **NOT** be true.

| Digit | EPD power disconnect |
|-|-|
| 0 | Maybe |
| 1 | Yes |

The next 7 digits are an unique per tag identifier.

The last character seems to indicate the version of the RF protocol spoken
by the display.

The SN is programmed into the SPI flash during manufacture with the possible
exception of the last character.

## Mapping of Serial Numbers to OEPL MAC address

The Chroma series of tags encode enough information into the first 4 bytes of 
the MAC address for the AP to determine the basename of the appropriate OTA 
file for the tag.

Since the OEPL uses the 8 byte extended address specified by [IEEE 802.15.4](https://github.com/fanqh/document/blob/master/802.15.4-2006.pdf) 
and the serial number is only 6 bytes the most significant 2 bytes of the
extended address are fixed (0x44 0x67).

The 5 most significant bits of third byte of the extended address are set to the 
first byte of the SN minus an ASCII 'A' (0x41) resulting in a maximum value of 'Z' - 'A' or 
0x1a.

This leaves the 3 least significant bits of the byte for use as a 
"hardware variant" to distinguish firmware variations.  

The first version of the tag which OEPL firmware is ported to is assigned 
variation 0, the second is assigned
variation 1, etc.

| Model | SN format |  First 4 bytes<br>of MAC Adr | OTA filename | Variant |
| - | - | - | - |-|
| BWY Chroma 21|JGxxxxxxxxB |  0x44 0x67 0x09 0x06 | chroma21 | 0 - uc8154 EPD controller |
| BWR Chroma 29|JAxxxxxxxxB |  0x44 0x67 0x09 0x00 | chroma29 |0 - uc8154 EPD controller |
| BWR Chroma 29|JA1xxxxxxxC |  0x44 0x67 0x29 0x00 | chroma29_8151 |1 - uc8151d EPD controller |
| BWR Chroma 42|JCxxxxxxxxB|  0x44 0x67 0x09 0x02 | chroma42 | 0 - Dual uc8154 EPD controllers |
| BWY Chroma 42|JH1xxxxxxxB|  0x44 0x67 0x29 0x02 | chroma42_8176 | 1 - uc8176 EPD controller |
| BWR Chroma 60|JDxxxxxxxxB |  0x44 0x67 0x09 0x03 | chroma60 | 0 - uc8159 EPD controller |
| BWY Chroma 60|JJxxxxxxxxB |  0x44 0x67 0x09 0x09 | chroma60 | 0 - uc8159 EPD controller |
| BWY Chroma 74|JMxxxxxxxxB |  0x44 0x67 0x09 0x0c | chroma74 | 0 - uc8151 EPD controller |

