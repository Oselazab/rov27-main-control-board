# ROV27 MATE ROV Main Control Board

I designed the complete PCB in EasyEDA Pro for a MATE competition ROV. It combines eight bidirectional thruster channels, an ESP32 controller, and interfaces for orientation, pressure, and depth sensors.

![Angled EasyEDA render of ROV27 PCB8](rov27-pcb8.png)

## Design rationale

- The eight driver circuits repeat the same topology, making channels easier to compare during design review and bring-up. Their connectors sit along the PCB perimeter so the thruster wiring can approach from the edge.
- An I²C PWM expander supplies 16 direction-control signals across the eight thruster channels, reducing the number of ESP32 pins needed. The USB-C programming and sensor interfaces are grouped on the opposite side of the board.

**Status:** Designed and unbuilt. Hardware validation is pending.
