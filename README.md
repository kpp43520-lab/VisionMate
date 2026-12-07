# VisionMate 工业视觉检测上位机

基于 WPF + .NET 10 的工业机器视觉检测上位机软件，实现从相机采集、图像处理、NG 判定、结果导出到 PLC 通信的完整检测流程。

## 这是什么 / 能用来做什么

VisionMate 是一套面向工业产线的**机器视觉检测软件**。在自动化产线上，产品（如零件、药片、电池极片）经过相机拍摄后，软件自动判断产品是否合格（OK/NG），并把结果通过 PLC 告诉产线：合格的流向下一工序，不合格的被剔除。

典型应用场景：

- **外观缺陷检测**：划痕、黑点、缺料、尺寸超差
- **有无检测**：螺丝是否漏装、标签是否贴歪
- **定位引导**：告诉机器人产品在什么位置
- **数据追溯**：每一次检测都有记录，NG 图像存档备查

即使没有真实工业相机和产线，本项目也内置了**模拟相机 + 模拟 PLC**，可以在普通 PC 上完整演示整条检测链路，适合学习和面试展示。

## 功能特性

### 图像采集
- 支持 **USB 真实相机** 与 **模拟相机** 两种模式，通过相机工厂（CameraFactory）一键切换
- 无硬件环境下使用 SimulatedCamera 生成模拟图像，开发调试零成本

### 视觉处理
- 基于 **OpenCvSharp** 的图像处理流水线：预处理 → 特征提取 → 缺陷判定
- 检测参数（VisionParameters）可视化可调，不同产品用不同配方

### 配方管理
- 一个配方 = 一套检测参数（阈值、区域、算法组合）
- 切换产品时加载对应配方，无需改代码
- 配方文件持久化到本地（recipes/ 目录）

### 检测结果与追溯
- 检测历史记录（InspectionHistory）：谁、何时、检测了什么、结果如何
- **NG 图像自动存档**（NgImageStorage）：不合格品图像单独保存，方便复盘
- 统计分析（InspectionStatistics）：良品率、班次产量、缺陷分布
- **检测结果 CSV 导出**：直接对接 Excel，方便做报表

### PLC 通信
- TCP 客户端（TcpPlcClient）对接真实 PLC
- **心跳监测**（PlcHeartbeatMonitor）：断线自动告警
- 内置 **模拟 PLC 服务器**（SimulatedPlcServer），无 PLC 时也能联调

### 日志与诊断
- 操作审计（AuditLog）：关键操作全部留痕，满足产线追溯要求
- 系统诊断报告（SystemDiagnostics）：一键检查相机、PLC、存储状态
- 应用日志（ApplicationLog）：运行日志分级输出

### 架构
- **MVVM** 模式：ViewModel + RelayCommand，界面（XAML）与逻辑完全解耦
- 服务层（Services）：每个业务一个服务类，职责单一，便于单元测试

## 技术栈

| 类别 | 技术 | 在项目中的用途 |
|---|---|---|
| 语言 | C# 12 | 全部业务逻辑 |
| 运行时 | .NET 10 | 应用宿主 |
| UI 框架 | WPF (XAML) | 主界面、实时画面、操作面板 |
| 架构模式 | MVVM | MainViewModel + ViewModelBase + RelayCommand |
| 机器视觉 | OpenCvSharp | 图像处理、缺陷检测算法 |
| 工业通信 | TCP/IP Socket | 与 PLC 通信、心跳监测 |
| 数据存储 | 本地文件（JSON/CSV） | 配方、检测记录、NG 图像 |
| 单元测试 | xUnit | Services 层各模块测试 |
| 稳定性测试 | 自定义 Runner | 长时间运行压力验证 |

## 项目结构

```
VisionMate/
├── Camera/          # 相机抽象：ICamera、USB相机、模拟相机、工厂
├── Vision/         # 视觉处理：VisionProcessor、样本图生成
├── Services/        # 业务服务：采集、配方、历史、统计、导出、日志
├── Models/          # 数据模型：检测记录、结果、统计、诊断
├── Communication/   # PLC 通信：TCP客户端、模拟服务器、心跳监测
├── ViewModels/      # MVVM：MainViewModel、ViewModelBase
├── Commands/        # RelayCommand
├── tests/           # 单元测试项目
├── tools/           # 稳定性测试运行器
├── recipes/         # 检测配方文件
└── scripts/        # 构建/发布脚本
```

## 环境要求

- .NET 10 SDK
- Windows 10/11（WPF 仅支持 Windows）
- Visual Studio 2022 或 Rider（可选）

## 快速开始

```bash
# 克隆
git clone https://github.com/kpp43520-lab/VisionMate.git
cd VisionMate

# 还原依赖
dotnet restore

# 运行
dotnet run --project IndustrialVisionStudent.csproj
```

无真实相机时，软件默认使用 **SimulatedCamera** 模拟采集，可直接体验完整流程。

## 运行测试

```bash
dotnet test tests/IndustrialVisionStudent.Tests/IndustrialVisionStudent.Tests.csproj
```

## 路线图

- [ ] 增加更多相机品牌支持（海康、大华、巴斯勒）
- [ ] 视觉算法插件化
- [ ] 检测结果 Web 看板
- [ ] OPC UA 通信

## 许可证

MIT
