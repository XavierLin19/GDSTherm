# GDSTherm 用户使用手册

## GDSTherm 3.0 快速入门

完整解压便携包后，在 Windows 双击 **GDSTherm.exe**，在 Linux 启动
**GDSTherm**。默认打开左上角标为 **v3.0** 的新桌面工作台，不需要浏览器、
联网服务或额外的 CMD 启动器。旧版桌面界面仍可通过命令行参数
**--legacy-workbench** 打开，原 CLI 子命令保持可用。

新版按七步工作流组织：**导入版图 → 重建模型 → 几何验证 → 生成网格 →
运行热仿真 → 结果分析 → 导出文件**。左侧更改当前步骤参数，顶部执行该步骤。
重建、几何验证、网格和热仿真在底部运行日志区显示各自的实际进度。
几何验证页直接显示报告，其他图形视图仍保留视图工具。

在第 5 步底部点 **检查物性与界面参数**，可查看实际金属、线宽、厚度、
深宽比、热导率及面热阻。改变某层金属会更新该行结果，下一次求解会采用它；
界面热阻关闭时显示 0。按材料预设会按层赋值，非 SiO₂ 电介质下预设仍是
金属/SiO₂ 参考值，不代表该材料界面的实测值。

外部 Tech LEF 支持可选图层映射。若某层被映射筛掉或使用回退层号，导入时
会点名提示。做定量仿真前，应确认金属与通孔都出现在模型中，并核对层高和厚度。
大型版图的二维概览可能采用抽样显示；重建不使用抽样数据。

以下的求解、工艺说明和 CLI 示例可继续参考；部分界面截图或按钮路径来自旧版。

> **版本**：`v2.1.2`  
> **适用对象**：集成电路版图工程师、热-电多物理场仿真工程师、封装/互连研究人员及微电子专业学生  
> **核心功能**：将二维 **GDSII (`.gds`) / OASIS (`.oas`)** 版图一键重建为**水密三维 BEOL（后道互连）几何模型**，并内置**三维稳态温度场有限元（FEM）求解器**（含 PDK 原生金属解析、金属纳米线尺寸效应热导率拟合模型、金属/电介质界面热阻 ITR 建模、Low-k 电介质库与 **Jet 色卡**三维温度场可视化）。

---

## 目录

