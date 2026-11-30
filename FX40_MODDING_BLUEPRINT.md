# Panasonic Lumix DMC-FX40 / DMC-FX48 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FX40 / DMC-FX48
- **SoC / CPU**: Venus Engine V (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `FX40_110.bin` (v1.10, `10028544` bytes / `0x990600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `ee24665993689efaf5fdde837d2f8f41` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `1e36aeb45edf142311acdc9e04f3c85a30fe41932cf368d349f1f070f3022a14`
- **SDRAM Load Address (VMA)**: `0x77900000`
- **Ghidra 12.2 C Decompilation**: **6 917 functions** (**99.99% clean**, 297 293 lines, 7.22 MB) in `decompiled/fx40_program_all.c`

---

## 2. Partition Table (13 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x480000` (4608 KB) | `0x00010000` |
| `02` | `storage` | `0x484600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x484600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x486600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x488600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x48b600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x490600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `osdover` | `0x4a0600` | `0x240000` (2304 KB) | `0x00620000` |
| `09` | `osddata` | `0x6e0600` | `0x280000` (2560 KB) | `0x00860000` |
| `10` | `ninsho_demo` | `0x960600` | `0x10000` (64 KB) | `0x0110c000` |
| `11` | `ninsho_fc1` | `0x970600` | `0x4000` (16 KB) | `0x0111c000` |
| `12` | `ninsho_fc2` | `0x974600` | `0x1c000` (112 KB) | `0x01120000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FX40 v1.10 ===
Partitions: 13
Program VMA (detected): 0x77900000
Free Code Cave (0xFF) : 0x44f32c..0x47ffff (195.2 KB)
  DMC-          -> 0xff10:"DMC-FX40"
  .upd          -> 0x226cfd:"A:\\FX40e.upd", 0x226d09:"A:\\FX40.upd"
  .AHX          -> 0x234ccd:"w\\FX40.AHX", 0x234cd8:"\\FX40E.AHX"
  FIRMWARE.BIN  -> 0x26da4d:"B:\\FIRMWARE.BIN", 0x26da5d:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x26da2f:"B:\\ROMDATA.BIN", 0x26da3e:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x26d8df:"B:\\SETUP.ADJ", 0x26d8ed:"A:\\SETUP.ADJ", 0x26da13:"wB:\\SETUP.ADJ"
  .RW2          -> 0x26dbe2:".RW2", 0x26f934:".RW2"
  .RAW          -> 0x26dbe8:".RAW", 0x26f92e:".RAW"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xb58fa
```
