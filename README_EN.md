<div align="center">

# GDSTherm

**Desktop 3D BEOL Geometry Reconstruction & Steady-State Thermal FEM Simulation from IC GDSII/OASIS Layouts**

<p>
  <a href="README.md">
    <img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-64748B?style=for-the-badge" alt="简体中文" />
  </a>
  <a href="README_EN.md">
    <img src="https://img.shields.io/badge/Language-English-2563EB?style=for-the-badge" alt="English" />
  </a>
</p>

<p>
  <a href="https://github.com/XavierLin19/GDSTherm/releases/latest">
    <img src="https://img.shields.io/github/v/release/XavierLin19/GDSTherm?label=Latest%20Release&color=16A34A&style=flat-square" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20Linux%20x64-0EA5E9?style=flat-square" alt="Platform" />
  <a href="docs/USER_MANUAL.md">
    <img src="https://img.shields.io/badge/Docs-User%20Manual%20(ZH)-F59E0B?style=flat-square" alt="User Manual" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Binary%20Distribution-475569?style=flat-square" alt="License" />
  </a>
</p>

<p>
  <a href="https://github.com/XavierLin19/GDSTherm/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87%20Download%20GDSTherm%20v3.0%20(Windows%20.exe%20%2F%20Linux)-DC2626?style=for-the-badge" alt="Download GDSTherm" />
  </a>
</p>

</div>

## GDSTherm 3.0

The new seven-step desktop workbench opens by default. Set parameters on the left, execute from the top ribbon, and follow native progress in the bottom panel. Extract the full archive and run **GDSTherm.exe** on Windows or **GDSTherm** on Linux; no launcher script is needed. See the [3.0 release notes](docs/RELEASE_NOTES_v3.0.md) and [third-party notices](docs/THIRD_PARTY_NOTICES.md).

---

**GDSTherm** is a portable desktop engineering studio for **IC Back-End-of-Line (BEOL) 3D geometry reconstruction and 3D steady-state thermal Finite Element Method (FEM) simulation** directly from 2D GDSII / OASIS layouts. Precompiled, zero-installation bundles are provided for Windows x64 and Linux x64.

> 📖 **Detailed Manual**: [User Manual (docs/USER_MANUAL.md)](docs/USER_MANUAL.md)

---

## Key Features

### 1. Simulation-Grade 3D BEOL Reconstruction from 2D GDSII / OASIS
- **5 Built-in PDKs & README-Aligned Showcase Demos (`v2.1.1+`)**: `SkyWater SKY130 (130nm, 32-bit spm multiplier)`, `FreePDK45 (45nm, 4-bit registered RCA4 adder)`, `IHP SG13G2 (130nm BiCMOS RF octagonal inductor)`, `ASAP7 (7nm FinFET, clock-gated DFF pipeline)`, and `ASAP5 (5nm GAA/EUV, 4×4 6T-SRAM array)`;
- **Custom PDK Onboarding**: Load standardized `stackup.yaml` files directly, or automatically parse external foundry/open-source process files (`.ict`, `.lef` / `.tlef`, `.tech` + optional `.lyp` / `.map`);
- **Process-Aware 3D Modeling**: Supports vertical prismatic extrusion, process-aware modeling (tapered via sidewalls + dual-shell Damascene `Cu` core / `TaN` barrier liner), fast pre-flattening spatial ROI windowing, and **auto-fitted inter-metal dielectric (IMD) cavities** snapped to the highest active metal layer;
- **Multi-Format CAE / CAD Export**:
  - **STL**: Strictly 2-manifold watertight meshes (`0` boundary edges, `0` non-manifold edges), ready to import directly into **COMSOL Multiphysics** to form solid objects and unified domains cleanly;
  - **STEP (B-Rep)**: Analytical OpenCASCADE B-Rep solid assemblies via built-in `Gmsh OCC` (zero `OCP` overhead, including Z-stratified hollowed dielectric cavities) for **COMSOL / Ansys HFSS / Q3D**;
  - **GLB (PBR)**, **Gmsh (`.msh`)** conformal tetrahedral meshes, and **VTK (`.vtu`)**;
- **360° Gimbal-Lock-Free 3D Viewport & Quantitative Verification**: Unrestricted SO(3) rotation, Z-scaling, layer explosion, Z-clipping, per-layer visibility, and built-in checks for volume conservation, manifold watertightness, and 2D-vs-3D electrical netlist equivalence.

