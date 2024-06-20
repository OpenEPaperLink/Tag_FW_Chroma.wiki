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

| First 2 Letters<br>of TAG SN | Model | First 4 bytes<br>of MAC Adr | OTA filename |
| :-: | - | - | - |
| JA | BWR Chroma 29 BWR| 0x44 0x65 0x09 0x00 | chroma29 |
| JC | BWR Chroma 42 BWR| 0x44 0x65 0x09 0x02 | chroma42 |
| JH | BWY Chroma 42 BWY| 0x44 0x65 0x29 0x07 | chroma42_8176 |
| JM | BWY Chroma 74 BWY| 0x44 0x65 0x09 0x0c | chroma74 |