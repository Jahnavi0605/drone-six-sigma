# 🚁 Drone Simulation — Six Sigma DMAIC Study

**Methodology:** Six Sigma DMAIC | **Tool:** JMP Statistical Software

## Overview
End-to-end Six Sigma DMAIC project using drone flight simulation data. The project evaluates whether a drone manufacturing process meets its performance target (flight time ≥ 2.5 seconds), applying full statistical rigour — from baseline measurement through control planning.

## 🎯 Key Results

| Metric | Value | Interpretation |
|---|---|---|
| **Average flight time** | 2.317 seconds | Below the 2.5s target |
| **Cpk** | **1.03** | Process is *capable* (≥ 1.0) |
| **Long-term DPMO** | **1,000** | Strong sigma performance |
| **Process Sigma** | ~4.6σ | High quality level |
| **Gage R&R** | **6.95%** | Measurement system acceptable (<10%) |
| **Baseline defect rate** | 96% of 100 samples under 2.5s | Current process needs improvement |

## 📋 DMAIC Phases

### 📏 Measure Phase
- Collected 100 flight time measurements
- Conducted **Measurement System Analysis (MSA)** via Gage R&R study
  - Pilot 1: Mean = 2.21s, Std Dev = 0.051
  - Pilot 2: Mean = 2.20s, Std Dev = 0.047
  - Result: < 10% error — measurement system is **acceptable**
- Baseline: Avg = 2.427s, Min = 2.33s, Max = 2.55s, Std Dev = 0.047

### 📊 Analyse Phase
- Built control charts (Individual Measurements + Moving Range)
- UCL = 2.466, LCL = 2.168, Avg = 2.317
- Run charts showed instability — values fluctuating without consistent pattern
- Identified root causes using distribution analysis in JMP

### 🔧 Control Phase — FMEA & Control Plan

| Risk | Failure Mode | RPN | Action |
|---|---|---|---|
| Process tampering | Spiraling into chaos | 336 | New flowchart + control plan |
| Incorrect prop angle | Unbalanced props | 135 | Tolerance tool integration |
| Employee awareness | Props too short | 100 | Education seminar |
| Inadequate measuring tool | Craft out of spec | 216 | Tighter measuring control |

## 🛠️ Tech Stack
- **Statistical Software:** JMP
- **Methodology:** Six Sigma DMAIC, Gage R&R, FMEA, Control Charts

## 💡 What I Learned
Six Sigma taught me that **measurement system validity comes before data conclusions** — if the measurement system is unreliable (>30% Gage R&R), all downstream analysis is suspect. The FMEA process also showed me how to systematically prioritise risks using RPN scoring.

---
*Part of my data analytics portfolio — [view all projects](https://github.com/Jahnavi0605)*
