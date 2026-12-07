# ROV27 — MATE ROV Main Control Board

![ROV27 Cover Banner](assets/banner.png)

A custom **100 mm circular 2-layer PCB** designed in **EasyEDA Pro** to fit directly inside a cylindrical underwater ROV electronics enclosure. The board consolidates eight bidirectional thruster drive channels, an **ESP32-WROOM-32** controller with USB-C programming, a **PCA9685** 16-channel I²C PWM expander, regulated logic rails, and an I²C navigation/telemetry sensor suite onto a single compact carrier.

---

## Hardware Specifications

| Parameter | Specification |
| --- | --- |
| **EDA Tool** | EasyEDA Pro |
| **Board Outline** | 100 mm × 100 mm Circular (~7,850 mm²) |
| **Layer Stackup** | 2-Layer FR-4 (1.6 mm), 54 vias, 2,064 mm routed track length |
| **Routing & Parts** | 88 components (55 Top / 33 Bottom), 54 nets, **0 unrouted** |
| **Controller** | ESP32-WROOM-32 + CH340C USB-UART + USB-C (16-pin) + 2× MMBT3904 auto-boot |
| **Thruster Drive** | 8× RZ7886 bidirectional motor drivers + 8× P6KE15CA bidirectional TVS diodes |
| **PWM Expansion** | PCA9685 16-channel 12-bit I²C PWM expander + 22× 10 kΩ pull-down resistors |
| **Power Architecture** | XT60UPB-M input + XT30 POUT, 1.5KE15A main TVS, 2× 2200 µF bulk caps, LA1413 buck (22 µH, 1000 µF) + AMS1117-3.3 LDO |
| **Sensors & Telemetry** | BNO085 9-DOF IMU header, BME280 pressure/temp header, XH-4A external depth sensor port |
| **Validation Status** | Designed & fully routed (unbuilt; bench validation pending) |

---

## System Architecture

![ROV27 Hardware Block Diagram](assets/block-diagram.png)

---

## Key Design Decisions & DFM Highlights

- **Cylindrical Enclosure Packaging:** The 100 mm circular outline and perimeter-mounted `XT30UPB-M` thruster connectors allow clean radial harness routing inside a standard 4-inch ROV watertight tube, minimizing cable bend radius and assembly clutter.
- **High-Current Power Bus Ring:** A central `XT60UPB-M` power input feeds an exposed solder-mask-opened copper bus ring that distributes 12 V symmetrically to all eight `RZ7886` thruster stages, backed by `2× 2200 µF` Rubycon electrolytic bulk capacitors and per-channel `P6KE15CA` bidirectional TVS diodes to clamp inductive back-EMF spikes.
- **Pin-Efficient 16-Line Thruster Control:** Using a `PCA9685` I²C PWM expander generates all 16 direction/PWM signals (`FM1–8`, `BM1–8`) over two ESP32 I²C lines, freeing GPIOs while `10 kΩ` pull-downs prevent floating motor inputs during MCU boot.
- **Modular Channel Topology:** All eight thruster driver circuits share an identical schematic and layout topology to simplify design review, thermal comparison, and bring-up debugging.
- **Next-Revision Engineering Note:** Adding an inline reverse-polarity P-MOSFET (e.g., `AOD403` with Zener gate clamp) ahead of the main `1.5KE15A` TVS is planned for Rev 2 to protect against accidental battery reversal during wet-pit swaps.

---

## PCB Layout, 3D View & Schematic

### 3D Assembly View
![Angled EasyEDA 3D Render of ROV27 PCB8](rov27-pcb8.png)

### 2D Copper Layout (EasyEDA Pro)
![ROV27 2D PCB Layout](assets/pcb-2d.png)

### Motor Driving Units Schematic (Sheet 1 of 4)
![ROV27 Schematic](assets/schematic.png)
