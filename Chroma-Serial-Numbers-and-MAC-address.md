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
| JH | BWY Chroma 42 |
| JL | BWR Chroma 74 |
| JM | BWY Chroma 74 |
| KA | BW Aura 29 |
| ME | Chroma 29 | CC1310 SOC |
| MJ | Chroma 21 | CC1310 SOC |
| MS | Chroma 74H+ | CC1310 SOC |

The first digit appears it indicate if the TAG includes hardware support
for disconnecting power from the EPD when it is not being used.

| Digit | EPD power disconnect |
|-|-|
| 0 | No |
| 1 | Yes |

The next 7 digits are an unique per tag identifier.

The last character seems to indicate the version of the RF protocol spoken
by the display.

The SN is programmed into the SPI flash during manufacture with the possible
exception of the last character.

Since the OEPL uses the 8 byte extended address specified by [IEEE 802.15.4](https://github.com/fanqh/document/blob/master/802.15.4-2006.pdf) 
and the serial number is only 6 bytes the most significant 2 bytes of the
extended address are fixed (0x44 0x67).


