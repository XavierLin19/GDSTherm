<div align="center">

# GDSTherm

**集成电路 GDSII/OASIS → 三维 BEOL 几何重建与三维稳态温度场 FEM 仿真桌面软件**

<p>
  <a href="README.md">
    <img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2563EB?style=for-the-badge" alt="简体中文" />
  </a>
  <a href="README_EN.md">
    <img src="https://img.shields.io/badge/Language-English-64748B?style=for-the-badge" alt="English" />
  </a>
</p>

<p>
  <a href="https://github.com/XavierLin19/GDSTherm/releases/latest">
    <img src="https://img.shields.io/github/v/release/XavierLin19/GDSTherm?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC&color=16A34A&style=flat-square" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%20x64%20%7C%20Linux%20x64-0EA5E9?style=flat-square" alt="Platform" />
  <a href="docs/USER_MANUAL.md">
    <img src="https://img.shields.io/badge/Docs-%E7%94%A8%E6%88%B7%E4%BD%BF%E7%94%A8%E6%89%8B%E5%86%8C-F59E0B?style=flat-square" alt="User Manual" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-Binary%20Distribution-475569?style=flat-square" alt="License" />
  </a>
</p>

<p>
  <a href="https://github.com/XavierLin19/GDSTherm/releases/latest">
    <img src="https://img.shields.io/badge/%E2%AC%87%20%E4%B8%8B%E8%BD%BD%20GDSTherm%20v3.0%20(Windows%20.exe%20%2F%20Linux)-DC2626?style=for-the-badge" alt="Download GDSTherm" />
  </a>
</p>

</div>

## GDSTherm 3.0

新版默认打开七步桌面工作台：左侧设参数，顶部执行，底部查看真实进度。完整解压后直接启动 **GDSTherm.exe**（Windows）或 **GDSTherm**（Linux），无需 CMD 启动器。参见 [3.0 发布说明](docs/RELEASE_NOTES_v3.0.md) 和 [第三方组件声明](docs/THIRD_PARTY_NOTICES.md)。

---

**GDSTherm** 是一款面向集成电路（IC）后道互连（BEOL）的桌面级 **三维几何复原与热仿真** 软件，提供 Windows 与 Linux 免安装绿色便携版，开箱即用。

> 📖 **完整图文教程**：[用户使用手册 (docs/USER_MANUAL.md)](docs/USER_MANUAL.md)

---

## 核心特性

### 1. 二维版图到仿真级三维 BEOL 几何重建
- **内置 5 套主流工艺库与 README 同款示例版图 (`v2.1.1+` 对齐)**：`SkyWater SKY130 (130nm, spm 32 位乘法器)`、`FreePDK45 (45nm, 4 位寄存器加法器)`、`IHP SG13G2 (130nm BiCMOS RF 螺旋电感)`、`ASAP7 (7nm FinFET, 门控时钟 DFF 流水线)`、`ASAP5 (5nm GAA/EUV, 4×4 6T-SRAM 存储阵列)`；
- **自定义 PDK 接入**：支持直接导入 `stackup.yaml`，或自动解析外部工艺文件（`.ict` / `.lef` / `.tlef` / `.tech` + 可选 `.lyp` / `.map`）；
- **高保真工艺建模**：支持正交拉伸、工艺感知（梯形倾斜通孔 + 大马士革 `Cu` 核 / `TaN` 阻挡层双壳）、局部高速 ROI 裁剪，以及**自动贴合最高激活金属层高度**的层间介质腔体；
- **多格式无损导出**：
  - **STL**：严格 2-流形水密网格（0 开放边、0 非流形边），可直接导入 **COMSOL Multiphysics** 形成完整实体对象与联合体求解域；
  - **STEP (B-Rep)**：基于内置 `Gmsh OCC` 引擎的精确解析实体装配体（零冗余 `OCP` 体积，含分层挖空介质腔体），适配 **COMSOL / Ansys HFSS / Q3D**；
  - **GLB (PBR)**、**Gmsh (`.msh`)** 与 **VTK (`.vtu`)**；
- **360° 无死角三维交互视口**：无万向锁自由旋转、Z 轴缩放/爆炸/剖切与逐层显隐，并内置定量体积守恒、水密流形与 2D/3D 电气网表等价性验证。

![四套主流工艺库三维 BEOL 互连几何复原](assets/gdstherm_4pdk_beol.png)

---

