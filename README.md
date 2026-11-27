# Hierarchical-Row-Decoder-for-RHBD-SRAM-with-Write-Delay-Stability-and-Yield-Analysis


## Project Overview

This project focuses on the design and analysis of a **Hierarchical 7:128 Row Decoder** for Radiation-Hardened-by-Design (RHBD) SRAM using SCL 180 nm CMOS technology.

The row decoder is an essential peripheral circuit in SRAM memory architectures. It selects the appropriate wordline based on a 7-bit address input. In radiation-sensitive environments, such as aerospace and space applications, reliable wordline selection is critical to prevent memory access errors.

The proposed design uses a hierarchical decoding architecture to improve decoding efficiency, timing performance, and robustness against radiation-induced effects and Process, Voltage, and Temperature (PVT) variations.

## Project Objectives

- Design a hierarchical 7:128 SRAM row decoder.
- Implement 3:8 and 4:16 pre-decoder circuits.
- Develop radiation-tolerant standard cell layouts.
- Improve layout-level latch-up resistance using periodic tap cell placement.
- Analyze propagation delays and wordline activation time.
- Evaluate circuit performance across multiple PVT corners.
- Perform Monte Carlo analysis to study statistical delay variations and yield.

## Architecture

The proposed decoder uses a two-level hierarchical decoding approach.

**1. 3:8 Pre-Decoder**
- Processes the 3-bit address input A[2:0].
- Generates 8 intermediate decode signals.

**2. 4:16 Pre-Decoder**
- Processes the 4-bit address input B[3:0].
- Generates 16 intermediate decode signals.

**3. Final Decoder**
- Combines the pre-decoder outputs.
- Selects the appropriate wordline from 128 possible outputs.

This architecture reduces the maximum logic fan-in from 7 to 4, helping improve circuit performance.

## Tools and Technologies

- **Cadence Virtuoso:** Schematic design and circuit layout.
- **Cadence Spectre:** Circuit simulation.
- **Cadence ADE XL:** Transient, PVT corner, and Monte Carlo analysis.
- **SCL 180 nm CMOS PDK:** Technology library for circuit implementation.
- **DRC and LVS:** Design rule and layout-versus-schematic verification.

## Simulation and Analysis

The design was evaluated through the following analyses:

  1. Transient Analysis
Verified the functional operation of the 7:128 decoder and wordline activation.

  2. PVT Analysis
Evaluated the circuit across 45 PVT corners:

- Process: TT, FF, SS, SF, FS
- Supply voltage: 1.2 V, 1.8 V, 2.4 V
- Temperature: -40°C, 27°C, 80°C

  3. Monte Carlo Analysis
- Number of samples: 200
- Evaluated statistical variations in propagation delays.
- Observed timing yield: 100% across the 200 simulated samples.

## Key Results

|               Parameter               |                Result                 |
|                                       |                                       |
| Technology                            | SCL 180 nm                            |
| Decoder Architecture                  | Hierarchical 7:128                    |
| Supply Voltage Range                  | 1.2 V – 2.4 V                         |
| PVT Corners                           | 45                                    |
| Monte Carlo Samples                   | 200                                   |
| Nominal Rise Propagation Delay (tpdr) | 151.547 ns                            |
| Nominal Fall Propagation Delay (tpdf) | 151.834 ns                            |
| Average Propagation Delay (tpd)       | 151.691 ns                            |
| Wordline Activation Delay             |  644.3 ps                             |
| Post-Decoder Layout Area              | 5615.44 µm²                           |
| Monte Carlo Timing Yield              | 100%                                  |

## Design and Implementation

The project includes the design and layout implementation of:

- Inverter (INV)
- NAND2 standard cell
- NAND3 standard cell
- Write buffer
- 3:8 Row Decoder
- 4:16 Row Decoder
- Hierarchical 7:128 Post Decoder

Periodic tap cells are incorporated into the layout to improve well biasing and reduce susceptibility to latch-up.

## Future Scope

- Post-layout extraction (PEX) and re-simulation.
- Extension to column address decoder design.
- Radiation-induced single-event transient (SET) analysis.
- Integration with a 1 Kb DICE SRAM array.
- Full-chip DRC/LVS verification.
- Further reliability evaluation under extreme operating conditions.

## Project Team

- **Vishruth R**
- Jamuna S
- Aditya S Purohit
- Gowri Bandak
- Hannan Ashrafi
- Yadamakanti Sai Mohith Reddy

**Department of Electronics and Communication Engineering**

Dayananda Sagar College of Engineering, Bengaluru, India.

## Research Publication

This project is documented in the research paper:

*Hierarchical Row Decoder for RHBD SRAM with Write Delay Stability and Yield Analysis.*

## License

This repository is intended for academic and educational purposes. Please contact the project authors before reusing or redistributing project materials.
