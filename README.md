# fujifilm-xq1-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm XQ1** (`FPUPDATE.DAT`, v1.33).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **XQ1** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v1.33, 41.55 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `c15f1b9cefdae73019af724de509f3a5007a59ec1bba78952d6d6573b7930e41` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x680400` | `0x6d4a58` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x2e025c.bin` | `0x2e025c` | 32-bit | `0xc83560` | `0xdee048` | 1 | `decompiled/stream_01_0x2e025c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
