# MG BMU Research
Australian MG ZS EV (2022+ generation) — living hardware reference.

**Revision 0.1.0 — 2026-11-29.** Independent reverse-engineering notes, not manufacturer service instructions. Initially maintained by mackelec.

- [Battery variants](hardware/batteries.md)
- [External connector BY458 / CMC32](hardware/BY458.md)
- [BMU components and connectors](hardware/BMU.md)
- [Standalone bench operation](bench/standalone.md)
- [JTAG and Raspberry Pi wiring](bench/JTAG.md)
- [Evidence and outstanding work](references/evidence.md)

**Safety:** Work on an isolated, disconnected BMU only. EV battery packs contain lethal voltage. These preliminary pin assignments are not a substitute for continuity and orientation checks. Do not use this document to energise a pack or bypass its interlocks.

Evidence labels: SOURCE = supplied connector document; REPORTED = observation or prior bench record reproduced in chat, not independently rechecked for this release; INFERRED = hypothesis; UNKNOWN = not established.

Acknowledgement: MatoLeno and Jonny's earlier bench and firmware research motivated this documentation. No private collaborator files are included.
