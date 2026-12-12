# IAQ Monitor

- Open [firmware](firmware/) in PlatformIO for the ESP-IDF application. From that directory, run `pio test -e native` and `pio run -e esp32dev`.
- Create the KiCad project in [hardware](hardware/). Keep custom libraries in `hardware/footprints/` and `hardware/symbols/`. Save generated fabrication files in `hardware/exports/`.
- Keep enclosure CAD in [mechanical/enclosure](mechanical/enclosure/).
- See [release history and compatibility](docs/hardware-revisions.md) for versioning.

Firmware paths in earlier design notes are relative to `firmware/`.
