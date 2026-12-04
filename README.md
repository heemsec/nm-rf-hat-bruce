# nm-rf-hat-bruce

Build notes for an RF multitool: an NMTech **NM-RF-HAT V1.0** on an **NMMiner CYD (ESP32-2432S028)**, running Bruce firmware.

## Hardware

| Part | Detail |
|---|---|
| Main board | NMMiner CYD, ESP32-2432S028 (touch LCD) |
| RF hat | NM-RF-HAT V1.0 |
| Radios/IO | CC1101 sub-GHz, nRF24, PN532 NFC/RFID, IR, 433 MHz OOK, GPS module |
| Firmware | Bruce (shipped pre-installed) |

## Goals

- Learn how sub-GHz, 2.4 GHz, NFC and IR protocols behave on hardware you own.
- Document wiring, firmware setup and what each module can do.

## Status

- [x] Hardware acquired and assembled (hat wired to the CYD, both SMA antennas attached)
- [x] Bruce boots and the menus work (Wi-Fi menu, SD app catalog)
- [x] IR Read decodes a remote (Samsung32, 32 bits)
- [ ] Verify the remaining modules are detected (CC1101, nRF24, PN532, GPS)
- [ ] Record pin mapping and any firmware config used
- [ ] Capture and analyze signals from your own devices only
- [ ] A short write-up per module

## Docs

- [docs/build-log.md](docs/build-log.md)
- [NOTES.md](NOTES.md)

## Legal and ethics

Use only on devices, tags and networks you own or are authorized to test. Transmitting on some frequencies is regulated; check the rules in your jurisdiction before transmitting. This repo documents the build, not attacks on third-party systems.
