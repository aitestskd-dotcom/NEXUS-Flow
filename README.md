# NEXUS-Flow™ — Open Level 2–5 Direct Liquid Cooling Digital Twin

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Standards](https://img.shields.io/badge/Standards-OCP_OpenCDU_|_ASHRAE_TC_9.9_|_ISA--88%2F95-06b6d4.svg)](#standards--compliance)
[![Piping & Safety](https://img.shields.io/badge/Safety-ASME_B31.3_|_IEC_62368--1_|_IEC_62443--4--2-10b981.svg)](#standards--compliance)
[![Status](https://img.shields.io/badge/Qualification-PRE--FAT_Digital_Twin_Baseline-f59e0b.svg)](#pre-fat-compliance-notice)

**NEXUS-Flow™** is a zero-dependency, single-file, open-source **3.0 MW Direct-to-Chip Liquid Cooling (DLC) Digital Twin & Autonomous Plant Orchestrator** engineered for hyperscale AI data center technical feasibility reviews (Google, AWS, Microsoft, and sovereign GCC/India AI campuses).

It provides a vendor-agnostic Level 2–5 supervisory control plane that eliminates proprietary hardware, fluorometric tracer, and closed-portal lock-in.

---

## Live Architecture (ISA-95 Levels 2–5)

    ┌────────────────────────────────────────────────────────────────────────┐
    │        LEVEL 5: STELLAR-CLASS GRID, ESG CARBON & WATER AUTONOMY        │
    │   24/7 CFE Dispatch (Solar+Wind+BESS+TES) | Scope 2 CUE | RO/ZLD+TSE   │
    └───────────────────────────────────▲────────────────────────────────────┘
                                        │
    ┌───────────────────────────────────┴────────────────────────────────────┐
    │         LEVEL 4: ADAPTIVE PLANT OPTIMIZATION (NMPC & PINNs)            │
    │   15-Min Slurm/K8s Burst Lookahead | PUE vs. WUE Pareto Frontier       │
    └───────────────────────────────────▲────────────────────────────────────┘
                                        │
    ┌───────────────────────────────────┴────────────────────────────────────┐
    │       LEVEL 2 & 3: SUPERVISORY CONTROL, IT/OT & ERP INTEGRATION        │
    │   DMTF Redfish (IT) | OPC-UA & Sparkplug B (OT) | SAP S/4HANA / Oracle │
    └───────────────────────────────────▲────────────────────────────────────┘
                                        │
    ┌───────────────────────────────────┴────────────────────────────────────┐
    │     FIRST-PRINCIPLES THERMODYNAMICS, HYDRAULICS & ELECTROCHEMISTRY     │
    │   Martin Chevron PHE (ε-NTU) | Darcy-Weisbach | Stern-Geary (ASTM)     │
    └────────────────────────────────────────────────────────────────────────┘

---

## Core Engineering Capabilities (10 Integrated Modules)

1. **Interactive P&ID & Hydraulic Flow Engine (`Tab 1`)**:
   - Real-time ISO 10628 / ANSI ISA-5.1 animated hydraulic schematic with bidirectional Primary (FWS) and Secondary (TCS) fluid loops, N+1 VFD pump failover (`P-101A/B`), interactive hover telemetry tooltips, and a live 18-rack (190 kW/rack) GPU $T_j$ heatmap.
2. **Coupled Physics & Open Electrochemistry (`Tab 2`)**:
   - Non-linear **Martin (1996) Chevron** plate heat transfer correlation coupled directly into the counter-flow **$\varepsilon$-NTU** energy balance and fouling resistance ($R_f$).
   - **Stern-Geary** copper/aluminum corrosion estimator ($mpy$) driven by pH, dissolved oxygen, and azole passivation kinetics—compliant with **ASTM D1384** with zero proprietary dye tracers.
   - Staged **Soft-SCRAM** hydraulic deceleration capping Joukowsky water-hammer surge ($\Delta P = \rho c \Delta v \le 2.2\text{ bar}$).
3. **L2 & L3 Supervisory Automation + IT/OT Bridge (`Tab 3`)**:
   - Real-time 1.5 Hz SCADA trend waveforms, live **DMTF Redfish** (`/redfish/v1/ThermalEquipment/CDUs/1`) JSON telemetry for Borg/Nitro rack schedulers, and asynchronous **SAP S/4HANA PM** (`BAPI_ALM_NOTIF_CREATE`) / **Oracle EAM** maintenance queues.
4. **L4 & L5 Autonomous Control Plane (`Tab 4`)**:
   - Interactive **L4 NMPC vs. Reactive PID** toggle for `3.2 MW` AI compute burst testing and a live **PUE vs. WUE Pareto** optimizer.
5. **RFP Engineering Dossier (`Tabs 5–9`)**:
   - **D1**: ASME B31.3 / ISO 10628 Line Class Specification & Piping Schedule.
   - **D2**: 500-Hour Coriolis Flowmeter & PT100 RTD Empirical Test-Bench Baseline.
   - **D3 & D4**: HAZOP / FMEA Risk Matrix & IEC 62443-4-2 SL-2 Cybersecurity Architecture.
   - **SOP Library**: Technical Commissioning (`SOP-TECH-4001`) & Plant Operations (`SOP-OPS-5002`).
   - **Pre-FAT Artifacts**: ASME B31.3 Weld NDT Schema (`.CSV`), UL 2416 / IEC 62368-1 Gate Schema (`.JSON`), and 501-row 500-hour burn-in baseline dataset (`.CSV`).
6. **5-Year TCO, STELLAR Energy Grid & ESG Matrix (`Tab 10`)**:
   - Campus-scalable (10–250 MW) 5-year TCO lock-in avoidance calculator, 24-hour **STELLAR-class** Solar + Wind + BESS + TES dispatch (India, GCC, US-West), GHG Scope 2 CUE, and RO/ZLD + Municipal TSE water stewardship.

---

## Repository Structure

    .
    ├── index.html                    # Self-contained NEXUS-Flow Digital Twin (HTML/Tailwind/JS)
    ├── README.md                     # Technical architecture & deployment documentation
    ├── LICENSE                       # Apache License 2.0 (enterprise & OCP compatible)
    └── .github/
        └── workflows/
            └── pages.yml             # Automated GitHub Pages deployment workflow

---

## Quick Start & Deployment

### Option 1: Run Locally
No build step, Node.js, or package manager is required.

    git clone https://github.com/<your-username>/nexus-flow-digital-twin.git
    cd nexus-flow-digital-twin
    # Open index.html directly in Chrome, Edge, Firefox, or Safari

### Option 2: Automated GitHub Pages Hosting
1. Push this repository to GitHub on the `main` branch.
2. Navigate to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions**.
3. The included `.github/workflows/pages.yml` workflow will automatically publish `index.html` to `https://<your-username>.github.io/nexus-flow-digital-twin/`.

---

## Standards & Compliance

- **Thermal & Liquid Quality**: ASHRAE TC 9.9, Open Compute Project (OCP) OpenCDU v1.0, ASTM D1384
- **Process Automation & P&ID**: ISA-88, ISA-95, ANSI/ISA-5.1, ISO 10628
- **Mechanical & Electrical Safety**: ASME B31.3, UL 2416, IEC 62368-1 Ed. 4, ISO 13849-1 (PL d)
- **IT/OT & Cybersecurity**: DMTF Redfish v1.22, OPC-UA, MQTT Sparkplug B, IEC 62443-4-2 SL-2

---

## Pre-FAT Compliance Notice

> **ISO 9001 Traceability Disclaimer:** All qualification tables, 500-hour Coriolis burn-in CSV exports, ASME B31.3 weld schedules, and UL 2416 / IEC 62368-1 gate schemas bundled inside `index.html` are explicitly watermarked as **`PRE-FAT DIGITAL TWIN BASELINE & QUALIFICATION SCHEMA (PENDING PHYSICAL WITNESS TEST)`**. Physical Factory Acceptance Testing (FAT) and accredited third-party NRTL/ASNT Level III sign-offs are required prior to production plant energization.

---

## Collaboration & Industry Pilots

We welcome pull requests, hardware driver contributions (OPC-UA / Redfish adapters), and technical pilot discussions with hyperscale infrastructure teams, EPCs, and cooling hardware/chemistry leaders.

Open an **Issue** or **Discussion** in this repository to propose new CDU profiles, fluid property tables, or regional grid profiles.
