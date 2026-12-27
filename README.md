# CONU® Self-Locking Nut — Nonlinear Contact FEA & Modular Tribometer Fixture

![FEA & Tribology](https://img.shields.io/badge/Domain-Nonlinear%20FEA%20%26%20Tribology-8B5CF6?style=for-the-badge)
![ANSYS Mechanical](https://img.shields.io/badge/FEA-ANSYS%20Mechanical-FFB71B?style=for-the-badge)
![CNC & Lab](https://img.shields.io/badge/Hardware-Anton%20Paar%20UCT%201000-10B981?style=for-the-badge)
![Contact Area](https://img.shields.io/badge/Contact%20Area-%2B41%25%20vs.%20ISO%20M10-0EA5E9?style=for-the-badge)

> **Executive Summary** — Conducting tribology & nonlinear FEA research at the **HAW Hamburg Tribology Research Laboratory** on the [**CONU®**](https://www.conu.de/) conical self-locking nut (**iF Design Award 2026**), supervised by **Prof. Martin Fiedler** and inventor **Malte Fürstenberg** with industry interest from **REYHER**, **NORD-LOCK Group**, and **HEWI G. Winker**. Designed, 3D-print validated, and CNC-released a modular 6-material fixture for the **Anton Paar UCT 1000 / MCR 300** and demonstrated **+41% larger contact area** and elimination of hole-edge shear punch-out vs. ISO M10 hex nuts.

---

## 1. Research Objective & Industrial Context

- **Core Objective:** Characterize the **Minimum Normal Force** required for mechanical self-locking initiation across engineering materials (`S235JO`, `1.4301`, `Ti-6Al-4V`, `EN AW-7075`, Wood, ABS) and establish a rigorous numerical + experimental basis for industrial adoption.
- **Modular Tribometer Fixture:** Evolved through 3 iterations into a **two-piece modular architecture**:
  - **Fixed Lower Base (`1.4301` Stainless Steel):** Precision bayonet interface permanently matched to the Anton Paar UCT 1000 stage.
  - **Swappable Upper Test Modules (6+ Materials):** Rapidly interchangeable chamfered contact inserts with DFM-simplified ("no-curve") geometry for fast CNC production and repeatable lab fitment.

---

## 2. Nonlinear FEA — Benchmark & M8 V2 4-Step Contact Physics

### A. Comparative Benchmark: Standard M10 Hex Nut vs. CONU® (`3 mm` Steel Sheet, `15 kN`)

| Comparison Criterion | Standard M10 Hex Nut | CONU® Prototype (`45°` Chamfer) |
| :--- | :--- | :--- |
| **Contact Area** | Narrow circular ring at hole edge | **`+41%` larger** (distributed across `45°` chamfer) |
| **Dominant Failure Mode** | Critical shear punch ("cookie-cutter") at hole perimeter | Load re-routed into chamfer face & plate volume — **no shear punch** |
| **Stress Gradient** | Abrupt steep drop (`580.46 MPa` → `64 MPa`; `2.3×` over `250 MPa` yield) | Smoother distributed stress transfer across plate |
| **Engineering Conclusion** | Limited by hole-edge shear concentration | Superior load-path geometry & lateral stability |

### B. Latest CONU M8 V2 — 4-Step Nonlinear Frictional Contact (ANSYS)
- **Solver Setup:** `64,330` quadratic nodes · Sparse Direct solver · 4-step nonlinear frictional contact (`μ = 0.15`, **Augmented Lagrange**, `NoAdjust` preserving the `α > β` conical base gap).
- **Key Physics Confirmed:** Radial displacement **`u_r < 0`** verifies **inward conical bending** of the CONU nut under intense preload, driving the self-locking clamping force across the countersunk bearing interface.

---

## 3. Visual Engineering Gallery — Nonlinear FEA Cross-Sections

### CONU M8 V2 — 4-Step Nonlinear Contact (XZ Cross-Sections)
<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/01_Mesh_XZ_Section.png" alt="Quadratic Mesh XZ Section" /><br/>
      <sub><b>01</b> — Quadratic mesh (<code>64,330</code> nodes, XZ cross-section).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/02_CONU_Radial_ur_XZ_Section.png" alt="CONU Radial Displacement" /><br/>
      <sub><b>02</b> — CONU radial displacement <code>u_r &lt; 0</code> confirming inward conical bending.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/03_VM_Stress_Assembly_XZ_Section.png" alt="Assembly Von Mises Stress" /><br/>
      <sub><b>03</b> — Full assembly Equivalent (von Mises) stress (XZ cross-section).</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/04_VM_Stress_CONU_Nut_XZ_Section.png" alt="CONU Nut Von Mises Stress" /><br/>
      <sub><b>04</b> — Isolated CONU nut Equivalent (von Mises) stress contour.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/05_VM_Stress_Top_Plate_XZ_Section.png" alt="Top CSK Plate Stress" /><br/>
      <sub><b>05</b> — Top countersunk plate Equivalent (von Mises) stress transfer.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/06_Equivalent_Plastic_Strain_XZ_Section.png" alt="Equivalent Plastic Strain" /><br/>
      <sub><b>06</b> — Equivalent plastic strain distribution across the conical contact zone.</sub>
    </td>
  </tr>
</table>

### CONU M12 Contact Mechanics (Pressure, Frictional Stress & Radial Deformation)
<table>
  <tr>
    <td width="50%" align="center">
      <img src="assets/CONU-X0M12-X0contact-X0tool-X0Pressure.png" alt="M12 Contact Pressure" /><br/>
      <sub><b>M12 Contact Pressure</b> across the conical bearing interface.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/CONU-X0M12-X0contact-X0tool-X0frictional-X0Stress.png" alt="M12 Frictional Stress" /><br/>
      <sub><b>M12 Frictional Stress</b> distribution under axial preload.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="assets/CONU-X0M12-X0conu-X0radial-X0deformt.png" alt="M12 Radial Deformation" /><br/>
      <sub><b>M12 Radial Deformation</b> confirming conical locking kinematics.</sub>
    </td>
    <td width="50%" align="center">
      <img src="assets/CONU-X0M12-X0VM-X0CONU-X0nut.png" alt="M12 CONU Nut Stress" /><br/>
      <sub><b>M12 CONU Nut</b> Equivalent (von Mises) stress contour.</sub>
    </td>
  </tr>
</table>

---

<p align="center">
  <a href="https://github.com/TalalAhmed-not">← Back to Talal Ahmed's Engineering Portfolio</a> ·
  <a href="https://www.linkedin.com/in/talal-ahmed3135/">LinkedIn</a>
</p>
