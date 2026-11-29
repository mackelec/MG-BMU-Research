# MG ZS EV 51.1 kWh LFP — battery teardown

Australian 2022+ Standard Range battery. Owner photographs from August–November 2024. Independent hardware reference, not service instructions.

**Safety:** Exposed EV cells and terminals can retain lethal energy even with the vehicle disconnected. These photographs are historical evidence, not instructions for disassembly, testing or energising a pack.

## Architecture

![LFP battery architecture](../diagrams/LFP-120S-architecture.svg)

| Parameter | Finding | Basis |
|---|---|---|
| Advertised energy | 51.1 kWh | Vehicle variant identification |
| Chemistry | LFP | Variant and MG S70–S73 |
| Physical assemblies | 6 | Owner observation |
| Electrical submodules | 12 × 10S1P | S70 |
| Series configuration | 120S1P | Derived from S70 |
| Nominal voltage | 384 V | Calculated at 3.2 V/cell, not a measured label value |
| CMU PCB assemblies | 6 | S73 and owner observation |
| Individual monitoring circuits | 12 (two per PCB) | Owner observation and PCB photographs |
| Cells per CMU PCB | 20 (two 10S1P submodules) | S73 |
| Cells per monitoring circuit | 10 | Owner observation |

The diagram shows the serial communication chain and conceptual sensing relationships, not the HV series connections or exact physical layout.

## Dual CMU architecture

Each physical battery module houses two electrically distinct 10S1P submodules, each with its own sensing connector. Each physical CMU PCB contains two monitoring circuits, one serving each submodule. Across the pack this means six CMU boards and twelve monitoring circuits, not twelve separate boards.

![Dual CMU architecture](../diagrams/LFP-dual-CMU.svg)

The internal communication path between the two circuits on a board is not yet independently traced.

## Photographic reference

### Pack exterior — 9 August 2024

![Complete LFP battery enclosure](../photos/LFP-51kWh/pack-exterior-overview.jpg)

Complete 51.1 kWh LFP battery enclosure with external interface assembly visible.

![External interface assembly](../photos/LFP-51kWh/pack-exterior-connectors.jpg)

Close-up of the external interface assembly: orange HV-related connectors, grey low-voltage vehicle interface with green insert (BY458 candidate), and two coolant connections. See the [BY458 connector reference](BY458.md). The photograph alone does not establish connector pin numbering or mating-face orientation.

Original photographs: `PXL_20240809_022803071 (Medium).jpg` and `PXL_20240809_022830882 (Medium).jpg`. Public copies cropped and re-encoded without EXIF metadata; visible labels retained.


### Battery assembly identification — 9 August 2024

![SAIC battery assembly label, unique barcode and serial redacted](../photos/LFP-51kWh/pack-identification-label.jpg)

| Label field | Observed marking |
|---|---|
| Manufacturer | SAIC MOTOR |
| Description | BATTERY ASM-HV |
| Assembly identifier | D11406668 |
| Variant marking | ATBS |
| Country | CHINA |
| Date code | 221013 (likely 13 October 2022) |
| Additional marking | BU131A60S |
| BMS reference marking | ROEWE131/BMS-20 |

The label does not explicitly specify capacity, voltage or cell count. The 131 in the markings may refer to 131 Ah, but the coding convention is unverified. At 384 V nominal, 131 Ah would imply 50.304 kWh; this is conditional, not a verified rating for this pack.

Original: `PXL_20240809_014931566.jpg`. Public copy re-encoded without EXIF; unique barcode and serial obscured. Original retained privately by owner.

### module assembly

![Module assembly — external terminals and polarity markings.](../photos/LFP-51kWh/module-assembly.jpg)

Module assembly — external terminals and polarity markings.

Original: `PXL_20241020_015906600 (Large).jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### pack internal overview

![Open pack, module covers and internal wiring.](../photos/LFP-51kWh/pack-internal-overview.jpg)

Open pack, module covers and internal wiring.

Original: `PXL_20241020_004426118 (Large).jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### module layout

![Module arrangement with covers and terminal positions visible.](../photos/LFP-51kWh/module-layout.jpg)

Module arrangement with covers and terminal positions visible.

Original: `PXL_20241020_004043695 (Large).jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### BMU mounting

![BMU enclosure and internal harness mounting near the pack interface.](../photos/LFP-51kWh/BMU-mounting.jpg)

BMU enclosure and internal harness mounting near the pack interface.

Original: `PXL_20241019_233603517 (2) (Large).jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### central busbars

![Central intermodule connections and protective covers.](../photos/LFP-51kWh/central-busbars.jpg)

Central intermodule connections and protective covers.

Original: `PXL_20241019_233547422 (Large).jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### pack open side

![Open battery enclosure viewed from the side.](../photos/LFP-51kWh/pack-open-side.jpg)

Open battery enclosure viewed from the side.

Original: `PXL_20241019_233542291 (Large).jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### CMU component detail

![CMU component detail: square IC, Pulse HMU2129NL and PCB marking PWB26180901.](../photos/LFP-51kWh/CMU-component-detail.jpg)

CMU component detail: square IC, Pulse HMU2129NL and PCB marking PWB26180901.

Original: `PXL_20241103_004757427.jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### CMU PCB

![Complete CMU PCB showing two similar circuit sections.](../photos/LFP-51kWh/CMU-PCB.jpg)

Complete CMU PCB showing two similar circuit sections.

Original: `PXL_20241103_004739019.jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### CMU label

![SAIC MOTOR CMU Assembly, part number 10972222, variant N3, date marking 220826.](../photos/LFP-51kWh/CMU-label.jpg)

SAIC MOTOR CMU Assembly, part number 10972222, variant N3, date marking 220826.

Original: `PXL_20241103_004851138.jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### cell sensing flex

![Flexible cell sensing circuit; marking V10/PWR/NTC3 visible.](../photos/LFP-51kWh/cell-sensing-flex.jpg)

Flexible cell sensing circuit; marking V10/PWR/NTC3 visible.

Original: `PXL_20241022_222408739.jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

### module internals

![Opened module showing two sensing flex circuits and terminal construction.](../photos/LFP-51kWh/module-internals.jpg)

Opened module showing two sensing flex circuits and terminal construction.

Original: `PXL_20241022_222012172.jpg`. Public copy re-encoded without EXIF metadata; visible labels retained.

## CMU identification

| Item | Observation |
|---|---|
| Assembly | SAIC MOTOR CMU Assembly |
| Part number | 10972222 |
| Variant / date marking | N3 / 220826 |
| PCB | PWB26180901 |
| Magnetic component marking | Pulse HMU2129NL |
| Monitoring ICs | Two per PCB; likely Analog Devices ADBMS6815 |
| Original recorded marking | ABMS6815 |
| Identification status | Provisional; direct visual reading with probable transcription error |

During direct visual inspection, the marking was read and recorded as `ABMS6815`. A minor transcription error is assumed; the likely device is the Analog Devices **ADBMS6815**. The available photograph does not independently resolve the full marking, but the package and surrounding circuitry, including isoSPI magnetic components, support this identification. Exact ordering suffix is unverified.

Manufacturer reference: [Analog Devices ADBMS6815](https://www.analog.com/en/products/adbms6815.html).

## Sources

MG ZS EV service wiring documentation, ESS Internal Circuit-LFP 51kWh, S70–S73 (original drawings not redistributed). S70 shows M1–M12 as 10S1P; S73 shows six monitoring units and paired submodules. Owner photographs as listed above.
