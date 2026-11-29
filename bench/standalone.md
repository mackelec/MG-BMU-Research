# Standalone BMU operation
![Bench wiring](../diagrams/standalone.svg)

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