### 2. 内置三维稳态温度场 FEM 求解器、高速三维视口与 Jet 热云图 (`v2.1.2`)
- **P1 全链路性能与轻量化升级 (`v2.1.2` 新增)**：
  - **两级粗网格预处理 PCG 热求解器 (`PCG-2Level-AMG`)** + 矩阵无逆装配，大幅缩短热仿真求解耗时；
  - **深宽比自适应共形四面体网格**与定向 Z 轴剖分，在保持 `minSICN > 0.05` 与零负雅可比的同时精简网格规模；
  - **矢量化 NumPy 三维扫描线渲染管线**与拖拽 `0.5×` LOD 加速，`93k` 三角面版图交互帧响应提速约 `7–9×`；
  - **内置 Gmsh OCC STEP 引擎（移除冗余 `OCP` 依赖）** 与深度裁剪打包，大幅缩减免安装压缩包体积。
- **内置电介质材料库（下拉即选）**：支持 `SiO2 (1.38)`、`FSG (1.15)`、`Dense SiCOH / OSG (0.45)`、`Porous SiCOH (0.25)`、`Ultra-Low-k / Porous OSG (0.15)`、`Si3N4 (18.0)` 及自定义热导率；电介质域厚度自动同步贴合实际三维仿真网格 Z 跨度；
- **PDK 原生逐层金属解析 + 尺寸效应自动赋值 (`v2.1.1` 起默认启用)**：
  - 默认模式 **`按工艺库各层默认 (PDK Stackup)` (`--metal auto`)** 自动读取各层原生材料（如 `TiN`、`Al`、`AlCu`、`Co`、`W`、`Cu`），对属于 **`Cu`、`Ru`、`W`、`Co`、`Mo`** 的层按 `AR = 1` / `AR = 2` 三参数尺寸效应模型与最新体材料参考热导率（`Cu=402.0`, `Ru=120.8`, `W=179.1`, `Co=99.0`, `Mo=138.0` $\mathrm{W/(m\cdot K)}$）自动赋值：
    $$\kappa_{\text{tot}}(L) = \kappa_\infty - \frac{A}{L + L_0}$$
    并保留 `TiN`/`Al`/`AlCu` 等原生工艺热导率，同时支持**全局金属覆盖**与**单层独立切换**；
- **金属/电介质界面热阻（ITR）开关与自定义（`v2.1.0` 新增）**：
  - 支持在热仿真中一键开启/关闭界面热阻，基于共形四面体网格**自动识别全部金属互连层 / 通孔层与电介质的接触面**（金属–通孔接触面保持连续），通过零厚度双节点界面热导单元精确捕捉界面温跃；
  - 内置 5 组 `Metal/SiO2` 基准预设（`Cu/SiO2 = 3.48e-8`、`Co/SiO2 = 2.58e-8`、`W/SiO2 = 5.11e-8`、`Mo/SiO2 = 6.55e-8`、`Ru/SiO2 = 3.29e-8` $\mathrm{m^2\cdot K/W}$），同时支持**全局统一自定义**与**单层表格双击覆写**，开关切换可直接复用缓存网格；非内置金属（如 `TiN`/`Al`/`AlCu`）在预设模式下安全默认按 `0`（理想连续）处理且支持自定义覆写；
- **灵活边界条件**：底面介质（`Zmin`）与顶面介质（`Zmax`）各自独立支持 **热流密度（Neumann，`W/cm²` / `W/m²`）** 或 **定温（Dirichlet，`K` / `°C`）**，侧面默认绝热；
- **大版图智能热点 ROI 引导与三维 Jet 色卡温度场可视化**：未裁剪且多边形数较多（`> 1,200`）的全芯片版图可一键采用中心 `15×15 µm` 热点窗口秒级求解；支持完整三维（含半透明介质透视）、仅金属+通孔、以及 **X / Y / Z 实时平面剖切截面**（含跨界面温跃可视化），并同步导出 ParaView 兼容的 `beol_thermal_result.vtu` 与定量热阻/等效热导率/界面温跃报告 `thermal_summary.json`。

![GDSTherm 三维温度场 FEM 仿真界面与 Jet 云图](assets/gdstherm_thermal_jet.png)

| 仅金属与通孔三维温度场 (Jet) | Y 方向实时剖切内部温度分布 (Jet) |
| :---: | :---: |
| ![金属与通孔温度分布](assets/gdstherm_thermal_conductors.png) | ![Y 剖切截面温度分布](assets/gdstherm_thermal_slice.png) |

