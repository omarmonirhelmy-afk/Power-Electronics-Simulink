# Electrical Testings (3) — Power Electronics (PME 526)
**MATLAB / Simulink Simulation Models (Simscape Electrical)**

This repository contains the complete set of single-phase and three-phase uncontrolled and controlled rectifier simulation models developed during the course.

## Simulation Models Index

| No. | File Name | Circuit Topology & Load Type |
| :---: | :--- | :--- |
| **01** | `01_1Ph_HalfWave_Uncontrolled_R.slx` | Single-Phase Half-Wave Uncontrolled Rectifier (Resistive $R$ Load) |
| **02** | `02_1Ph_HalfWave_Uncontrolled_RL.slx` | Single-Phase Half-Wave Uncontrolled Rectifier (Inductive $R\text{-}L$ Load) |
| **03** | `03_1Ph_HalfWave_Uncontrolled_RL_FWD.slx` | Single-Phase Half-Wave Uncontrolled Rectifier ($R\text{-}L$ Load + Freewheeling Diode) |
| **04** | `04_1Ph_FullWave_Uncontrolled_Bridge_R.slx` | Single-Phase Full-Wave Uncontrolled Bridge Rectifier (Resistive $R$ Load) |
| **05** | `05_1Ph_HalfWave_Controlled_R.slx` | Single-Phase Half-Wave Controlled Rectifier (SCR, Resistive $R$ Load) |
| **06** | `06_1Ph_HalfWave_Controlled_RL_FWD.slx` | Single-Phase Half-Wave Controlled Rectifier ($R\text{-}L$ Load + Freewheeling Diode) |
| **07** | `07_1Ph_FullWave_Controlled_Bridge_R.slx` | Single-Phase Full-Wave Controlled Bridge Rectifier (4 SCRs, Resistive $R$ Load) |
| **08** | `08_3Ph_HalfWave_Uncontrolled_R.slx` | Three-Phase Half-Wave (3-Pulse) Uncontrolled Rectifier (Resistive $R$ Load) |
| **09** | `09_3Ph_HalfWave_Controlled_R.slx` | Three-Phase Half-Wave (3-Pulse) Controlled Rectifier (3 SCRs, Resistive $R$ Load) |
| **10** | `10_3Ph_FullWave_Uncontrolled_Bridge_R.slx` | Three-Phase Full-Wave (6-Pulse) Uncontrolled Bridge Rectifier (Resistive $R$ Load) |
| **11** | `11_3Ph_FullWave_Controlled_Bridge_R.slx` | Three-Phase Full-Wave (6-Pulse) Controlled Bridge Rectifier (6 SCRs, Resistive $R$ Load) |

## Simulation Notes
- **Solver:** Variable-step (`ode23tb`) / Continuous `powergui` block included in all models.
- **Supply Frequency:** $50\text{ Hz}$ ($T = 0.02\text{ s}$).
