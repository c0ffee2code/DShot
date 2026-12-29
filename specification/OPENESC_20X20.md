# OpenESC-20x20: hardware, and vendor defaults as read from the ESCs

The second bench ESC (OpenESC-20x20, by OpenDrone / incutec) as it came from the vendor: identity, stored settings, and the hardware facts this
project uses. This page is the vendor's state only and stays as recorded, like `KM55A2.md` for the other bench ESC; what it runs now is in the top-level README's
Hardware table. The board is open source, so
its hardware is quoted from the design files and its firmware from the source, not inferred.

**Recorded 2026-12-29**, through the ESC buddy (`tools/esc_buddy/`), no writes, all four ESCs on GPIO 6-9: settings at 19:35 and, after a power
cycle, at 19:46 CET (byte-for-byte identical, and the four ESCs identical to each other); the firmware of each ESC dumped in the same session.

**Sources (permalinks):**
- Board: [`OpenDrone-hw/OpenESC-20x20` @ `03c0dd1e`][repo], and tag `rev3.1` (`b7cf1664`), our board's revision ([R-008](REFERENCES.md)). The latest release is rev3.4
- Shipped firmware: [`OpenDrone-hw/AM32` @ `5f8978ee`][fork], branch `feat/openesc-20-target` ([R-009](REFERENCES.md))
- [`am32-firmware/AM32`][am32] @ `v2.22` (`3863f9df`) and `v2.21` (`6b3ef3d1`); [`am32-firmware/AM32-bootloader` @ `v17.0.0`][bl] (`91f2ce60`)

## Identity

| What | Value | Source |
|------|-------|--------|
| Board | OpenESC-20x20, a 4-in-1: four separate MCUs, one per motor | [`README.md`][readme] |
| Board revision | **rev3.1** (released 2026-08-14), 31.2 x 33.0 mm | owner, 2026-12-29 (the ESC cannot report it); [`README.md` at rev3.1][readme31] |
| Firmware target | `OPENESC_20_F421` (hardware group AT_B, comparator group AT_045, dead time 60) | file name read from each ESC; [`Inc/targets.h`][fork-target] |
| Firmware version | **AM32 2.21**, OpenDrone's fork | settings block bytes 3-4; checksum below |
| MCU | AT32F421G8U7; bootloader signature `0x1F06` | board file; device info |
| Settings layout | EEPROM layout version 4 | settings block byte 1 |
| Bootloader | version 17, input pin **PB4**, device-info protocol `0x02` | settings block byte 2; device info `34 37 31 14 1F 06 06 02 30` |

**The firmware image** (application area 0x1000..0x7BFF): all four ESCs hold the image OpenDrone publishes for production, SHA-256
`24ed68c8d0e6eb3b9f0f0cd3713cb08397a805cf9a2450d9254d818c457c3b66`, the value in [`hardware/flash_openesc20.sh`][flash]. The fork's source is
AM32 2.21 plus this target's nine lines in `Inc/targets.h` and a documentation file; nothing else differs. That the published image was built from that source is the vendor's
statement, not checked by a build.

**The same board target in AM32 itself:** the official repository has `OPENESC_20_F421` in 2.22 ([`Inc/targets.h#L2249-L2257`][am32-target]) and
not in 2.21. It differs from the fork's in two ways: it defines `NO_VOLTAGE_SENSE` and `NO_CURRENT_SENSE`, and it leaves out
`USE_SERIAL_TELEMETRY`. The vendor names 2.21 as the newest version it has tested and 2.22 as the release to update to.

## Hardware

From the design files of rev3.1. The signal, MCU and connector wiring is read from the board file's net list and is the same in rev3.3.1 and rev3.4; the
current-sense amplifier's input is not (below).

