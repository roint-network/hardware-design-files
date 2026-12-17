# ROInt hardware design files

Open hardware for the **ROInt Node**: an ESP32 or ESP32-S3 board with one or two MQ gas sensors
(MQ-135 for air quality, MQ-3 for alcohol vapours) that signs and uploads its readings to
[ROInt.network](https://roint.network). The firmware is in
[roint-firmware](https://github.com/roint-network/roint-firmware).

**Status:** an experimental breadboard prototype, built from off-the-shelf modules. There is no
PCB yet. It reports raw ADC counts and ADC-pin millivolts, not calibrated gas concentrations, and
it is not a safety instrument.

## Reference breadboard build

![An MQ-135 module wired to a classic ESP32: VCC to a separate 5 V supply, AO through a 12 kΩ / 20 kΩ divider to GPIO 34, all grounds joined](breadboard/mq135-mq3-wiring.svg)

Parts: [breadboard/bom.csv](breadboard/bom.csv).

| Connection | Classic ESP32 | ESP32-S3 |
|---|---|---|
| Sensor 1 AO, through the divider | GPIO 34 | any of GPIO 1–10 |
| Sensor 2 AO, through the divider (optional) | GPIO 35 | any of GPIO 1–10 |
| Other supported ADC pins | GPIO 32, 33, 36, 39 | GPIO 1–10 |
| Sensor VCC | separate regulated 5 V supply | same |
| Sensor GND | joined to the supply's negative and the ESP32's GND | same |
| Sensor DOUT | not connected | same |

The divider for each sensor is 12 kΩ in series from AO to the ADC pin and 20 kΩ from the ADC pin
to GND, which brings a 5 V output down to about 3.1 V.

You usually don't need this page: the website's
[Join flow](https://roint.network/docs/quickstart) draws the wiring for your exact board, sensors
and pins, then flashes the firmware from the browser over USB.

## Before you power it

- Check your module's pin labels and datasheet. Breakouts differ in regulators, level shifting and
  output range. Don't connect an unknown output straight to an ESP32 pin, and don't add a second
  divider to an output that is already limited to 3.3 V.
- Measure the ADC pin before connecting it: it must stay at or below 3.3 V.
- Power the sensor heaters from their own 5 V supply, sized for their current, and give them the
  manufacturer's warm-up time.
- Installing the firmware erases whatever the board runs now.

More detail: [roint.network/docs/hardware](https://roint.network/docs/hardware).

## Planned

A reference PCB with temperature and humidity sensing (BME688), designed in KiCad. See the
[roadmap](https://github.com/roint-network/docs/blob/main/handbook/12-roadmap.md). Contributions
of open designs are welcome; see
[CONTRIBUTING.md](https://github.com/roint-network/.github/blob/main/CONTRIBUTING.md).

## Licence

MIT, see [LICENSE](LICENSE). Board files may move to the CERN Open Hardware Licence when the first
PCB design is published.
