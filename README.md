<div align="center">

<img src="https://raw.githubusercontent.com/TechCasey/TechCasey/main/assets/profile-banner.svg" width="100%" alt="Casey lee - Embedded Firmware Engineer" />

<br />

<img src="https://github.com/TechCasey.png?size=160" width="128" alt="Casey lee 的 GitHub 头像" />

<h1 align="center">Casey lee</h1>

<p align="center">
  <strong>嵌入式固件工程师 · Embedded Firmware Engineer</strong><br />
  MCU / RTOS / CAN-bus · 农业装备与工业电子
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Open%20to%20Work-看机会-2ea44f?style=for-the-badge" alt="Open to Work" />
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

## 🎯 求职意向 / Open to Work

<!-- TODO: 以下为草稿，请按你的真实期望修改岗位、地点与合作方式 -->

| 项目 | 内容 |
| :--- | :--- |
| 目标岗位 | 嵌入式软件工程师 / 固件工程师 / 车载电子或物联网控制器方向 |
| 核心价值 | 从 0 到 1 搭建控制器固件架构；CAN 通信与 OTA 升级；多传感器信号链；现场问题定位 |
| 合作方式 | 全职机会优先，也欢迎长期项目合作；远程或现场均可沟通 |
| 联系我 | [lqz8802@gmail.com](mailto:lqz8802@gmail.com)，通常会在 1-2 个工作日内回复 |

---

## 📌 个人简介

我构建面向农业装备与工业电子的实时嵌入式系统，工作覆盖架构设计、固件实现、调试验证到现场部署的完整链路。近年来主要围绕 GD32 / STM32 平台、FreeRTOS / RT-Thread、CAN 总线通信与 OTA 升级做工程化实践，同时也在探索基于 Python 的仪表读数视觉识别。

<details>
<summary>更多一点关于我</summary>

- GitHub 活跃自 **2021 年**，目前有 **12 个公开仓库**
- 当前关注：车规级 MCU、RTOS 内部机制、CAN OTA、传感器信号处理、边缘视觉
- 编码之外：喜欢把调试过程和工程模式写成可复用的文档与模板

</details>

### 我能带来什么

<!-- TODO: 下面三条是展示用草稿，如有真实项目数据（交付数量、良率、效率提升等）请替换 -->

| 能力 | 说明 |
| :--- | :--- |
| 🧩 固件架构 | 按业务边界划分 RTOS 任务与队列，硬件抽象与业务逻辑解耦，便于移植、调试与迭代。 |
| 📡 通信与升级 | CAN 2.0B / CAN FD、UART / RS485、SPI / I²C；环形缓冲 + CRC16 的 CAN OTA 工程实践。 |
| 🔍 现场问题定位 | J-Link / SEGGER RTT、独立看门狗与外部监控芯片组合，把偶发故障变成可复现的工程案例。 |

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

- 四个独立模块：RTOS 基础、CAN OTA、UART-DMA、双看门狗
- 关键设计：CAN 接收环形缓冲、互斥量保护共享串口、FWDGT + 外部 SGM706 双重监控
- 技术栈：`C` `FreeRTOS` `GD32A50x (Cortex-M33)` `Keil MDK`

### 2. [Fertilizer-Sensor](https://github.com/TechCasey/Fertilizer-Sensor)
> 基于 GD32F407 + FreeRTOS 的肥料成分实时检测 Demo

- ADC 多通道采集光电传感器信号，PID 算法调节 LED 光强（DAC 输出）
- CAN 总线上报检测结果，IWDG 防跑飞，Bootloader 支持 OTA 升级
- 技术栈：`C` `FreeRTOS` `ADC / DAC` `CAN`

### 3. [Seed-Counter-Sensor](https://github.com/TechCasey/Seed-Counter-Sensor)
> 基于 GD32F407 + FreeRTOS 的播种计数传感器 Demo

- 定时器输入捕获检测脉冲宽度，实现种子计数与重播率 / 漏播率计算
- RGB LED 状态指示、CAN 数据上报、多作物参数配置、OTA 升级
- 技术栈：`C` `FreeRTOS` `定时器输入捕获` `CAN`

### 4. [PointerMeter-Recognition](https://github.com/TechCasey/PointerMeter-Recognition)
> 基于图像处理的指针式仪表读数识别

- 图像预处理（去雾 / 去雨 / 超分）、表盘显著性分割与透视校正
- Freeman 链码 + 椭圆拟合定位指针，计算最终读数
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

## 🤝 开源贡献

目前暂无已合并的公开 Pull Request。我的开源方式主要是把可复用的工程模板、传感器 Demo 和调试经验公开在仓库里，欢迎通过 Issue 或 PR 交流。

---

## ✍️ 博客与作品

- 个人主页 / 作品集：[techcasey.github.io/TechCasey](https://techcasey.github.io/TechCasey/)
- 技术笔记：整理在各项目 README 中，例如 [FreeRTOS 工程模式说明](https://github.com/TechCasey/Controller-FreeRTOS#readme)
- 独立博客：暂未开设，后续会补充

---

## 📫 联系方式与社交账号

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

`Made with ❤️ by Casey lee`

</div>
