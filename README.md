# Smoke Alarm

> A circular photoelectric smoke alarm PCB built around the RE46C140E16F detector IC. It uses an IR emitter/detector pair inside a 3D-printed optical chamber, with a buzzer and a test button. Designed in KiCad.

`PROJ-12 · PCB · Embedded · 2026`

**Tags:** `PCB` · `Embedded`

![Smoke Alarm](images/smoke-alarm-3d-chamber.png)

- **Type:** PCB design
- **Board:** Circular, ≈74 mm
- **Detector:** RE46C140E16F
- **Tool:** KiCad 10
- **Status:** Designed

## What it is

A two-layer circular board for a photoelectric smoke alarm. The RE46C140E16F handles the detection logic and alarm output, while a BPW40 phototransistor and an IR LED sit inside the optical chamber to sense smoke. A buzzer, status LED, test button, and 9 V battery complete the build.

> // the optical chamber is a separate Fusion 360 model, used here for the 3D view.

## The schematic

The circuit is built around the RE46C140E16F, with the IR LED driven through a transistor and the phototransistor feeding the detector input. The horn output drives the buzzer, and the push button provides the test function.

![KiCad schematic of the smoke alarm](images/smoke-alarm-schematic.png)

*FIG 1: KiCad schematic. RE46C140E16F with the optical sensor pair, buzzer, and test button.*

## The board

The PCB is a 74 mm circle with the sensor pair grouped in the centre so the optical chamber can sit over them. The battery, buzzer, and switch sit around the edge.

![KiCad PCB layout of the smoke alarm](images/smoke-alarm-pcb.png)

*FIG 2: PCB layout. Circular 2-layer board with the optical chamber footprint in the middle.*

## 3D view

The 3D render places the optical chamber over the sensor pair. The chamber model is on GitHub too.

![3D render of the smoke alarm PCB](images/smoke-alarm-3d-front.png)

*FIG 3: Board on its own.*

![3D render of the smoke alarm PCB with the optical chamber](images/smoke-alarm-3d-chamber.png)

*FIG 4: With the optical chamber fitted.*

## The files

The KiCad project is on GitHub. Open it in KiCad 10 to view the schematic, board, or 3D model.

## Specifications

**Board**
- **Shape:** Circular
- **Diameter:** ≈ 74 mm
- **Layers:** 2
- **CAD:** KiCad 10

**Circuit**
- **Detector IC:** RE46C140E16F
- **Sensor:** BPW40 + IR LED
- **Output:** Buzzer
- **Power:** 9 V battery

**3D model**
- [Optical chamber](https://github.com/Madarakante/optical-chamber)

## Files
| File | Description |
| --- | --- |
| `.gitignore` | Git ignore rules |
| `README.md` | This file |
| `Smoke Alarm.kicad_pcb` | PCB layout |
| `Smoke Alarm.kicad_prl` | Local editor settings |
| `Smoke Alarm.kicad_pro` | KiCad project |
| `Smoke Alarm.kicad_sch` | Schematic |

---

*Source files for this project. The files in this repository are the source of truth — open them in the tool listed above to inspect or edit the design.*