![Verified 3D BEOL Reconstruction across 4 Mainstream PDKs](assets/gdstherm_4pdk_beol.png)

---

### 2. Built-in 3D Steady-State Thermal FEM Solver, Fast 3D Viewport & Jet Visualization (`v2.1.2`)
- **P1 Performance & Footprint Upgrades (`v2.1.2`)**:
  - **Two-Level Coarse-Grid Preconditioned PCG Solver (`PCG-2Level-AMG`)** + inverse-free element cofactor assembly for substantially faster steady-state thermal solves;
  - **Aspect-Ratio-Guarded Conformal Tetrahedral Meshing** with tall-only Z-slab bisection for leaner meshes (`minSICN > 0.05`, `0` negative Jacobians);
  - **Vectorized NumPy Scanline 3D Viewport** with `0.5×` drag LOD, delivering ~`7–9×` faster interactive frame updates on `93k`-triangle layouts;
  - **Built-in Gmsh OCC STEP Backend** (zero `OCP` dependency) + streamlined packaging for drastically smaller portable archives.
- **Built-in Dielectric / Low-k Material Library**: One-click dropdown selection for `SiO2 (1.38)`, `FSG (1.15)`, `Dense SiCOH / OSG (0.45)`, `Porous SiCOH (0.25)`, `Ultra-Low-k / Porous OSG (0.15)`, `Si3N4 (18.0)`, and `Custom` thermal conductivity, with simulated dielectric `thickness_nm` automatically synchronized to the actual fitted 3D mesh Z span;
- **PDK Native Per-Layer Metal Resolution + Size-Dependent Nanowire Models (`v2.1.1+`)**:
  - Defaults to **`PDK Stackup` native per-layer assignment (`--metal auto`)**—automatically preserving native stackup conductivities (`TiN`, `Al`, `AlCu`) while evaluating the three-parameter asymptotic model (with updated bulk reference conductivities `Cu=402.0`, `Ru=120.8`, `W=179.1`, `Co=99.0`, `Mo=138.0` $\mathrm{W/(m\cdot K)}$) for **`Cu`**, **`Ru`**, **`W`**, **`Co`**, and **`Mo`** across `AR = 1` and `AR = 2`:
    $$\kappa_{\text{tot}}(L) = \kappa_\infty - \frac{A}{L + L_0}$$
    Global metal overrides and per-layer dropdown overrides remain one click away;
- **Metal/Dielectric Interfacial Thermal Resistance (ITR) Toggle & Customization (`v2.1.0`)**:
  - Toggleable Kapitza interface resistance solver that **automatically detects all metal/via–dielectric contact surfaces** directly on conformal tetrahedral meshes (keeping metal–via joints continuous) via zero-thickness double-node interface conductance elements;
  - Built-in 5-metal `Metal/SiO2` presets (`Cu/SiO2 = 3.48e-8`, `Co/SiO2 = 2.58e-8`, `W/SiO2 = 5.11e-8`, `Mo/SiO2 = 6.55e-8`, `Ru/SiO2 = 3.29e-8` $\mathrm{m^2\cdot K/W}$), plus **uniform custom values** and **per-layer table overrides**, reusing cached meshes across parameter sweeps (non-preset native metals like `TiN`/`Al`/`AlCu` gracefully default to `0` continuous interfaces in preset mode and accept custom overrides);
- **Configurable Thermal Boundary Conditions**: Independent **Heat Flux (Neumann, `W/cm²` or `W/m²`)** or **Fixed Temperature (Dirichlet, `K` or `°C`)** on bottom (`Zmin`) and top (`Zmax`) dielectric surfaces; adiabatic lateral sidewalls by default;
- **Large-Layout Hotspot ROI Guardrail & Interactive Jet Colormap 3D Thermal View**: Automatically offers a centered `15×15 µm` hotspot ROI window for full-chip layouts exceeding `1,200` polygons; provides full 3D domain view, conductors-only view, and **real-time X / Y / Z cutaway cross-section slicing** (capturing cross-interface temperature jumps), plus ParaView-ready `beol_thermal_result.vtu` and quantitative `thermal_summary.json` (effective $\kappa_{\text{eff},z}$, $R_{\text{th}}$, interface jump stats, per-layer stats, and energy balance residual).

