# MG BMU Research


## Battery Management Unit

<p align="center">
  <img src="photos/BMU/bmu-overview.jpg"
       alt="MG ZS EV LFP BMU PCB with J1, J2 and J5 identified"
       width="600">
</p>

*Australian MG ZS EV 51.1 kWh LFP BMU.
Component-side view, showing J1, J2 and J5
connector identifications.*


Australian MG ZS EV (2022+ generation) — living hardware reference.

**Revision 0.1.0 — 2026-11-29.** Independent reverse-engineering notes, not manufacturer service instructions. Initially maintained by mackelec.

- [Battery variants](hardware/batteries.md)
- [51.1 kWh LFP teardown, CMU and module photographs](hardware/LFP-51kWh-teardown.md)
- [External connector BY458 / CMC32](hardware/BY458.md)
- [BMU components and connectors](hardware/BMU.md)
- [BMU connector pinouts — J1 to J5](hardware/BMU-connector-pinouts.md)
- [Standalone bench operation](bench/standalone.md)
- [JTAG and Raspberry Pi wiring](bench/JTAG.md)
- [Evidence and outstanding work](references/evidence.md)

**Safety:** Work on an isolated, disconnected BMU only. EV battery packs contain lethal voltage. These preliminary pin assignments are not a substitute for continuity and orientation checks. Do not use this document to energise a pack or bypass its interlocks.

Evidence labels: SOURCE = supplied connector document; REPORTED = observation or prior bench record reproduced in chat, not independently rechecked for this release; INFERRED = hypothesis; UNKNOWN = not established.

Acknowledgement: MatoLeno and Jonny's earlier bench and firmware research motivated this documentation. No private collaborator files are included.


## Component photographs

### Freescale / NXP SPC5744PMMM9

![SPC5744PMMM9](photos/BMU/components/SPC5744PMMM9-contrast.png)

Main battery management processor.
Observed marking: `SPC5744PMMM9`.
Silicon mask: `1N15P`.

### Freescale / NXP MC33FS6503CAE

![MC33FS6503CAE](photos/BMU/components/MC33FS6503CAE-contrast.png)

System Basis Chip (SBC).
Observed markings: `MC55FS` and `6503CAE`.

Both photographs are cropped and contrast-enhanced
from original photographs taken on 26 November 2026.
No generative reconstruction was used.
