<div align="center">

<img src="https://raw.githubusercontent.com/TechCasey/TechCasey/main/assets/profile-banner.svg" width="100%" alt="Casey lee - 嵌入式开发工程师 与 产品经理" />

<br />

<img src="https://github.com/TechCasey.png?size=160" width="128" alt="Casey lee 的 GitHub 头像" />

<h1 align="center">Casey lee</h1>

<p align="center">
  <strong>嵌入式开发工程师 × 产品经理</strong><br />
  Embedded Engineer &amp; Product Thinker<br />
  把需求想清楚，也把固件写进现场
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Building-6c63ff?style=for-the-badge" alt="Building" />
  <img src="https://img.shields.io/github/followers/TechCasey?style=for-the-badge&label=followers&color=6c63ff&logo=github&logoColor=white" alt="Followers" />
  <img src="https://img.shields.io/github/repos/TechCasey?style=for-the-badge&label=public%20repos&color=0891b2" alt="Public repos" />
</p>

<p align="center">
  <a href="https://github.com/TechCasey">GitHub</a> ·
  <a href="mailto:lqz8802@gmail.com">Email</a> ·
  <a href="https://techcasey.github.io/TechCasey/">作品集</a>
</p>

</div>

---

## 🧭 我的定位

<!-- TODO: 这三条是定位草稿，可按你真实的产品/工程经历改写 -->

| 维度 | 说明 |
| :--- | :--- |
| 🔌 嵌入式开发 | 面向 GD32 / STM32 平台的实时固件：RTOS 任务设计、CAN 通信、多传感器采集、OTA 与现场调试。 |
| 🧠 产品视角 | 从场景和问题出发定义功能边界，把模糊需求拆成可验证的方案，再落成可维护、可交付的工程。 |
| 📦 交付方式 | 按“问题定义 → 方案拆解 → 原型验证 → 文档沉淀”推进，输出代码、文档与可复用的工程模板。 |

## 🔨 Now / 正在做

<!-- TODO: 以下为展示草稿，请替换成你当前真实在做的事 -->

- 整理 `Controller-FreeRTOS`：把车规控制器里的 RTOS 模式拆成可独立学习的模块与速查文档
- 完善传感器 Demo 系列：肥料检测、播种计数、姿态监测，把 ADC / 定时器 / CAN 的实践串起来
- 探索指针仪表读数识别：从图像预处理到表盘校正、指针拟合的完整视觉链路
- 记录工程笔记：看门狗策略、CAN OTA 环形缓冲、共享串口的互斥保护

---

## 📌 个人简介

我既写固件，也做产品定义。面向农业装备与工业电子，我把真实场景里的问题拆成清晰的软硬件边界：前面想清楚用户要什么、系统该做什么，后面把 RTOS 任务、CAN 通信、传感器信号链和升级机制落到板子上，并验证到现场可用。

<details>
<summary>更多一点关于我</summary>

- GitHub 活跃自 **2021 年**，目前有 **12 个公开仓库**
- 关注方向：车规级 MCU、RTOS 内部机制、CAN OTA、传感器信号处理、边缘视觉
- 编码之外：习惯把调试过程和工程模式写成文档，让下一次交付更省力

</details>

### 产品化方法

| 阶段 | 我关注什么 |
| :--- | :--- |
| ① 问题定义 | 这个场景真正要解决什么？边界条件、失效模式与现场约束是什么？ |
| ② 方案拆解 | 按关注点划分任务与模块，硬件抽象和业务逻辑解耦，接口先定义再实现。 |
| ③ 原型验证 | 用 Demo 快速打通信号链与通信链路，把“能跑”推进到“可复现、可调试”。 |
| ④ 文档沉淀 | README、注解源码与速查卡同步更新，把一次性经验变成可复用资产。 |

---

## 🛠️ 技术栈与技能

| 方向 | 技术 |
| :--- | :--- |
| 硬件平台 | `GD32A50x` `GD32F4xx` `STM32F1/F4` · ARM Cortex-M4 / M33 |
| 实时系统 | `FreeRTOS V10.2.1` `RT-Thread` |
| 通信与外设 | `CAN 2.0B` `CAN FD` `UART / RS485` `SPI` `I²C` `PWM` `ADC / DMA` |
| 工具链 | `Keil MDK` `IAR EWARM` `J-Link` `SEGGER RTT` `GCC / Make` |
| 语言与脚本 | `C` `Python` `Shell` `LabVIEW` `HTML / CSS` |

<p>
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Shell-89E051?style=flat-square&logo=gnubash&logoColor=black" alt="Shell" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
  <img src="https://img.shields.io/badge/LabVIEW-F7C74F?style=flat-square" alt="LabVIEW" />
</p>

---

## 🚀 精选项目

### 1. [Controller-FreeRTOS](https://github.com/TechCasey/Controller-FreeRTOS)
> 车规级 GD32A50x + FreeRTOS V10.2.1 工程模式参考