---

## 典型工艺实测热仿真基准（底面 `100 W/cm²` 热流，顶面 `300 K` 定温）

| PDK 示例 | 电介质 ($\kappa$) | 金属 | 底层特征线宽 → $\kappa$ (`W/m·K`) | 四面体网格数 | 最高温升 $\Delta T$ | 等效 $\kappa_{\text{eff},z}$ (`W/m·K`) | 能量守恒误差 |
| :--- | :--- | :---: | :--- | :---: | :---: | :---: | :---: |
| **SKY130** (130nm) | `SiO2` (`1.38`) | `Cu` | `li1`: `1200 nm` → `384.60` | `28,236` | `3.070 K` | `2.4798` | `9.83e-10%` |
| **FreePDK45** (45nm) | `Dense_SiCOH` (`0.45`) | `Cu` | `contact`: `70 nm` → `241.49` | `247,488` | `9.627 K` | `1.4348` | `8.45e-08%` |
| **ASAP7** (7nm) | `Porous_SiCOH` (`0.25`) | `Ru` | `LISD`: `22 nm` → `76.83` | `169,428` | `1.923 K` | `0.3114` | `4.05e-09%` |
| **ASAP5** (5nm) | `ULK_OSG` (`0.15`) | `Cu` | `SDT`: `14 nm` → `88.96` | `586,176` | `2.571 K` | `0.2388` | `1.28e-08%` |

---

## 快速开始（免安装）

> [!IMPORTANT]
> 请在 **[Releases 页面](https://github.com/XavierLin19/GDSTherm/releases/latest)** 的 `Assets` 列表中直接下载 **`GDSTherm-Windows-x64.zip`** 或 **`GDSTherm-Linux-x64.zip`**。页面下方的 **`Source code (zip)`** 与 **`Source code (tar.gz)`** 为 GitHub 平台对所有发布版本自动生成的仓库归档（本公开仓库仅含文档、不含可执行程序与源代码），**请勿下载使用**。

### Windows 64 位
1. 在 **[Releases 页面](https://github.com/XavierLin19/GDSTherm/releases/latest)** 下载 **`GDSTherm-Windows-x64.zip`**；
2. 完整解压到不含中文或空格的路径（例如 `D:\Tools\GDSTherm\`）；
3. 双击 **`GDSTherm.exe`** 启动图形界面，或在终端运行 **`gdstherm-cli.exe --help`** 进行命令行批处理。

### Linux 64 位
1. 下载 **`GDSTherm-Linux-x64.zip`** 并解压；
2. 运行 `./GDSTherm` 启动桌面工作台，或 `./gdstherm-cli --help` 调用命令行工具。

详细图文操作步骤、自定义 PDK 接入与 COMSOL / Ansys / ParaView 导入指南请参阅 **[用户使用手册 (docs/USER_MANUAL.md)](docs/USER_MANUAL.md)**。

---

## 学术引用

如果您在学术论文、学位论文、科研报告或学术会议等**学术相关活动**中使用了 **GDSTherm**，请引用以下三篇文献：

1. Yonglin Xia, Weikang Li, Yufei Sheng, Xinyu Zhang, Huaqing Xie, and Hua Bao. "Multiscale thermal modeling of advanced back-end-of-line stacks considering size effects and nanoscale interfaces." *International Journal of Thermal Sciences*, 230 (2026): 111147. https://doi.org/10.1016/j.ijthermalsci.2026.111147
2. Yonglin Xia, Xinyu Zhang, Ao Wang, Yufei Sheng, Han Xie, and Hua Bao, *"Critical factors influencing electron and phonon thermal conductivity in metallic materials using first-principles calculations,"* *Journal of Physics: Condensed Matter*, 37(5), 055701 (2025). https://doi.org/10.1088/1361-648X/ad8f82
3. Ao Wang and Hua Bao, *"Size-dependent thermal transport properties of advanced metallic nanowire interconnects,"* *Applied Physics Letters*, 124(21), 212202 (2024). https://doi.org/10.1063/5.0206103

---

## 许可说明

本仓库仅提供 **GDSTherm** 的预编译可执行程序与使用文档。用户可免费下载并使用预编译二进制文件进行科研、教学与工程评估；软件源代码保留所有权利，详见 [LICENSE](LICENSE)。
