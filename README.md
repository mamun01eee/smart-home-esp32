<p align="center"><img src="https://raw.githubusercontent.com/mamun01eee/mamun01eee/main/assets/banner.svg" width="100%" alt="Abdullah Al Mamun: Power Sector and Industrial Electrical"/></p>

![Smart Home with ESP32 cover](cover.png)

# Smart Home with ESP32

By [Abdullah Al Mamun](https://github.com/mamun01eee), Meherpur, Bangladesh. Live interactive diagrams: [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

![Smart Home with ESP32 diagram](diagrams/smart-home-esp32.svg)

## Overview

Microcontroller projects that sense, decide and switch: one sensor input, controller logic, then a relay contact switching the motor supply, with a flyback diode across the inductive load.

## Components and blocks

| Block | Rating / state | What it does |
| --- | --- |
| Sensor | ONE INPUT | Sensor input to the controller: the sense step of sense, decide, switch. |
| Arduino / ESP32 | DECIDE | Controller logic decides from the sensor input and drives the output through a driver stage. |
| Relay | COIL ON → NO CLOSES | Relay contact switches the separate load supply; contact rating checked for the load. |
| Motor | SWITCHED LOAD | Inductive load switched by the relay, with a flyback diode across it for protection. |

## Sequence and checks

- **Sense → decide → switch:** sensor input, controller logic, relay output: the same pattern as industrial control, at bench scale.
- **Electrical side first:** relay contact rating, flyback protection, clean fused low-voltage supply.
- **From diagram to prototype:** wiring diagram, code, bench test, working build.
- **Supporting skill:** sharpens testing and fault-finding instincts used in panel work.

**Tags:** Arduino, ESP32, Sensors, Relays

## Safety checks

- Isolate and prove dead before working on any live equipment.
- Verify ratings, protection settings and earthing before energising.
- Label every feeder and control wire so faults can be traced safely.

## Related

- All electrical projects: https://github.com/mamun01eee/electrical-projects
- Live portfolio: https://mamun01eee.github.io/abdullah-al-mamun-portfolio/
- GitHub profile: https://github.com/mamun01eee
- LinkedIn: https://www.linkedin.com/in/mamun01eee/
- Email: mamun01eee@gmail.com