- 解决的问题：把散落在量产代码里的 RTOS 用法，整理成可独立学习、可复用的工程模式
- 看点：RTOS 基础、CAN OTA、UART-DMA、双看门狗四个模块；环形缓冲、互斥串口、FWDGT + SGM706 双重监控
- 技术栈：`C` `FreeRTOS` `GD32A50x (Cortex-M33)` `Keil MDK`

### 2. [Fertilizer-Sensor](https://github.com/TechCasey/Fertilizer-Sensor)
> 基于 GD32F407 + FreeRTOS 的肥料成分实时检测 Demo

- 解决的问题：用光电传感与可控光源，实时判断肥料成分并上报结果
- 看点：ADC 多通道采样、PID 调节 LED 光强、CAN 上报、IWDG 与 OTA Bootloader
- 技术栈：`C` `FreeRTOS` `ADC / DAC` `CAN`

### 3. [Seed-Counter-Sensor](https://github.com/TechCasey/Seed-Counter-Sensor)
> 基于 GD32F407 + FreeRTOS 的播种计数传感器 Demo

- 解决的问题：在播种场景下准确计数，并识别重播、漏播
- 看点：定时器输入捕获测脉宽、计数算法、CAN 上报、RGB 状态指示与 OTA 升级
- 技术栈：`C` `FreeRTOS` `定时器输入捕获` `CAN`

### 4. [PointerMeter-Recognition](https://github.com/TechCasey/PointerMeter-Recognition)
> 基于图像处理的指针式仪表读数识别

- 解决的问题：让指针式仪表也能被自动、稳定地读数
- 看点：去雾/去雨/超分预处理、显著性分割与透视校正、Freeman 链码 + 椭圆拟合
- 技术栈：`Python` `OpenCV / 图像处理` `几何拟合`

<details>
<summary>更多仓库：控制器、传感器与自动化</summary>

| 项目 | 简介 |
| :--- | :--- |
| [Tillage-Attitude-Monitor](https://github.com/TechCasey/Tillage-Attitude-Monitor) | STM32F103 + MPU6050（I²C / DMP）姿态监测，俯仰角 / 横滚角 50Hz CAN 上报 |
| [Controller-Weight](https://github.com/TechCasey/Controller-Weight) | GD32F407 车载动态称重平台：双 CAN、RS485 多传感器与信号处理 |
| [Controller-VariableSpray](https://github.com/TechCasey/Controller-VariableSpray) | GD32A503 变量喷洒：CAN 指令解析与多路 PWM 喷头控制 |
| [Controller-MetalDetector](https://github.com/TechCasey/Controller-MetalDetector) | GD32A503 金属检测：5 路 ADC、阈值检测与 I²C EEPROM 参数管理 |
| [Controller-ImpactSensor](https://github.com/TechCasey/Controller-ImpactSensor) | GD32F407 冲击力检测：实时 DSP、标定流程与 CAN 上报 |
| [LabVIEW-Tableware-Sorting](https://github.com/TechCasey/LabVIEW-Tableware-Sorting) | LabVIEW 餐具自动分拣与视觉检测系统 |
| [VPS-Maintenance-Script](https://github.com/TechCasey/VPS-Maintenance-Script) | Linux VPS 交互式维护脚本：系统更新、端口 / 账户管理 |

完整列表：[github.com/TechCasey?tab=repositories](https://github.com/TechCasey?tab=repositories)

</details>

---

## 🤝 开源方式

目前暂无已合并的公开 Pull Request。我更习惯把可复用的工程模板、传感器 Demo 和调试笔记公开在仓库里；如果你在项目里用到，或者想一起打磨某个模块，欢迎 Issue / PR 交流。

---

## ✍️ 作品与笔记

- 个人主页 / 作品集：[techcasey.github.io/TechCasey](https://techcasey.github.io/TechCasey/)
- 工程笔记：写在各项目 README 里，例如 [FreeRTOS 工程模式说明](https://github.com/TechCasey/Controller-FreeRTOS#readme)
- 独立博客：暂未开设，后续会补充

---

## 📫 联系与合作

<!-- TODO: 如有简历 PDF、公众号或其他社交账号，在下面表格中补充 -->

| 渠道 | 链接 / 账号 |
| :--- | :--- |
| 邮箱 | [lqz8802@gmail.com](mailto:lqz8802@gmail.com) |
| GitHub | [@TechCasey](https://github.com/TechCasey) |
| 个人站点 | [techcasey.github.io/TechCasey](https://techcasey.github.io/TechCasey/) |

<!-- 如后续补充 X / LinkedIn / 掘金 / 公众号，可在这里新增一行：
| X / Twitter | [@YOUR_HANDLE](https://x.com/YOUR_HANDLE) |
-->

---

<div align="center">

⭐ 如果某个项目对你有帮助，欢迎点个 Star！

`Built with code, curiosity and a soldering iron by Casey lee`

</div>