![GDSTherm 3D Thermal FEM Studio & Jet Temperature Field](assets/gdstherm_thermal_jet.png)

| Conductors & Vias 3D Temperature Distribution (Jet) | Real-Time Y-Axis Cutaway Slice (Jet) |
| :---: | :---: |
| ![Conductors Jet Temperature Field](assets/gdstherm_thermal_conductors.png) | ![Y-Slice Jet Temperature Field](assets/gdstherm_thermal_slice.png) |

---

## Multi-PDK Thermal FEM Benchmarks (`100 W/cm²` Bottom Heat Flux, `300 K` Top Fixed Temp)

| PDK Benchmark | Dielectric ($\kappa$) | Metal | Bottom Layer CD → $\kappa$ (`W/m·K`) | Tetrahedra | Max $\Delta T$ | Effective $\kappa_{\text{eff},z}$ (`W/m·K`) | Energy Balance Error |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| **SKY130** (130nm) | `SiO2` (`1.38`) | `Cu` | `li1`: `1200 nm` → `384.60` | `28,236` | `3.070 K` | `2.4798` | `9.83e-10%` |
| **FreePDK45** (45nm) | `Dense_SiCOH` (`0.45`) | `Cu` | `contact`: `70 nm` → `241.49` | `247,488` | `9.627 K` | `1.4348` | `8.45e-08%` |
| **ASAP7** (7nm) | `Porous_SiCOH` (`0.25`) | `Ru` | `LISD`: `22 nm` → `76.83` | `169,428` | `1.923 K` | `0.3114` | `4.05e-09%` |
| **ASAP5** (5nm) | `ULK_OSG` (`0.15`) | `Cu` | `SDT`: `14 nm` → `88.96` | `586,176` | `2.571 K` | `0.2388` | `1.28e-08%` |

---

## Quick Start (Zero Installation)

> [!IMPORTANT]
> Download **`GDSTherm-Windows-x64.zip`** or **`GDSTherm-Linux-x64.zip`** directly under **Assets** on the **[Releases Page](https://github.com/XavierLin19/GDSTherm/releases/latest)**. Please ignore GitHub's auto-generated **`Source code (zip)`** and **`Source code (tar.gz)`** rows—this public repository holds documentation only and does not include application executables or proprietary source code.

### Windows x64
1. Download **`GDSTherm-Windows-x64.zip`** from the **[Releases Page](https://github.com/XavierLin19/GDSTherm/releases/latest)**;
2. Extract the full archive to a directory without spaces or non-ASCII characters (e.g. `D:\Tools\GDSTherm\`);
3. Double-click **`GDSTherm.exe`** to launch the desktop GUI, or run **`gdstherm-cli.exe --help`** in PowerShell / CMD for headless batch workflows.

### Linux x64
1. Download and extract **`GDSTherm-Linux-x64.zip`**;
2. Run `./GDSTherm` for the GUI studio, or `./gdstherm-cli --help` for the CLI.

---

## Citation

If you use **GDSTherm** in any **academic activities** (including journal publications, theses, technical reports, or conference presentations), please cite the following three articles:

1. Yonglin Xia, Weikang Li, Yufei Sheng, Xinyu Zhang, Huaqing Xie, and Hua Bao. "Multiscale thermal modeling of advanced back-end-of-line stacks considering size effects and nanoscale interfaces." *International Journal of Thermal Sciences*, 230 (2026): 111147. https://doi.org/10.1016/j.ijthermalsci.2026.111147
2. Yonglin Xia, Xinyu Zhang, Ao Wang, Yufei Sheng, Han Xie, and Hua Bao, *"Critical factors influencing electron and phonon thermal conductivity in metallic materials using first-principles calculations,"* *Journal of Physics: Condensed Matter*, 37(5), 055701 (2025). https://doi.org/10.1088/1361-648X/ad8f82
3. Ao Wang and Hua Bao, *"Size-dependent thermal transport properties of advanced metallic nanowire interconnects,"* *Applied Physics Letters*, 124(21), 212202 (2024). https://doi.org/10.1063/5.0206103

---

## License

This repository distributes precompiled **GDSTherm** executable binaries and documentation for free academic research, educational use, and internal engineering evaluation. All source code rights are reserved; see [LICENSE](LICENSE) for full terms.
