# BMU PCB
| Component | Identification reported in earlier investigation |
|---|---|
| Main MCU | Freescale / NXP SPC5744PMMM9 (observed marking), 257 BGA, mask marking 1N15P |
| System basis chip | NXP MC33FS6503CAE, marking MC55FS (not a second MCU) |
| isoSPI | LTC6820, U42 |
| EEPROM | ST M95512, U18, 512 kbit / 64 KiB |
| Discrete CAN transceivers | Exact parts unknown |

All part identifications require confirmation against original PCB photographs and markings for this release.

| Connector | Reported identification |
|---|---|
| J1 | 24-pin JAE MX34 candidate, MX34024SF1 mating housing candidate |
| J2 | 32-pin JAE MX34 candidate, MX34032SF1 mating housing candidate |
| PCB debug header (previously called J3) | 14-pin JTAG/Nexus; distinct from harness J3 |
| Harness J3 | Contactor control (S73); physical location pending |
| Harness J4 | HV measurement (S73); physical location pending |
| J5 | isoSPI candidate |
| 6-pin SIL near EEPROM | Unknown |

JAE identification: reported 2.2 mm pitch, 0.64 mm terminal width, J2 outside span 33.6 mm vs calculated 33.64 mm. Housing keying and terminal compatibility untested. Candidate terminals M34S75C4F1/F2; do not order solely on this identification.

PCB top/bottom photographs, pin-one markers and silkscreen cross-reference pending.

[Full schematic-derived BMU J1–J5 pinout tables](BMU-connector-pinouts.md).
