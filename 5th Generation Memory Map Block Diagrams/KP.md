# Pentax KP (PRIME IV), firmware 1.31

Notes for [KP.jpg](KP.jpg), the first 5th generation body here. The numbers come from published notes, listed at the
end. The firmware was not unpacked again for this page.

How each fact is known:

- **code**: read in the disassembled firmware
- **emulator**: seen when the firmware runs in QEMU
- **camera**: read from a real KP
- **guess**: fits the rest, not shown

## Processors

| Part | What it does | Known from |
|---|---|---|
| Main chip, core 0 ("DspCore") | Menus, display, live view, image pipeline, JPEG, movie, files, Wi-Fi | code |
| Main chip, core 1 ("CpuCore") | Phase-detection AF, lens, metering, shake reduction, keys, flash, power | code |
| PPU, a separate chip | Between sensor and main chip: black level, gain, noise reduction, defect pixels. Maker unknown | code |
| Renesas RX113 | Power and I/O. Switches the main chip on | code |

Each core runs its own image with its own copy of Fujitsu's REALOS. The main chip is a Fujitsu/Socionext Milbeaut,
probably an M-7M (guess, from "M7M" in build paths of the related K-1 II). Most notes call the cores Cortex-A9; pentax-rom finds
Cortex-A5 more likely.

## The PPU, and how it is controlled (code)

The PPU is a fixed-function block. The main chip only configures it; it cannot be given new code or an arbitrary
picture to process.

- Its only image input is the physical sensor link (`PPU_SLVS-EC RX`, `PPU_MIPI`, `PPU_LVDSRX`); its only image
  output (`PPU_LVDSTX`, "Output SubLvds") goes to the main chip. There is no path that feeds a stored frame into the
  PPU and reads the result back, so it is not a memory-to-memory image engine.
- Every sub-block (ISP, SDP defect table, PDSP, the SLVS/MIPI/sub-LVDS links, AE wave-detect) is driven the same way:
  each driver keeps a shadow register image in RAM and flushes the whole image to the chip as one SPI transfer with
  DMA, behind an 8-byte header. The payloads are register and table images of a few KB at most (PDSP 0x8A2 bytes, the
  SDP table up to 0xC000 bytes), never an image frame.
- No code is downloaded to the chip, and the update file holds no PPU firmware. The only free-form access is the
  factory debug read/write of single PPU registers over the same SPI driver.

The main chip's own image unit (IIP, `0x20080000`) is the block that does memory-to-memory work (scaling, curves,
matrices); it has no 3D look-up table.

### The PDSP sub-block (code)

PDSP is a spatial stage inside the PPU, driven by `PPUControlPdspRegDriver` and `PDSPTuningService`. Its whole state is
a 0x8A2-byte register image that is filled from one parameter block in three parts and then flushed in a single SPI
transfer (a mesh-only fast path exists for small updates):

| Part | Shape |
|---|---|
| Filter | 5 header values, a 9-tap and a 32-tap coefficient set |
| Mesh | enable flags, 4 header values, then a 600-entry grid |
| Pos (position) | 3 header values, a 16 x 13 table, and a 256-entry coefficient table |

It is re-flushed about twice per live-view half-press, exposes a readable `AFADSET` ("AF A/D set") register, and has a
`DISABLE_PPU_PDSP` debug switch. A mesh grid with a position table and resampling filters, re-tuned during focusing on
the sensor side, reads as a position-dependent spatial warp / resampling stage tied to the AF windows. The layout is
confirmed; the exact purpose is a guess.

## RAM: 1 GB at 0x40000000-0x7FFFFFFF

The size is from the page table of a real KP. The pool limits are from the firmware's pool table and emulator runs.

