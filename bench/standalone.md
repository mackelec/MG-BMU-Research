# Standalone BMU operation
![Bench wiring](../diagrams/standalone.svg)

## Actual bench setup — 29 November 2026

![Standalone BMU bench setup with Raspberry Pi 4 and CandleCAN adapter](../photos/BMU/standalone-bench-setup.jpg)

*Owner photograph, cropped for clarity and stripped of metadata. Raspberry Pi 4 is to the right of the BMU; the CandleCAN USB adapter is in the illuminated green enclosure in the foreground.*

| Equipment | Role |
|---|---|
| Raspberry Pi 4 | GPIO JTAG interface (owner identification) |
| CandleCAN USB adapter | PTCAN interface, reported 500 kbit/s (owner identification) |
| Siglent SPD1305X | Low-voltage bench supply |
| MG ZS EV LFP BMU | Isolated board under investigation |

The supply display shows a 13.000 V setpoint, 0.500 A current limit, 12.999 V output, 0.146 A output current and 1.898 W output power in constant-voltage mode. This is a photographed operating point, not a measured current range. The photograph does not independently verify pin assignments or CAN bitrate. Earlier Raspberry Pi 3 tests are separate from this photographed Pi 4 setup.


Owner reports both wake inputs tied together through **one common 1 kΩ resistor to 12 V**, PTCAN connected, HCAN omitted due to crowded individual pin sockets. Red LED blinking and CAN activity observed. Earlier chat records the following setup; original logs and connector orientation must be checked before reproducing.

| Pin | Function | Reported connection |
|---|---|---|
| J1-6 | KL30 | Main supply, reported 13 V |
| J1-24 | GND | Supply negative |
| J1-2 | OBC wake | Shared 1 kΩ to 12 V |
| J1-14 | Vehicle wake | Shared 1 kΩ to 12 V |
| J2-8 | PTCAN-H | CAN H |
| J2-9 | PTCAN-L | CAN L |
| J2-10/11 | HCAN | Not connected |

Earlier chat reports 500 mA current limit, ~135 mA operation, 500 kbit/s CAN, 11 distinct IDs and acknowledgements; original logs not checked. Neither wake input has been tested individually in this release. Earlier chat mentioned an HVIL link, but S72 identifies J2-2 as source and J2-26 as return (not J2-6). Actual bench link is unverified; **no interlock bridging instruction is included**. No power supplied via JTAG. Isolated BMU only.
