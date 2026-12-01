# Panasonic Lumix DMC-FX40 / DMC-FX48 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (6 917 functions / 297 293 lines of C)** for the **Panasonic Lumix DMC-FX40 / DMC-FX48** (Venus Engine V (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `ee24665993689efaf5fdde837d2f8f41`.
  - Roundtrip verified: `SHA-256 = 1e36aeb45edf142311acdc9e04f3c85a30fe41932cf368d349f1f070f3022a14`.
- **Full C Decompilation Included (`decompiled/fx40_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77900000`** (`mn10300:LE:32:default`).
  - **6 917 functions** decompiled (**99.99% clean**, **297 293 lines of C**, ~7.22 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 13 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/fx40_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77900000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 13 extracted partitions + `partitions.json` |
| `FX40_110.bin` / `FX40_110_DECRYPTED.bin` | Official & decrypted v1.10 firmware images |
| `FX40_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FX40_110.bin
node lumix_fw_tool.mjs decrypt FX40_110.bin FX40_110_DECRYPTED.bin
node lumix_fw_tool.mjs scan FX40_110_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FX40_110_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FX40_110_DECRYPTED.bin decrypted_partitions FX40_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FX40_MOD_DEC.bin FX40_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin fx40_program.elf auto
```