| What | Value |
|------|-------|
| Supply | 2-6S; no BEC; 40 A continuous per channel (vendor's figures; see "Supply range" and "Current and heat") |
| Power-up | the vendor requires the supplied 470 uF 35 V low-ESR capacitor across the battery pads |
| Input clamp | none: the TVS diodes were removed in rev3 ([release notes][rev3]) |
| Gate driver | NSG2065Q per channel, from a 10 V buck regulator; 15 ohm gate resistors |
| MOSFETs | 6 x DOY180N03T per channel, 30 V |
| Signal line | connector pin -> 220 ohm -> PB4 of that channel's MCU |
| Current sense | one for the whole board: 0.2 mohm shunt, INA186 (100 V/V), nominally 20 mV/A on connector pin 3. **Not usable on rev3.1** (below) |

**8-pin connector (JST-SH)**, also broken out as solder pads:

| Pin | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|-----|---|---|---|---|---|---|---|---|
| Net | battery + (after the shunt) | GND | current, analog | not connected | M1 | M2 | M3 | M4 |

**Pin 1 carries battery voltage**: it must never reach a Pico pin. Pin 4, the telemetry pin of the Betaflight pinout, is connected to nothing, and so is the
pad marked `T`: telemetry comes only over the signal lines (bidirectional DShot).

**The MCUs cannot measure voltage or current.** No MCU pin is connected to the battery voltage or to the current signal, so on this board:

- AM32's low-voltage cutoffs and its current limit have no valid measurement behind them. Do not switch them on. The vendor leaves all of them off.
- Voltage and current in extended DShot telemetry are not measurements. Under 2.21 AM32 still converts whatever its open ADC pins read
  ([`Src/main.c#L2158-L2160`][main221-adc]); 2.22 sets both readings to 0 ([`Src/main.c#L2274-L2279`][main222-nosense]).
- The only current signal is the analog voltage on connector pin 3, and on this revision it is wrong.

**The current signal on pin 3 is unusable on rev3.1 below full throttle** (vendor's measurement, 2026-08-21, [`e5fa70d8`][bench]; not checked by us).
Against a current clamp it read 164 % too high at 15 % throttle, failed at 80 %, and was 11-12 % too high at 100 %. The vendor's cause: the amplifier's
inputs sit directly on the switching supply; no filter or firmware change corrects it. Rev3.2 added an input network for it
([`6d2174ba`][rev32]). The rev3.1 board file has the direct connection.

**Current and heat** (vendor's bench measurements, same commit, one board; not checked by us). The specification says 40 A continuous per channel, but
the vendor measured 30-34 A per channel, fan-cooled, partly extrapolated, and a board failed at about 40 A sustained: two MOSFETs desoldered while the
MCU read 161 C. The MCU's temperature reads about 50 C below the MOSFET joints. The temperature limit is off as shipped, so nothing on the board
protects the MOSFETs from heat; the vendor's note says it must be set per product.

**Supply range.** The vendor's documents at rev3.1 disagree: the README says 2-6S, the design notes say "6S only". The notes were changed to 2S-6S one
day after the release, with no change to the board ([`01e7a354`][supply]). The supply circuit is the same in the later revisions, for which the vendor
gives the one low-voltage limit: below about 10.2 V input the gate drivers' 10 V supply falls with the battery ([`README.md`][readme]).

## Stored settings (all four ESCs, as recorded above)

| Setting | Byte | Raw | Value |
|---------|------|-----|-------|
| Motor KV | 26 | 55 | **2220** (raw x 40 + 20) |
| Motor poles | 27 | 14 | **14** |
| Startup power | 25 | 100 | **100 %** |
| Minimum duty cycle | 6 | 4 | **2.0 %** |
| Ramp rate | 5 | 160 | 16 % duty per ms |
| Timing advance | 23 | 26 | **15 deg** (16 steps of 0.9375 deg, stored plus 10) |
| Auto timing advance | 47 | 0 | off |
| PWM frequency | 24 | 24 | 24 kHz |
| PWM type | 21 | 1 | variable |
| Complementary PWM | 20 | 1 | on |
| Stuck rotor protection | 22 | 1 | on |
| Stall protection | 29 | 0 | **off** |
| Sinusoidal startup | 19 | 0 | off (range 15 %, power 6 stored) |
| 3D mode (bi-direction) | 18 | 0 | off |
| Direction reversed | 17 | 0 | off |
| Brake on stop | 28 | 0 | off (active brake power 2 % stored) |
| Running brake level / brake strength | 42 / 41 | 10 / 10 | 10 / 10 |
| Temperature limit | 43 | 141 | disabled (valid 70-140) |
| Current limit | 44 | 102 | disabled (valid 1-100); P 100, I 0, D 50 stored |
| Low voltage cut off | 36 | 0 | off (3.00 V per cell and 5.0 V absolute stored) |
| Input type | 46 | 1 | DShot |
| Beeper volume | 30 | 5 | 5 |
| 30 ms interval telemetry | 31 | 0 | off |

Whole block (layout 4, 192 bytes): `0104110215a004000a64003202003531200000000101011a1864370e0000050080808032003200000f0a0a8d66060100` followed by 144
bytes of `ff`.

**These are the vendor's production defaults, unchanged.** With byte 2 set back from 17 to 1 the block has the SHA-256 the vendor publishes for its
settings image (`8e5cd69b...2b1fa6`, [`hardware/flash_openesc20.sh`][flash]). Byte 2 is the bootloader's own version stamp, which it writes after a
software reset ([`bootloader/main.c#L798-L814`][bl-stamp]).

**Bytes 14-16 are leftover text** (`35 31 20`, ASCII "51 "): the end of the firmware name that older layouts kept there. AM32 2.21 does not use
byte 14; 2.22 made it the demag compensation setting. The ESC buddy decodes by 2.22's layout and therefore shows "demag compensation 53 (unknown)".
2.22 replaces a value above 4 with 0, off ([`Src/main.c#L631-L633`][main222-demag]).

## Compared with the KM55A2 as shipped

Settings that differ between the two vendors' defaults; everything else in the table above holds the same value on both (`KM55A2.md`).

| | OpenESC-20x20 | KM55A2 |
|---|---|---|
| Firmware | AM32 2.21 | AM32 2.16 |
| Bootloader | 17 | 1 |
| Input type | DShot | auto |
| Minimum duty cycle | 2.0 % | no such setting in 2.16 (built in) |
| Ramp rate | 16 % duty per ms | no such setting in 2.16 (built in) |

## What this means

- KV and poles are generic values, not matched to the bench motors (BETAFPV LAVA 1104: 7200 KV, 12 magnets), as on the KM55A2 when it was new. What was
  changed to match: the top-level README's Hardware table.
- Both boards use the same MCU, input pin, hardware and comparator groups and dead time, but they are **different firmware targets**: each gets only the image
  with its own name. The ESC buddy refuses an image whose name differs from the one the ESC reports.
- `AM32.md` describes 2.22, not the shipped 2.21. Its section 1 (bootloader) was checked against version 17: `checkForSignal()` is identical.
- The ESC buddy reads, flashes (ADR-007, amendment 2026-12-29) and writes settings on this ESC.

**Motors:** all four ran on this ESC with the shipped 2.21 (owner, 2026-12-29; throttle, load and settings of that check not recorded here).

**Not measured on this ESC:** the DShot wire (reply delay, reply bit time, arming silence), arming time and start quality. The figures for these
in `KM55A2.md` and in the README's Operational Envelope were taken on the KM55A2.

[repo]: https://github.com/OpenDrone-hw/OpenESC-20x20/tree/03c0dd1e92cff5473167f600ee4bc2fdea89b130
[readme]: https://github.com/OpenDrone-hw/OpenESC-20x20/blob/03c0dd1e92cff5473167f600ee4bc2fdea89b130/README.md#specifications
[readme31]: https://github.com/OpenDrone-hw/OpenESC-20x20/blob/b7cf1664a0e2725bb732629c3d71e89fcb4d6cc8/README.md#specifications
[bench]: https://github.com/OpenDrone-hw/OpenESC-20x20/commit/e5fa70d859f0c3c9ebd42840cf32840ebaaf897f
[rev32]: https://github.com/OpenDrone-hw/OpenESC-20x20/commit/6d2174bab63cd8116ec91271dd0338cd4f645bc1
[supply]: https://github.com/OpenDrone-hw/OpenESC-20x20/commit/01e7a354060988c878893650b51c49ca433ac1df
[flash]: https://github.com/OpenDrone-hw/OpenESC-20x20/blob/03c0dd1e92cff5473167f600ee4bc2fdea89b130/hardware/flash_openesc20.sh
[rev3]: https://github.com/OpenDrone-hw/OpenESC-20x20/releases/tag/rev3
[fork]: https://github.com/OpenDrone-hw/AM32/tree/5f8978eeb618c14bb396af7ac049d2a5e7b5a508
[fork-target]: https://github.com/OpenDrone-hw/AM32/blob/5f8978eeb618c14bb396af7ac049d2a5e7b5a508/Inc/targets.h#L699-L706
[am32]: https://github.com/am32-firmware/AM32
[am32-target]: https://github.com/am32-firmware/AM32/blob/3863f9dfd9132cc0f6d42dce5dede49faa72c8ca/Inc/targets.h#L2249-L2257
[main221-adc]: https://github.com/am32-firmware/AM32/blob/6b3ef3d15228e8d70244bd6e3bd87c7eac939d6f/Src/main.c#L2158-L2160
[main222-nosense]: https://github.com/am32-firmware/AM32/blob/3863f9dfd9132cc0f6d42dce5dede49faa72c8ca/Src/main.c#L2274-L2279
[main222-demag]: https://github.com/am32-firmware/AM32/blob/3863f9dfd9132cc0f6d42dce5dede49faa72c8ca/Src/main.c#L631-L633
[bl]: https://github.com/am32-firmware/AM32-bootloader/tree/91f2ce60d4631f9abe4bd28c7562550cfe72fd8f
[bl-stamp]: https://github.com/am32-firmware/AM32-bootloader/blob/91f2ce60d4631f9abe4bd28c7562550cfe72fd8f/bootloader/main.c#L798-L814