1. [软件简介与整体流程](#1-软件简介与整体流程)
2. [下载与免安装启动（Windows / Linux）](#2-下载与免安装启动windows--linux)
3. [图形界面（GUI）教程：5 分钟完成三维 BEOL 几何重建](#3-图形界面gui教程5-分钟完成三维-beol-几何重建)
4. [三维稳态温度场 FEM 求解与 Jet 云图可视化](#4-三维稳态温度场-fem-求解与-jet-云图可视化)
5. [命令行（CLI）批处理教程与参数速查](#5-命令行cli批处理教程与参数速查)
6. [自定义工艺库（PDK）接入与文件作用说明](#6-自定义工艺库pdk接入与文件作用说明)
7. [输出文件说明与 COMSOL / Ansys / ParaView 导入指南](#7-输出文件说明与-comsol--ansys--paraview-导入指南)
8. [常见问题排查（FAQ）](#8-常见问题排查faq)

---

## 1. 软件简介与整体流程

在芯片设计中，**GDSII / OASIS** 文件只记录了每一层金属和通孔的二维平面图形（`X, Y` 坐标），并未包含 Z 轴高度、厚度、材料属性与通孔侧壁倾角。

**GDSTherm** 将 **二维版图（GDS/OAS）** 与 **工艺堆叠定义（`stackup.yaml`）** 结合，提供从二维版图到三维多物理场热仿真的端到端工作流：

```mermaid
flowchart LR
    A["1. 选择工艺库\n(内置 5 种 PDK 或自定义工艺)"] --> C["GDSTherm 核心引擎\n(ROI裁剪 / 2D清洗 / 3D重建)"]
    B["2. 选择版图来源\n(内置命名示例 或 本地 GDS/OAS)"] --> C
    C --> D["三维几何导出\n(.stl / .glb / .step / .msh / .vtu)"]
    C --> E["定量几何与网表验证\n(体积 / 水密 / 2D-3D 网表一致)"]
    C --> F["内置 3D 温度场 FEM 求解\n(PDK原生 / Cu/Ru/W/Co/Mo 尺寸效应 + Low-k)"]
    F --> G["Jet 色卡三维温度分布\n(360°交互 / XYZ剖切 / ParaView .vtu)"]
```

### 内置开箱即用的 5 种主流 PDK 与示例版图

软件已内置 5 套经过全流程验证的主流工艺叠层，并支持通过 **`其他 / 自定义工艺库...`** 接入任意外部商业或学术 PDK：

| GUI 工艺库下拉选项 | 工艺节点 | 内置示例版图文件名 | 金属层数与典型材料 |
| :--- | :--- | :--- | :--- |
| `SkyWater SKY130 (130nm 6M)` | 130nm CMOS | `sky130_spm_32b_multiplier.gds` | `li1` (TiN) + `met1`–`met5` (Al) + W 通孔 |
| `FreePDK45 / Nangate45 (45nm 10M)` | 45nm CMOS | `freepdk45_rca4_registered_adder.gds` | `contact` (W) + `metal1`–`metal10` (Cu/TaN) |
| `IHP SG13G2 (130nm BiCMOS RF 7M)` | 130nm BiCMOS | `ihp_sg13g2_rf_octagonal_inductor.gds` | `Metal1`–`Metal5` + 超厚射频 `TopMetal1/2` (AlCu) |
| `ASAP7 (7nm FinFET Cu/TaN 9M)` | 7nm FinFET | `asap7_7nm_clock_gated_dff_pipeline.gds` | `LIG/LISD/V0` (Co) + `M1`–`M9` (1D EUV SAV Cu/TaN) |
| `ASAP5 (5nm GAA/EUV Cu/TaN 12M)` | 5nm GAA/EUV | `asap5_5nm_6t_sram_4x4_array.gds` | `SDT/COSD/COG` (Co) + `M1`–`M12` (5nm 1D 等宽 + SAV) |
| `其他 / 自定义工艺库...` | 任意工艺节点 | 导入用户本地 `.gds` / `.oas` | 支持 `stackup.yaml` 或自动解析 `.ict / .lef / .tech` |

---

## 2. 下载与免安装启动（Windows / Linux）

> **下载提示**：请在 **[GDSTherm Releases 页面](https://github.com/XavierLin19/GDSTherm/releases/latest)** 的 `Assets` 列表中直接下载 **`GDSTherm-Windows-x64.zip`**（Windows）或 **`GDSTherm-Linux-x64.zip`**（Linux）。页面底部的 `Source code (zip)` / `Source code (tar.gz)` 为 GitHub 对所有发布标签自动生成的空源码归档，**不包含可执行软件，请勿下载**。

### Windows 64 位免安装版（推荐）

1. 前往 **[GDSTherm Releases 页面](https://github.com/XavierLin19/GDSTherm/releases/latest)** 下载 **`GDSTherm-Windows-x64.zip`**。
2. 将压缩包**完整解压**到不含中文或空格的目录（例如 `D:\Tools\GDSTherm\`）。
   > **注意**：请勿在压缩包内直接运行，也不要单独把 `.exe` 移出文件夹，程序需要同目录下的 `_internal/` 运行库。
3. 解压后包含两个可执行程序：
   - **`GDSTherm.exe`**：双击启动图形化桌面工作台；
   - **`gdstherm-cli.exe`**：命令行程序，可在 PowerShell / CMD 中用于批处理和参数扫描。

### Linux 64 位便携版

1. 下载 **`GDSTherm-Linux-x64.zip`** 并解压：
   ```bash
   unzip GDSTherm-Linux-x64.zip -d ~/Tools/
   cd ~/Tools/GDSTherm
   ```
2. 启动图形界面或命令行：
   ```bash
   ./GDSTherm                 # 启动图形桌面工作台
   ./gdstherm-cli --help      # 查看命令行帮助
   ```

---

## 3. 图形界面（GUI）教程：5 分钟完成三维 BEOL 几何重建

打开 **`GDSTherm.exe`** 后，界面采用清晰的 **左控右显** 引导式布局（适配 Windows 1080p/2K/4K 高分屏 DPI 缩放）：
- **左侧 4 步引导面板**：`1. 选择工艺库` → `2. 选择版图来源` → `3. ROI 裁剪与三维重建参数` → `4. 导出格式与执行`；
- **右侧 4 大功能选项卡**：
  1. `三维交互视口 (3D Viewport)`
  2. `工艺堆叠表编辑 (Stackup YAML)`
  3. `定量验收与热导率报告 (Validation)`
  4. `三维温度场仿真 (FEM / Jet)`

### 第 1 步：选择工艺库（`1. 选择工艺库 (PDK Stackup)`）
- **内置工艺库**：下拉选中 5 种工艺库之一，自动加载叠层参数并更新右侧堆叠表；
- **自定义工艺库**：选择下拉框最后一项 **`其他 / 自定义工艺库...`**，可通过 **方式 A（导入 `stackup.yaml`）** 或 **方式 B（解析 `.ict / .lef / .tech` + 可选 `.lyp / .map`）** 加载任意外部工艺。

### 第 2 步：选择版图来源（`2. 选择版图来源 (GDSII / OASIS)`）
- **`加载当前工艺示例版图`**：自动列出当前 PDK 对应的命名示例版图，点击左下角 **`▶ 开始三维几何重建与导出`** 即可在数秒内体验三维重建；
- **`导入本地版图文件`**：选择你自己的 `.gds` / `.oas` 文件，并在 `Top Cell` 下拉框确认目标顶层单元。

### 第 3 步：设置 ROI 裁剪与三维重建参数

| 界面选项 | 推荐设置 | 作用说明 |
| :--- | :--- | :--- |
| **`启用局部 ROI 窗口裁剪`** | 小单元不勾选；大模块/全芯片**建议勾选** | 输入 `Xmin / Xmax / Ymin / Ymax`（单位 `um`），在扁平化前高速裁切热点局部窗口。 |
| **`建模模式`** | 默认 **`Mode B: 工艺感知`** | **Mode A (`prismatic`)**：垂直正交拉伸；<br/>**Mode B (`process-aware`)**：支持梯形倾斜通孔与大马士革 Cu 核 + TaN 阻挡层双壳结构。 |
| **`构建层间介质腔体`** | 仿真/COMSOL 导入时**勾选** | 生成包覆导体的层间介质实体，顶面高度自动贴合**当前版图最高激活层 `z_max` + 顶部盖层厚度**。 |
| **`含 Dummy Fill`** | 按需勾选 | 包含版图中的 CMP 冗余金属填充图形。 |
| **`通孔Z重叠(um)`** | `0.001`~`0.002` | 给通孔上下端增加 1–2 nm 搭接量，保证合并导体水密连通。 |
| **`短边简化(um)`** | 130nm/RF 选 `0.002`；5nm/7nm 选 `0.0` | 清理圆弧/斜角极短冗余边，减小面片数。 |

### 第 4 步：导出格式与 360° 交互查看
- 勾选需要的导出格式（`GLB`、`STL`、`STEP`、`Gmsh .msh`、`VTK .vtu`），点击 **`▶ 开始三维几何重建与导出`**；
- 在 **`三维交互视口 (3D Viewport)`** 中支持 **360° 无死角自由旋转**（左键拖拽旋转、`Shift+左键` 滚转、右键平移、滚轮缩放、双击复位），并可调节 `Z缩放`、`Z爆炸`、`Z剖切` 与逐层显隐；
- 点击 **`✔ 运行定量几何、拓扑与网表验证`** 可自动校核体积守恒、水密流形与 2D/3D 电气连通性（0 假开路 / 0 假短路），并生成 `validation_report.html`。

---

## 4. 三维稳态温度场 FEM 求解与 Jet 云图可视化

切换到右侧 **`三维温度场仿真 (FEM / Jet)`** 选项卡，无需外部商业求解器即可一键运行三维稳态导热有限元仿真。

### 4.1 内置电介质与金属尺寸效应材料库
1. **电介质类型（下拉选择，自动赋值）**：
   - `SiO2 (TEOS / 常规氧化硅, k≈3.9)`：$\kappa = 1.38\text{ W·m}^{-1}\text{·K}^{-1}$
   - `FSG (氟掺杂氧化硅 Low-k, k≈3.5)`：$\kappa = 1.15\text{ W·m}^{-1}\text{·K}^{-1}$
   - `Dense SiCOH / OSG (致密 Low-k, k≈2.9)`：$\kappa = 0.45\text{ W·m}^{-1}\text{·K}^{-1}$
   - `Porous SiCOH (多孔 Low-k, k≈2.5)`：$\kappa = 0.25\text{ W·m}^{-1}\text{·K}^{-1}$
   - `Ultra-Low-k / Porous OSG (超低 k, k≈2.1)`：$\kappa = 0.15\text{ W·m}^{-1}\text{·K}^{-1}$
   - `Si3N4 (氮化硅钝化/刻蚀阻挡层, k≈7.0)`：$\kappa = 18.0\text{ W·m}^{-1}\text{·K}^{-1}$
   - `自定义电介质 (Custom)`：手动输入任意 $\kappa$ 值
   - *切换 PDK 时会自动推荐对应节点的典型 Low-k 电介质。*

2. **金属互连与通孔尺寸效应自动赋值（默认按 PDK 各层原生材料，支持 `Cu`/`Ru`/`W`/`Co`/`Mo` 全局或单层覆盖）**：
   - 默认模式为 **`按工艺库各层默认 (PDK Stackup)`**：自动读取各层工艺堆叠中定义的原生金属（例如 SKY130 的 `li1=TiN`、`met1–met5=Al`、`via=W`，ASAP5/7 的 `SDT/LISD/V0=Co`、`M1–M12=Cu`）。若某层金属属于 `Cu / Ru / W / Co / Mo`，软件自动提取特征线宽 $L$（`nm`）与层厚 $H$（`nm`）并按三参数渐近尺寸效应拟合公式计算有效热导率；其余工艺材料（如 `TiN`、`Al`、`AlCu`）则保留 PDK 原生热导率：
     $$\kappa_{\text{tot}}(L) = \kappa_\infty - \frac{A}{L + L_0}$$
   - 内置全部 5 种金属在 `AR = 1` 与 `AR = 2` 下的 10 组高精度拟合参数，支持：
     - **`自动 (按 H/L 线性插值 AR1/AR2)`**（推荐）
     - **`强制 AR = 1`** / **`强制 AR = 2`**
   - 支持切换为全局覆盖（全部导体层设为 `Cu/Ru/W/Co/Mo`），亦可在预览表中**按单层独立切换金属类型**（例如先进节点底层 `M1–M3/Via` 设为 `Ru/Co/Mo/W`，上层设为 `Cu`）。

### 4.2 金属–电介质界面热阻（ITR）开关与自定义（`v2.1.0` 新增）
- **界面热阻总开关**：在 **`3. 界面热阻设置 (Metal/Dielectric ITR)`** 中勾选 **`考虑金属/电介质界面热阻 (自动识别接触面)`**（默认关闭，以保持与理想连续界面结果兼容）。
- **自动接触面识别机制**：求解器直接基于共形四面体网格中的材料分组，自动识别所有 **金属互连层 (`metal`) / 通孔层 (`via`) 与电介质背景域 (`dielectric`)** 共享的三角接触面，并在内存中完成双节点分裂与零厚度界面热导单元装配（而 **金属–通孔之间** 仍严格保持温度与热流连续）；支持直接复用缓存的 `.msh` 网格。
- **内置 `Metal/SiO2` 界面热阻预设表**（在「按金属材料预设」模式下自动按各层实际金属匹配）：

| 界面 (Interface) | 参考温跃 $\Delta T$ (K) | $h_{\mathrm{pp}}$ ($\mathrm{MW/(m^2\cdot K)}$) | 预设 ITR ($\mathrm{m^2\cdot K/W}$) |
| :--- | :---: | :---: | :---: |
| **`Cu/SiO2`** | 86.4 | 29.7 | `3.48e-8` |
| **`Co/SiO2`** | 83.6 | 38.9 | `2.58e-8` |
| **`W/SiO2`** | 89.1 | 19.7 | `5.11e-8` |
| **`Mo/SiO2`** | 89.3 | 15.4 | `6.55e-8` |
| **`Ru/SiO2`** | 84.9 | 30.6 | `3.29e-8` |

- **自定义与单层覆写**：
  - 支持切换为 **`全局统一自定义值`**（提供 `×10⁻⁸ / ×10⁻⁹ / ×10⁻⁷ m²K/W` 与 `mm²·K/W` 单位换算）；
  - 支持在上方各层预览表的 **`ITR(e-8)`** 列**双击修改任意单层数值**（设为 `0` 表示该层等效理想连续，清空恢复默认）；
  - 若某层采用 PDK 原生非拟合材料（如 `TiN`、`Al`、`AlCu`），在「按金属材料预设」模式下将安全默认按 `0`（理想连续）处理，可随时通过全局自定义或双击该行 `ITR(e-8)` 列单独赋予界面热阻；
  - 若当前选择了 `SiO2` 以外的 Low-k 电介质，「按金属材料预设」仍使用对应金属的 `Metal/SiO2` 数值作为参考初值，可随时自定义覆写。
- **界面温跃诊断与可视化**：开启后将在结果摘要中输出自动识别的接触面片数、总接触面积（$\mu\text{m}^2$）、分裂双节点数以及**平均 / 最大界面温跃 $\Delta T_{\text{int}}$**；在 X/Y/Z 剖切截面与 ParaView `.vtu` 中均可直观观察跨界面的温度跳变。

### 4.3 边界条件设置
- **底面介质 (`Zmin`) 与顶面介质 (`Zmax`)**：均独立支持 **热流密度（Neumann，`W/cm²` 或 `W/m²`）** 或 **定温（Dirichlet，`K` 或 `°C`）**（至少一面需设为定温以保证参考温度唯一）；
- **四个侧面**：默认绝热边界条件（$q_n = 0$）；
- **内部金属 / 通孔 / 介质界面**：未勾选界面热阻时基于共形节点天然严格满足**温度连续与法向热流守恒**；勾选 ITR 后，金属/通孔–电介质界面遵循 $q_n = (T_m - T_d)/\text{ITR}$，金属–通孔界面保持连续。

### 4.4 三维 Jet 色卡温度分布查看与结果导出
1. 选择网格精度（`快速 / 标准 / 精细`），点击 **`▶ 运行三维温度场 FEM 求解 (Jet 云图)`**；
   > **大版图热仿真提示**：当未启用 ROI 裁剪且版图包含超过 `1,200` 个多边形（例如 SKY130 `spm` 全芯片 32 位乘法器）时，软件会自动提示是否裁取中心 `15 × 15 µm` 热点 ROI 进行秒级热仿真，您也可以在左侧步骤 3 手动勾选 ROI 指定任意感兴趣区域。
2. 求解完成后，在右侧 3D 视口中以标准 **Jet 色卡 + 色标尺** 展示三维温度分布，支持：
   - **`完整三维 (含介质)`** + **`半透介质`** 开关（透视内部热金属通道）；
   - **`仅金属+通孔`**（隐藏介质，单独查看各层互连与通孔温度分布）；
   - **`X / Y / Z 剖切截面`**（拖动剖切滑块实时切开介质与金属查看内部温度梯度及界面温跃）；
   - 一键切换 `K / °C`、保存高清 PNG 云图、打开结果目录获取 `beol_thermal_result.vtu`（可拖入 ParaView 二次分析）与 `thermal_summary.json`（含 $T_{\min}$ / $T_{\max}$ / $\Delta T$ / 等效纵向热导率 $\kappa_{\text{eff},z}$ / 等效热阻 $R_{\text{th}}$ / 界面热阻与温跃统计 / 能量守恒误差）。

---

## 5. 命令行（CLI）批处理教程与参数速查

在 Windows PowerShell / CMD 中使用 `gdstherm-cli.exe`（Linux 为 `./gdstherm-cli`）：

### 示例 1：三维几何重建与多格式导出
```bash
gdstherm-cli.exe build \
  --gds my_chip.gds \
  --stackup _internal/configs/pdks/asap5_beol_stackup.yaml \
  --mode process-aware \
  --include-dielectric \
  --via-z-overlap 0.001 \
  --workers 4 \
  --export stl,glb,step \
  --output out/my_chip_3d
```

### 示例 2：三维稳态温度场 FEM 批处理求解（含界面热阻 ITR）
```bash
gdstherm-cli.exe thermal \
  --gds my_sram.gds \
  --stackup _internal/configs/pdks/asap5_beol_stackup.yaml \
  --dielectric ULK_OSG \
  --metal auto \
  --ar-mode auto \
  --itr \
  --layer-itr "M1=4.2e-8,V1=5.11e-8" \
  --bottom-bc "flux:100W/cm2" \
  --top-bc "temp:300K" \
  --mesh-density standard \
  --output out/asap5_thermal_itr
```
> 若需对全部金属/通孔统一指定自定义界面热阻，可使用 `--itr-value 5.0e-8`；按金属种类覆写可使用 `--metal-itr "Cu=3.48e-8,Ru=3.29e-8"`。

> 说明：`--metal` 默认为 `auto`（按 `stackup.yaml` 各层原生材料分别赋值，若属 `Cu/Ru/W/Co/Mo` 则自动套用尺寸效应模型）；也可显式传入 `--metal Cu|Ru|W|Co|Mo` 统一覆盖全部导体层。对于全芯片大版图建议配合 `--roi xmin,ymin,xmax,ymax` 裁取热点窗口。

### 示例 3：大芯片局部 ROI 裁剪与验证
```bash
gdstherm-cli.exe build \
  --gds full_soc.gds \
  --top-cell cpu_top \
  --stackup _internal/configs/pdks/freepdk45_beol_stackup.yaml \
  --roi 100.0,200.0,150.0,250.0 \
  --mode process-aware \
  --export stl,glb \
  --output out/cpu_hotspot_50x50um

gdstherm-cli.exe validate \
  --gds full_soc.gds \
  --stackup _internal/configs/pdks/freepdk45_beol_stackup.yaml \
  --model-dir out/cpu_hotspot_50x50um \
  --report out/cpu_hotspot_50x50um/validation_report.html
```

### 常用参数速查

| 命令 | 关键参数 | 说明 |
| :--- | :--- | :--- |
| `build` | `--gds`, `--stackup`, `--roi`, `--mode`, `--include-dielectric`, `--export` | 三维重建与导出（支持 `stl,glb,step,msh,vtu`） |
| `thermal` | `--dielectric`, `--metal (auto/Cu/Ru/W/Co/Mo)`, `--ar-mode`, `--itr`, `--itr-value`, `--metal-itr`, `--layer-itr`, `--bottom-bc`, `--top-bc`, `--mesh-density`, `--roi` | 三维稳态温度场 FEM 求解（含界面热阻开关与自定义），输出 `.vtu` 与 `.json` |
| `validate` | `--gds`, `--stackup`, `--model-dir`, `--report` | 定量几何、水密流形与 2D/3D 电气网表验证 |
| `parse-pdk` | `--input (.ict/.lef/.tech)`, `--lyp`, `--map`, `--pdk-name`, `--output` | 自动解析外部 PDK 生成标准 `stackup.yaml` |

---

## 6. 自定义工艺库（PDK）接入与文件作用说明

由于 `.gds` / `.oas` 只含二维图形和数字层号，导入自定义工艺库时，软件提供 **方式 A（直接导入 `stackup.yaml`）** 和 **方式 B（自动解析原始工艺文件）**：

| 文件类型 | 来源 | 为 3D 建模提供的信息 |
| :--- | :--- | :--- |
| **`.yaml` (`stackup.yaml`)** | 本软件标准配置 | 一站式包含逻辑层名、GDS `(layer, datatype)`、`z_min`、`thickness`、材料、倾角、阻挡层与颜色。 |
| **`.ict`**（推荐首选） | 寄生参数提取（QRC / StarRC） | 最精准的导体/通孔 `height`/`thickness`、介质厚度与介电常数 $\varepsilon_r$；通常需搭配 `.map` 或 `.lyp`。 |
| **`.lef` / `.tlef`** | 数字后端（Innovus / OpenROAD） | `ROUTING`/`CUT` 层序、厚度、最小线宽与 DBU；通常需搭配 `.map` 或 `.lyp`。 |
| **`.tech`** | 开源 PDK（Magic / `open_pdks`） | 单文件同时包含 Z 轴高度 (`height`) 与 GDS 层号 (`calma`)，无需额外映射文件。 |
| **`.lyp` / `.map`**（可选） | KLayout / 代工厂流片映射表 | 将逻辑层名翻译为 GDS `(layer, datatype)` 数字编号（`.lyp` 还会提取配色）。 |

> 解析完成后可在右侧 **`工艺堆叠表编辑 (Stackup YAML)`** 中双击修改任意层参数，点击 **`导出当前 stackup.yaml...`** 存档复用。

---

## 7. 输出文件说明与 COMSOL / Ansys / ParaView 导入指南

| 输出文件 | 推荐下游软件 | 导入要点 |
| :--- | :--- | :--- |
| **`beol_combined.stl`** | COMSOL / Blender / 3D 打印 | 严格 2-流形（0 开放边、0 非流形边）。勾选介质腔体时输出「1 个外包介质盒 + 全部独立水密导体」，导入 COMSOL（单位设为 `µm`）后形成 `1 + N` 个实体对象，点击「形成联合体 (`fin`)」即可精准划分 1 个镂空介质域 + N 个金属域。 |
| **`beol_dielectric_cavity.stl`** / **`beol_conductors.stl`** | COMSOL / MeshLab | 独立布尔镂空介质腔体 STL 与纯导体 STL。 |
| **`beol_model.step`** | **COMSOL / Ansys HFSS & Q3D**（首选） | OpenCASCADE 解析 B-Rep 实体模型（含分层精确挖空的介质腔体），导入时长度单位设为 **Micrometers (`um`)**。 |
| **`beol_model.glb`** | Blender / Web / 演示汇报 | 多节点 PBR 金属与半透明介质 3D 模型。 |
| **`beol_thermal_result.vtu`** / **`beol_conformal.vtu`** | **ParaView** | 包含节点温度 `temperature_K` / `temperature_C`、单元热导率 `thermal_conductivity_W_mK` 与热流密度矢量 `heat_flux_W_m2`，在 ParaView 中直接选 Jet 色卡并添加 `Clip` 滤镜即可做深度后处理。 |

---

## 8. 常见问题排查（FAQ）

1. **运行完三维重建但视口为空？**  
   请用 KLayout 检查 GDS 图层号 `(layer, datatype)` 是否与当前工艺库匹配，确认 `Top Cell` 选对，并检查是否误勾选了范围不匹配的 `ROI`。
2. **勾选「构建层间介质腔体」后，介质总高度如何确定？**  
   介质顶面自动贴合**当前版图实际激活的最高金属层 `z_max` + 顶部钝化盖层厚度**（例如 ASAP5 4×4 SRAM 仅布线至 `M6`，介质高度自动贴合至 `0.514 µm`），避免产生无意义的空介质块。
3. **温度场仿真提示“底面和顶面不能同时设为热流边界”？**  
   稳态导热方程若上下表面全为热流（纯 Neumann 边界）且侧面绝热，缺少参考温度点会导致解不唯一。请至少将底面或顶面之一设为 **定温（Dirichlet）**。
4. **在外部软件中打开 `.stl` 尺寸显示为“毫米”？**  
   STL 格式本身不含物理单位，GDSTherm 输出坐标统一为 **微米 (`µm`)**，在 COMSOL / Ansys / Blender 中将导入长度单位设为 `µm` 即可。
