# SQ-MB — nRF54L15 + SX1262 LoRa® Main Board

Official release page for the **SQ-MB** development board by Guineatech (product line: Siliqs).

![SQ-MB](images/sqmb_photo.png)

The SQ-MB is the main board of the Siliqs nRF54L15 product family:

- Nordic **nRF54L15** (Arm Cortex-M33, 128 MHz, Bluetooth® LE, on-board chip antenna)
- Semtech **SX1262** LoRa transceiver with a Skyworks **SE2435L** PA / LNA front end and a 32 MHz TCXO. RF matching is tuned for 920 – 925 MHz.
- Nordic **nPM1300** PMIC: Li-ion charging, ship mode (0.42 µA), System OFF 2.0 µA (measured on Rev A)
- USB-C 5 V (power only), 9 – 24 V DC input, RS485 with surge protection, 4 opto-isolated inputs, 2 PhotoMOS outputs, 1 analogue input, GNSS header, SWD header
- 54.0 × 44.5 mm, 6-layer PCB

> **Status:** hardware Rev B, preliminary documentation (Rev 0.2). Values marked TBC in the datasheet are not yet confirmed.

## Contents

| Path | Description |
|---|---|
| [`docs/SQ-MB_Datasheet.pdf`](docs/SQ-MB_Datasheet.pdf) | Datasheet (English), Rev 0.2 |
| [`docs/SQ-MB_Datasheet_zh-TW.pdf`](docs/SQ-MB_Datasheet_zh-TW.pdf) | Datasheet (Traditional Chinese), Rev 0.2 |
| [`hardware/SQ-MB_RevB_Schematic_2026-11-30.pdf`](hardware/SQ-MB_RevB_Schematic_2026-11-30.pdf) | Schematic, hardware Rev B (the title block reads "SQ-MBv2 Rev B"). Component values are not shown. |
| [`images/sqmb_layout.png`](images/sqmb_layout.png) | Board layout and main connectors |
| [`images/sqmb_pinout.png`](images/sqmb_pinout.png) | Pin assignment (U8, U18, CN2, U16) |
| Releases | Firmware images and release notes (coming) |

![Board layout](images/sqmb_layout.png)

## Pin assignment

![SQ-MB pin assignment](images/sqmb_pinout.png)

U8 (External HEAD, 8-pin) and U18 (I/O, 10-pin) are the 2.54 mm sockets on the bottom tab; CN2 is the 1.25 mm GNSS header; U16 is the 1.25 mm SWD header. MCU pins are for hardware Rev B. See section 3.2 of the datasheet for I/O characteristics.

## Getting started

1. Fit the LoRa antenna to ANT1 before any LoRa transmission.
2. Power the board from USB-C (5 V) or a 1-cell Li-ion battery. The nRF54L15 has no USB, so USB-C supplies power only.
3. Check that the firmware region matches your country, and set the TX power within the regional limit.
4. Update firmware over BLE with a phone app that supports MCUmgr (SMP), or flash it over SWD.

See section 4 of the datasheet for the bootloader and image signing.

## Availability

- **United States:** evaluation kit for developers. Coming soon on Tindie.
- **Taiwan:** NCC approval is in preparation. The board is not offered for sale in Taiwan until it is approved.
- **Other regions:** not offered at this time.

## Regulatory information

The SQ-MB uses discrete RF circuitry, not a certified radio module. It has no FCC ID and no NCC approval yet.

**For evaluation only; not FCC approved for resale.**

FCC NOTICE: This kit is designed to allow: (1) Product developers to evaluate electronic components, circuitry, or software associated with the kit to determine whether to incorporate such items in a finished product and (2) Software developers to write software applications for use with the end product. This kit is not a finished product and when assembled may not be resold or otherwise marketed unless all required FCC equipment authorizations are first obtained. Operation is subject to the condition that this product not cause harmful interference to licensed radio stations and that this product accept harmful interference. Unless the assembled kit is designed to operate under part 15, part 18 or part 95 of this chapter, the operator of the kit must operate under the authority of an FCC license holder or must secure an experimental authorization under part 5 of this chapter.

Anyone operating the board must follow local radio regulations. Type approval of an end product that uses the SQ-MB is the integrator's responsibility.

## Copyright

© Guineatech. All rights reserved. Siliqs is a product line of Guineatech. The documents in this repository may be downloaded and printed for non-commercial use. Any commercial use, including copying, redistribution or reproduction, requires written permission. See [LICENSE](LICENSE).

LoRa® is a registered trademark of Semtech Corporation. Bluetooth® is a registered trademark of Bluetooth SIG, Inc. Nordic Semiconductor and nRF are trademarks of Nordic Semiconductor ASA.

## Contact

- Web: https://siliqs.net
- Email: support@siliqs.net