| Range | Size | Content |
|---|---|---|
| `0x40000000-0x402FFFFF` | 3 MB | Core 1 image |
| `0x40300000-0x412FFFFF` | 16 MB | Core 0 image and its data; reset entry `0x40300000` |
| `0x41300000-0x413FFFFF` | 1 MB | Shared by both cores |
| `0x41400000-0x4291FFFF` | 21.1 MB | Not broken down here |
| `0x42920000-0x42A1FFFF` | 1 MB | Pool SYSTEM |
| `0x42A20000-0x4321FFFF` | 8 MB | Pool NEWOPERATOR |
| `0x43220000-0x4329FFFF` | 0.5 MB | Pool AUDIO |
| `0x432A0000-0x4361FFFF` | 3.5 MB | Pool FILE |
| `0x43620000-0x4369FFFF` | 0.5 MB | Pool USB |
| `0x436A0000-0x43F9FFFF` | 9 MB | Pool WLAN |
| `0x43FA0000-0x4479FFFF` | 8 MB | Pool CAPTURERECIPE |
| `0x447A0000-0x44B9FFFF` | 4 MB | Pool FACEDETECT |
| `0x44BA0000-0x44C9FFFF` | 1 MB | Pool IQ |
| `0x44CA0000-0x44CBFFFF` | 128 KB | Pool PPU |
| `0x44CC0000-0x7FF9FFFF` | 946.9 MB | Pool IMAGE: live view, capture and movie buffers |
| `0x7FFA0000-0x7FFFFFFF` | 384 KB | Not broken down here |

There is no fixed split into "raw buffer" and "live view buffer": both come out of the IMAGE pool when needed.

## Other addresses

| Address | What |
|---|---|
| `0x01000000` | On-chip RAM, 1 MB: page table, vectors, exception stacks |
| `0x20060000` / `0x20062000` / `0x200A0000` | B2Y (raw to colour) / ELA (noise extraction) / SPR (noise reduction) |
| `0x20080000` | IZA / IIP: scaling, curves, matrices |
| `0xD0000000` | Boot mode pins |
| `0xF8100000` / `0xF8102000` | ARM private registers / PL310 L2 cache controller, 128 KB |

## Flash and boot

The flash is NAND, in blocks of 128 KiB. The firmware is stored compressed and does not run from flash.

| NAND | Content |
|---|---|
| Block 0 | Header `FUJITSU!` and two block tables |
| Blocks 1-128 | 16 MiB: file bytes `0x200` to `0x1000200`, as they are in the update file |
| Drive `A:` | Resource files |
| Drives `B:`, `E:` | Settings and calibration. A user update does not write them |

The chip's boot ROM reads block 0, has the hardware unpack blocks 1-128 to `0x40000000`, and jumps to `0x40300000`.
There is no second-stage loader in flash.

## Update file `fwdc232b.bin`, 0x1201610 bytes, little endian

| Offset | Content |
|---|---|
| `0x0000000` | Header, `0x200` bytes; project number 581 at `0x18` |
| `0x0000200` | Main firmware, compressed (RELC, an LZ variant) |
| `0x07E0200` | RX113 image, compressed |
| `0x0800200` | Resources: icons, fonts, sounds, languages |
| `0x1201600` | Marker `0x02450245`, `0xA55A5AA5`, zero, checksum word |

All 32-bit words add up to 0. There is no signature and no encryption.

## Where the sources differ

- **Core type:** Cortex-A9 or Cortex-A5, see above. Not settled.
- **RAM size:** the pentax-rom map shows 2 GB (`0x40000000-0xBFFFFFFF`), but that is the K-1 II. The KP has 1 GB.
- **Start of core 0's image:** `0x40300000` on the KP, `0x40200000` on the K-1 II. Addresses do not carry over.

## Sources

- [t6n55-bot/kp-fw](https://github.com/t6n55-bot/kp-fw): processors, PPU, caches, boot, flash and update file
- [sinu0/pentax-kp-fw](https://github.com/sinu0/pentax-kp-fw): RAM size and pools (`docs/stage4-stage6.md`,
  `docs/mmio.md`), and the base of much of the file format work
- [hcarvalhoalves/pentax-rom](https://github.com/hcarvalhoalves/pentax-rom): K-1 II map used for comparison
