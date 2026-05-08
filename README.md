# UHF RFID Tag — COMSOL Multiphysics Simulation

Full-wave **electromagnetic simulation of a UHF RFID tag antenna** in **COMSOL Multiphysics**, with a focus on healthcare-environment performance issues (signal degradation near liquids and metals). Submitted as the 4th-semester group project (Group-36).

> **Course:** Electromagnetic Fields & Waves / Antenna Engineering (4th Semester, BSc)
> **Institution:** Islamic University of Technology (IUT)
> **Group:** 36
> **Author:** Md Zarif Uddin (with team)

---

## Project Overview

RFID (Radio-Frequency Identification) is widely used in healthcare for patient tracking, asset management, and medication safety, but **UHF tags suffer from detuning and reflection** when placed near human tissue, IV fluids, or metallic surfaces — exactly the environments hospitals are full of.

This project:

1. Models a **UHF RFID tag antenna** (passive, dipole-style) in COMSOL.
2. Performs a **frequency-domain RF simulation** to extract:
   - Return loss (S₁₁)
   - Radiation pattern
   - Input impedance
3. Studies how **placement near lossy materials** affects performance.
4. Reviews recent literature on **RFID-enabled healthcare systems** and the open issues that motivate the design.

---

## Repository Structure

```
.
├── uhf_rfid_tag.mphbin                     # COMSOL binary model (v1)
├── uhf_rfid_tag_2.mphbin                   # COMSOL binary model (v2 — refined geometry)
├── RFID-ISSUES-my-input.docx               # Literature notes on UHF RFID issues in healthcare
├── Group-36-Progress-Report.docx           # Initial report
├── Group-36-Progress-Report2.docx          # Iteration 2
├── Group-36-Progress-Report3.docx          # Iteration 3
├── Group-36-Progress-Report4.docx          # Iteration 4
├── Group-36-Progress-Report5.docx          # Iteration 5
├── Group-36-Progress-Report6.docx          # Final report
├── Comsol project docs_/                   # Reference papers
│   ├── fulltext.pdf
│   ├── Revised_Manuscript_CE_LL_HMS_v4.pdf
│   └── rfid-enabled-healthcare.pdf
└── Paper reference/
    └── COMSOL paper reference.pdf
```

---

## Tools Used

- **COMSOL Multiphysics** (RF Module) — antenna geometry, meshing, frequency sweep.
- **Microsoft Word** — progress reports and final write-up.

---

## Opening the Model

1. Install **COMSOL Multiphysics** with the **RF Module**.
2. `File → Open → uhf_rfid_tag_2.mphbin` (use v2 — it is the refined model).
3. Run the **frequency-domain study** to reproduce S-parameter and far-field results.

> `.mphbin` is a COMSOL binary model file — it requires COMSOL to open. The `.docx` reports provide the methodology and results for readers without a COMSOL license.

---

## Reading the Reports

Open the progress reports in chronological order (`...Report.docx` → `...Report6.docx`) to follow the design evolution: requirements → geometry → mesh study → results → discussion.

---

## License

Released under the [MIT License](LICENSE) for the original work in this repository (reports, simulation files). Reference papers in `Comsol project docs_/` and `Paper reference/` retain their original copyright and are included for academic-study purposes only.
