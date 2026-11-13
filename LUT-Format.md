| Tag | SN | LUT table version | LUT label|
| - | -| :-: | - |
| BWY Chroma21  | JG10014896 | 4.2 | D18Y00010WY005_UC8154 21E4 |
| BWR Chroma29  | JA00029884 | 3.2 | v3EPD T14C22.4 UC 29E4 |
| BWR Chroma29 | JA10023278B | 4.2 | P15H01.06 EPD V4 UC 29E4|
| BWR Chroma29C | JA10740951C | 3.3 | D17R12101WX04G_UC8151d 29E41e |
| BWR Chroma42  | JC00002947  | 3.2 | P16Y00.63 V3 UC8176 42E4 |
| BWY Chroma42  | JH10005098  | 3.3 | v3EPD P15C28.4 UC 42E4 |
| BWR Chroma60  | JD00000725B | 2.3 | 8159v2EPD P15D02.00 UC 60E4 |
| BWR Chroma60  | JD10008956  | 3.3 | P17D01.06 V3 UC8159 60E4 |
| BWY Chroma60  | JJ10000122  | 3.3 | P17D01.06 V3 UC8159 60E4 |
| BWY Chroma74  | JM10261788B | 3.3 | D17Y02130WY05L_UC8159 74E42e |
| BWY Chroma74  | JM10525366C | 3.3 | D19Y10090WY06G_UC8159 74E42e |
| BWR Chroma74  | JL10422600  | 3.3 | D20R20031DPP0BE_V3 UC59 74E41f|

### Chroma 60 waveform script formats

The Chroma 60 ships with (at least) two waveform script formats, distinguished by
the 2-byte magic immediately after the `CE FA EF BE` marker at offset `0x2004` in
the factory script:

| Format | Magic (`0x2004`) | Script name | Example tags |
| - | :-: | - | - |
| 2.3 | `02 03` | `8159v2EPD P15D02.00 UC 60E4` | JD00000725B |
| 3.3 | `03 03` | `P17D01.06 V3 UC8159 60E4` | JD10008956, JJ10000122 |

**Notes:**

- The format is **not** tied to the JD0 / JD1 serial-number series.
- The BWR (JD) and BWY (JJ) panels carrying the `P17D01.06` 3.3 script are
  byte-identical — the same firmware and waveform drive both colours.
- The version shown in the LUT-Format table is read from these two magic bytes
  (`02 03` → 2.3, `03 03` → 3.3).