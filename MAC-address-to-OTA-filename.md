## MAC address to OTA filename

The Chroma series of tags encode enough information into the first 4 bytes of 
the MAC address for the AP to determine the basename of the appropriate OTA 
file for the tag.

Since the OEPL uses the 8 byte extended address specified by [IEEE 802.15.4](https://github.com/fanqh/document/blob/master/802.15.4-2006.pdf) 
and the serial number is only 6 bytes the most significant 2 bytes of the
extended address are fixed (0x44 0x67).

The third byte of the extended address is set to the first byte of the SN
minus an ASCII 'A' (0x41) resulting in a maximum value of 'Z' - 'A' or 0x1a.

This leaves the MSB 3 bits of the byte for use as a "hardware variant" to
distinguish firmware variations.  The first version of the tag which
OELP firmware is ported to is assigned variation 0, the second is assigned
variation 1, etc.

| Model | SN format |  First 4 bytes<br>of MAC Adr | OTA filename | Variant |
| - | - | - | - |-|
| BWR Chroma 29|JAxxxxxxxxB |  0x44 0x67 0x09 0x00 | chroma29 |0 - uc8154 EPD controller |
| BWR Chroma 29|JA1xxxxxxxC |  0x44 0x67 0x29 0x00 | chroma29_8151 |1 - uc8151d EPD controller |
| BWR Chroma 42|JCxxxxxxxxB|  0x44 0x67 0x09 0x02 | chroma42 | 0 - Dual uc8154 EPD controllers |
| BWY Chroma 42|JH1xxxxxxxB|  0x44 0x67 0x29 0x02 | chroma42_8176 | 1 - uc8176 EPD controller |
| BWY Chroma 74|JMxxxxxxxxB |  0x44 0x67 0x09 0x0c | chroma74 | 0 - uc8151 EPD controller |

