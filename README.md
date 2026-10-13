# NWPi - NumWorks Pi Power Module

Power module PCB for running a Raspberry Pi Zero inside a NumWorks calculator.

![Assembled PCB](images/pcb-assembled-top.jpg)

## Specs
- **Input:** USB 5V 1A
- **Battery:** 3.7V LiPo (TP4056 charger, 600mA)
- **Output:** 5V 1.5A (SX1308 boost)
- **Size:** 19 × 20.5mm

## Components
- TP4056 - LiPo charger IC
- SX1308 - Boost converter
- SS34 - Schottky diode
- 4.7µH inductor

## Files
- `nwpi.kicad_sch` - Schematic
- `nwpi.kicad_pcb` - PCB layout
- `production/` - Gerbers for JLCPCB

## Known issues
- **The Pi can't restart while USB is plugged in** (seen again 2026-10-13). The SX1308 boost and the SS34 have no output disconnect, so with the Pi "off" its 5 V rail still sits at VBAT − 0.3 V. While USB holds VBAT up, the Pi never gets a clean power cycle and doesn't boot. Unplug USB (and reset or re-enter the Pi app if needed): it then boots normally, with no under-voltage flag (`vcgencmd get_throttled` = `0x0`). This also bites after a remote reflash, which powers the Pi off and back on while the calculator is on USB. Fix for the next board revision: a load switch on PI_EN.
- **A marginal MOSI wire looks like a software fault** (seen 2026-10-13). Every protocol 2 header was rejected (`bad=` climbing in `nwpi-ctl stat`), the dumped headers were `FFFF`, `0000` or bit-shifted words, and the link worked at ≤ 1.5 MHz but failed at ≥ 2 MHz, all without the calculator being moved. Moving the wires fixed it. Reflow or re-route the MOSI wire (Pi GPIO10 to calculator PA7) if it comes back. To check a link without touching it, lower the clock with `echo 2000000 | sudo tee /sys/module/drm_spifb/parameters/spi_hz` (0 restores the device tree's 70 MHz): if the errors stop at a lower clock, the wiring is marginal.

## License
MIT
