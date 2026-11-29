# BMU harness connector pinouts — J1 to J5

Australian MG ZS EV 51 kWh LFP battery. Reference date: 2026-11-29.

![BMU component-side photograph with J1, J2 and J5 labels](../photos/BMU/bmu-overview.jpg)

**Scope:** manufacturer harness designations, not PCB silkscreen names. J3 in these tables is the contactor-control harness connector; the [14-pin PCB debug header](../bench/JTAG.md) is a separate interface. The photograph identifies J1, J2 and J5; the physical locations of harness J3 and J4 and connector pin-one orientation remain to be confirmed.

**Evidence:** all 45 rows are schematic-derived (SOURCE), not independently continuity-verified. Signal labels for J1/J2 are taken from the BMU end; for J3/J4 they are taken from the corresponding electrical distribution module end, since the BMU end is numbered only. J5 uses the BMU end labels. Descriptions are our interpretations; destination references identify the other end or branches shown in the schematic, not a separately measured harness. Unlisted pins are undocumented, not necessarily unused.

**Safety:** isolated, disconnected BMU only. J3 controls contactors; J4 connects to high-voltage measurement circuits. Do not apply bench voltage to unverified pins or use this reference to energise a battery pack or bypass interlocks.

## J1 — Power, wake and sensors

Source: S72, page 3.

| Pin | Schematic signal | Description | Schematic destination |
|---:|---|---|---|
| 2 | `ONBD WAKE` | Onboard charger wake | J17-26 |
| 5 | `VBATT RTN` | Battery supply return | J17-20/39/40/15 (ESS25; shared with J1-24) |
| 6 | `VBATT` | Battery supply | J17-31/32 (ESS26) |
| 9 | `LV 12V-2` | Low-voltage supply 2 | J17-1/2 (ESS27) |
| 10 | `LV 12V-1` | Low-voltage supply 1 | J17-19 (ESS24) |
| 13 | `OFFBD WAKE` | Offboard charger wake | J17-23 |
| 14 | `VEH WAKEUP` | Vehicle wake | J17-11 |
| 16 | `CAB 12V` | CAB current sensor supply | J17-12 |
| 17 | `CAB GND` | CAB current sensor return | J17-13 |
| 19 | `LEM GND` | LEM sensor ground | J17-37 |
| 20 | `CTS RTN` | Coolant temperature sensor return | J6-2 |
| 22 | `SENS5V` | Sensor 5 V | J17-36 |
| 23 | `LV 12V RTN-2` | Low-voltage supply return 2 | J17-22/21 (ESS28) |
| 24 | `LV 12V RTN-1` | Low-voltage supply return 1 | J17-20/39/40/15 (ESS25; shared with J1-5) |

## J2 — CAN and auxiliary signals

Source: S72, page 3.

| Pin | Schematic signal | Description | Schematic destination |
|---:|---|---|---|
| 2 | `HVIL_SRC` | High-voltage interlock source | J17-29 |
| 3 | `PWM PUMP DRV` | Pump PWM drive | J17-3 |
| 4 | `OFFBD CHG CAN H` | Offboard charging CAN high | J17-24 |
| 5 | `OFFBD CHG CAN L` | Offboard charging CAN low | J17-25 |
| 8 | `PT CAN H` | Powertrain CAN high | J17-4 |
| 9 | `PT CAN L` | Powertrain CAN low | J17-5 |
| 10 | `Hybrid CAN H` | Hybrid CAN high | J17-8/6 (ESS20) |
| 11 | `Hybrid CAN L` | Hybrid CAN low | J17-9/7 (ESS21) |
| 18 | `BRATHE LAMP1` | Charging breathing lamp (source spelling) | J17-10 |
| 19 | `OFFBDSktPstvSnsr+` | Offboard socket positive sensor | J17-14 |
| 24 | `CTS` | Coolant temperature sensor signal | J6-1 |
| 26 | `VEH HVIL RTN` | Vehicle HV interlock return | J17-28 |
| 27 | `PUMP PWR RELAY DRV` | Pump power relay drive | J17-33 |
| 28 | `OFFBD CHG CC2` | Offboard charging CC2 | J17-35 |
| 31 | `LEM HALL` | LEM Hall sensor signal | J17-38 |

## J3 — Contactor control (harness)

Source: S73, page 4.

| Pin | Schematic signal | Description | Schematic destination |
|---:|---|---|---|
| 2 | `OFFBD- HSD` | Offboard negative contactor high-side drive | J19-3 |
| 3 | `OFFBD- LSD` | Offboard negative contactor low-side drive | J19-11 |
| 4 | `BUS- LSD` | Bus negative contactor low-side drive | J19-12 |
| 7 | `PRECHG LSD` | Precharge contactor low-side drive | J19-9 |
| 8 | `PRECHG HSD` | Precharge contactor high-side drive | J19-1 |
| 10 | `BUS- HSD` | Bus negative contactor high-side drive | J19-4 |
| 11 | `BUS+ LSD` | Bus positive contactor low-side drive | J19-10 |
| 12 | `BUS+ HSD` | Bus positive contactor high-side drive | J19-2 |

## J4 — High-voltage measurement

Source: S73, page 4.

| Pin | Schematic signal | Description | Schematic destination |
|---:|---|---|---|
| 2 | `OFFBD-` | Offboard charging negative sense | J21-5 |
| 6 | `FUSE-` | Fuse negative sense | J21-9 |
| 10 | `BATT-` | Battery negative sense | J21-1 |
| 14 | `BUS-` | Bus negative sense | J21-3 |
| 16 | `BUS+` | Bus positive sense | J21-11 |
| 20 | `BATT+` | Battery positive sense | J21-7 |

## J5 — Cell-monitoring communications

Source: S73, page 4.

| Pin | Schematic signal | Description | Schematic destination |
|---:|---|---|---|
| 5 | `IP` | Cell-monitoring interface IP (isoSPI interpretation) | J61-5 (IPA) |
| 6 | `IM` | Cell-monitoring interface IM (isoSPI interpretation) | J61-6 (IMA) |

## Notes and discrepancies

- J1-23 is labelled LV 12V RTN-2 in S72; earlier bench notes report no continuity to external ground cavities. This remains unresolved. Do not assume all returns are interchangeable.
- S72 shows J17-15 (labelled OFFBDCHGPstvSnsr-) on the ESS25 branch. This unusual connection is recorded as drawn, not independently validated.
- J2-2 is HVIL source; **J2-26** is vehicle HVIL return. Earlier provisional references to J2-6 are not supported by S72. No interlock bridging instruction is provided.
- HSD/LSD mean high-side/low-side driver. The isoSPI interpretation of IP/IM is based on prior component identification, not an explicit protocol label in S73.

## Source

MG ZS EV service wiring documentation, ESS Internal Circuit — LFP 51kWh, sections S72 and S73 (pages 3–4 of the privately retained extract). The original drawings are not redistributed. Tables are independently organised factual summaries.
