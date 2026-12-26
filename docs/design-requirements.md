# EMG Analog Front-End Design

**Project:** Low-Noise Analog Front-End for Wearable EMG
**Project Type:** Analog Electronics / Biomedical Electronics
**Development Status:** Initial Design

---

## 1. Project Overview

This project focuses on the development of a low-noise
analog front-end (AFE) for surface electromyography
(sEMG) signal acquisition.

The system is intended for wearable applications and
will provide two signal outputs:

1. Amplified raw EMG signal.
2. Rectified and smoothed EMG envelope.

The development process includes circuit calculations,
LTspice simulation, breadboard implementation,
PCB design and experimental validation.

## 2. Design Objectives

- Acquire low-amplitude surface EMG signals.
- Achieve low input-referred noise.
- Provide high input impedance.
- Achieve high common-mode rejection.
- Implement appropriate analog filtering.
- Provide raw EMG and envelope outputs.
- Develop a compact, battery-powered design.

## 3. Preliminary Design Specifications

| Parameter | Initial Target |
|---|---|
| Application | Wearable sEMG |
| Minimum signal | 50 µV p-p |
| Maximum signal | 5 mV p-p |
| Raw EMG bandwidth | 20–450 Hz |
| Envelope cutoff | 5 Hz |
| Output | Raw + Envelope |
| ADC | To be determined |
| Supply architecture | To be determined |

**Note:** These are preliminary engineering assumptions.
They will be reviewed and validated during circuit design.

## 4. Development Workflow

1. Design requirements and calculations
2. Component selection
3. LTspice simulation
4. Breadboard implementation
5. PCB design
6. Testing and validation

## 5. Current Development Status

Currently working on:

- Input signal characterization.
- Dynamic range calculation.
- Selection of suitable EMG bandwidth.

## 6. Future Work

- Instrumentation amplifier design.
- Active filter design.
- Noise analysis.
- ADC interface design.
- PCB layout and validation.
