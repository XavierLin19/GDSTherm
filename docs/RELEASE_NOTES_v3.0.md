# GDSTherm 3.0 发布说明 / Release Notes

这次更新主要重做了 **桌面界面和操作流程**。GDSTherm 直接打开新版工作台：
左侧设置当前步骤参数，顶部执行，底部查看日志和真实进度。新版是本地桌面程序，
无需浏览器、联网服务或 CMD 启动器。

## 下载与启动 / Download and launch

- Windows x64：下载 **GDSTherm-Windows-x64.zip**，完整解压后双击 **GDSTherm.exe**。
- Linux x64：下载 **GDSTherm-Linux-x64.zip**，解压后执行 **./GDSTherm**。
- 左上角显示 **v3.0**。如需旧界面，可用 **--legacy-workbench** 启动；
  原命令行功能保留。可使用 **SHA256SUMS.txt** 检查下载文件。

公开仓库提供文档和预编译便携包。GitHub 自动显示的 **Source code** 压缩包是
公开文档仓库的快照，不含 GDSTherm 的私有实现，也不是安装包。

## 主要变化 / What’s new

1. **七步工作流**：导入版图、重建模型、几何验证、生成网格、运行热仿真、
   结果分析、导出文件。验证页专注显示报告；重建、验证、网格和求解各有真实进度。
2. **图形与结果分析**：三维旋转、投影、分层显示及半透电介质可用于检查互连和通孔；
   结果页显示温度、等效热阻和纵向等效热导率；温度场可导出 VTK、VTU 或 DAT。
3. **物性与界面热阻**：一处查看实际材料、尺寸、热导率和界面热阻。修改单层金属后
   可直接看到热导率更新，下一次求解复用有效热网格。材料预设按层使用，关闭界面热阻
   时表中显示 0。新版修复了部分开界面热阻算例的长时间求解停顿，没有放宽收敛标准。
4. **自定义工艺与大版图**：保留 YAML，并支持外部 Tech LEF/TLEF、Magic TECH 和 ICT；
   解析时提示漏映射或回退的层。大型版图可用抽样概览快速打开；重建仍读取原始几何。

## English summary

GDSTherm 3.0 introduces a new native desktop workbench and a seven-step workflow.
Run the portable executable directly; no launcher script or browser is required.
The release adds native rebuild and validation progress, clearer layer-by-layer
material and interface settings, independent geometry and thermal exports, and a
responsive overview for large layouts without simplifying the reconstruction input.

See [the user manual](https://github.com/XavierLin19/GDSTherm/blob/main/docs/USER_MANUAL.md)
for the workflow, and the included **THIRD_PARTY_NOTICES.md** for dependency notices.
