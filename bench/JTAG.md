# PCB debug header — JTAG / Nexus

Previously called J3 in bench notes; distinct from the manufacturer harness J3 contactor-control connector in S73.
![J3 logical pinout](../diagrams/J3.svg)
![Pi wiring](../diagrams/Pi-JTAG.svg)

Earlier bench setup used a QuadCAN Pi 3; Pi 4 uses equivalent 40-pin header numbering. Assignments below are reconstructed from chat, not revalidated against raw logs. Confirm physical pin-one orientation, reference voltage and GPIO state before connection.

| J3 pin | Signal | BCM GPIO | Pi physical pin |
|---|---|---|---|
| 1 | TDI | 13 | 33 |
| 3 | TDO | 19 | 35 |
| 5 | TCK | 5 | 29 |
| 10 | TMS | 6 | 31 |
| 9 | RESET_B | 26 | 37 |
| 14 | JCOMP | 16 | 36 |
| 2 | GND | — | GND |

Pins 2/4/6/12 reported common ground; pin 11 VTREF measured 3.3 V, not connected; pin 7 EVTI, pin 13 NEX_RDY_B and pin 8 unverified/unused. RESET wired but not exercised; JCOMP tested and returned high impedance. No Pi power injection.

Prior chat reports IDCODE 0x39B4501D, 5-bit IR, BYPASS, SAMPLE, 246-bit boundary register and three passive snapshots. These are reported results pending raw evidence review. Processor debug, SRAM/flash access and firmware extraction not established.

MatoLeno reports Blue Pill with DirtyJTAG and ~10 s shutdown when powering only the board's 12 V capacitors. No private archive or collaborator wiring is reproduced here.
