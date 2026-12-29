# Design and Hardware Implementation of a 9T SRAM Cell

A Semester 4 VLSI System Design project covering transistor-level design and analysis of a 9-transistor Static Random Access Memory (9T SRAM) cell, followed by a discrete-MOSFET hardware prototype.

**Course:** VLSI System Design (BECE303L)  
**Technology used for IC-level simulation:** Cadence Virtuoso, gpdk045 (45 nm)  
**Nominal supply voltage:** 1.0 V

## Project Overview

Conventional 6T SRAM cells share access paths between read and write operations. During a read, bitline activity can disturb the internal storage nodes and reduce read stability. The 9T SRAM architecture studied in this project uses a decoupled read path to reduce read disturbance while retaining a cross-coupled inverter pair for data storage.

The project was carried out in two complementary stages:

1. **Cadence Virtuoso design and simulation:** transistor-level 9T SRAM schematic, DC analysis for static noise margin, transient analysis of memory operations, and power/delay evaluation using the gpdk045 45 nm PDK.
2. **Discrete-MOSFET hardware prototype:** a breadboard implementation using 2N7000 NMOS and BS250P PMOS devices, with Arduino UNO-generated control signals to exercise write, hold, and read sequences.

## Objectives

- Study the limitations of conventional 6T SRAM, particularly read disturbance.
- Design a 9T SRAM cell with separate write and read paths.
- Verify write, hold, and read behaviour through transistor-level simulation.
- Evaluate hold and read Static Noise Margin (SNM).
- Examine transient behaviour, access time, and power consumption.
- Build and test a discrete-MOSFET prototype of the 9T SRAM cell.

## 9T SRAM Architecture

The cell is organised into three functional blocks:

- **Storage latch:** cross-coupled CMOS inverters maintain the stored bit.
- **Write path:** access transistors connect BL and BLB to the storage nodes when the write control is enabled.
- **Read path:** a separate transistor path controls the read bit line (RBL), isolating the storage nodes from direct read-bitline loading.

The project materials describe a 9-transistor implementation using a separate read path to support non-destructive read operation.

## Part 1 – Cadence Virtuoso Simulation

The Cadence review presentation documents a gpdk045 45 nm setup with a nominal 1.0 V supply.

### Analyses performed

- **DC analysis / Static Noise Margin:** voltage-transfer characteristics of the cross-coupled inverters were used to form butterfly curves. Hold SNM and read SNM were extracted using the maximum-square method.
- **Transient analysis:** write and hold behaviour were examined through internal storage-node and bitline waveforms.
- **Power analysis:** average supply current was measured in Cadence ADE and used to estimate average power.
- **Access-time analysis:** write and read access delays were extracted from transient waveforms.

### Reported simulation results

The following figures are reported in the supplied Cadence Review 2 presentation. They are reproduced here as reported project results, not independently re-simulated measurements.

| Metric | Reported value |
|---|---:|
| Hold Static Noise Margin (HSNM) | 365 mV |
| Read Static Noise Margin (RSNM) | 380 mV |
| Write access time | 43.59 ps |
| Read access time | 60.00 ps |
| Average dynamic power | 7.208 nW |
| Static leakage power | 5.73 nW |

## Part 2 – Discrete-MOSFET Hardware Implementation

The hardware review presentation documents a physical prototype assembled on a breadboard.

### Components

| Component | Role |
|---|---|
| 2N7000 NMOS × 7 | NMOS devices in the storage, access, write-assist, and read paths |
| BS250P PMOS × 2 | PMOS devices in the storage latch |
| Arduino UNO | Generates control signals for the memory operations |
| Breadboard and jumper wires | Prototype assembly and interconnection |

### Operation sequence

- **Write:** bitline inputs and write-control signals set the internal storage nodes.
- **Hold:** access paths are disabled while the cross-coupled latch retains its state.
- **Read:** the isolated read path controls RBL according to the stored bit, without intentionally disturbing the storage nodes.

The hardware review reports successful write and hold behaviour, stable storage nodes during read, and an RBL discharge response for the tested stored state. It also discusses practical non-idealities such as gate leakage, threshold variation, and parasitic capacitance.

## Repository Structure

```text
9T-SRAM-Design-and-Hardware-Implementation/
├── Report/
│   └── 9T_SRAM_Project_Report.docx
├── Presentation/
│   ├── Cadence_45nm_Simulation_Review.pptx
│   └── Discrete_MOSFET_Hardware_Review.pptx
├── Cadence-Simulation/
│   └── Evidence/
│       └── (original Cadence screenshots)
└── Hardware-Implementation/
    └── Diagrams/
        └── (6T, 8T, 9T and hardware circuit diagrams)
├── References/
│   ├── 9T_SRAM_Base_Paper.pdf
│   └── Reference_Paper_Metadata.txt
└── README.md
```

## Scope and Reproducibility

This repository preserves the report, technical review presentations, reference paper, circuit diagrams, and Cadence screenshots supplied with the project. The original full-length final presentation and hardware demonstration video are retained in the user's original source archive but are not included in this browser-uploadable package because they exceed GitHub's per-file web upload limit.

The uploaded archive does not include the complete native Cadence Virtuoso cell library/design database, simulation testbenches, extracted raw waveform datasets, or Arduino sketch used for hardware signal generation. Therefore, the simulation and hardware results are documented as project evidence, but the complete design cannot be independently re-run from this repository alone.

The reported numerical results are taken from the Cadence review presentation. The hardware observations are taken from the hardware review presentation. No missing source code or raw simulation data has been fabricated.

## Project Team

- Arham Shah (24BEC1188)
- Iyer Chinmay Rajgopal (24BEC1255)
- Ronit Vishwakarma (24BEC1347)

**Faculty:** Dr. Girija Shankar Sahoo

## References

- C. Dai et al., “A 9T-SRAM in-memory computing macro for Boolean logic and multiply-and-accumulate operations,” *Microelectronics Journal*, vol. 144, 106087, 2024. DOI: 10.1016/j.mejo.2023.106087.
- N. Weste and D. Harris, *CMOS VLSI Design*, Pearson, 2015.
- J. Rabaey, *Digital Integrated Circuits*, Prentice Hall, 2003.
- 2N7000 datasheet, ON Semiconductor.
- BS250P datasheet, STMicroelectronics.
