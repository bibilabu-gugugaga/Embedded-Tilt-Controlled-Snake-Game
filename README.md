# Embedded Tilt-Controlled Snake Game (嵌入式倾斜控制贪吃蛇)

基于 **STM32F401RE** 开发板实现的嵌入式贪吃蛇游戏。本项目支持 **OLED 按钮控制** 与 **MPU6500 传感器体感倾斜控制** 双模式，并配备了 $16\times2$ LCD 状态显示屏以及 DS18B20 环境温度监测与高温报警功能。

---

## 🚀 核心功能特性

* **双模式控制**[cite: 11]：
  * **按键模式**：通过 OLED 模块自带的 4 个独立按键（K1-K4）进行菜单导航和游戏方向控制[cite: 4]。
  * **体感倾斜模式**：通过 MPU6500 陀螺仪/加速度计采集倾斜角度，实现流畅的体感控制（内置低通滤波与 8° 死区防抖）[cite: 2, 8]。
* **多任务合作式调度**[cite: 11]：
  * 采用分时任务架构，将传感器采样、游戏逻辑更新、OLED 渲染、LCD 刷新及温度检测解耦，避免阻塞。
* **环境监测与安全警告**[cite: 2, 8]：
  * 使用 DS18B20 实时监测环境温度（更新周期 1s）。
  * 当温度 $\ge 40^\circ\text{C}$ 时，OLED 将自动触发高温警告页面[cite: 2, 8]。
* **丰富的游戏机制**：
  * 包含主菜单、校准、游戏运行、暂停、游戏结束（Game Over）及高温警告等完整状态机[cite: 5, 6, 7]。
  * 随着得分增加提升游戏等级与速度，并设有障碍物和炸弹机制[cite: 7]。

---

## 🛠️ 硬件架构与引脚连接

系统以 **NUCLEO-F401RE** 为核心控制器，外设连接关系如下[cite: 4]：

| 模块名称 | 通信接口 | 连接引脚 / 说明 |
| :--- | :--- | :--- |
| **OLED 显示屏 & 按键** | $\text{I}^2\text{C}_1$ & SCL/SDA 共用总线，K1-K4 接入 GPIO 输入引脚[cite: 4] |
| **MPU6500 运动传感器** | $\text{I}^2\text{C}_1$ & 与 OLED 共用 $\text{I}^2\text{C}$ 总线（SCL/SDA）[cite: 4] |
| **DS1820 / DS18B20 温度传感器** | OneWire | 数据线（DQ）连接至 **PA1**（需外接上拉电阻）[cite: 3, 4] |
| **$16\times2$ LCD Keypad Shield** | GPIO / SPI/ADC | 叠放在 NUCLEO 板上，用于显示状态、得分与温度[cite: 2, 4] |

---

## 📂 项目目录结构

```text
Snake/
│
├── .vscode/                 # VS Code 配置与 Keil 助手配置
├── DebugConfig/             # 调试配置文件
├── drivers/                 # 硬件驱动层 (OLED, MPU6500, DS18B20, I2C, UART, GPIO 等)
├── Game/                    # 游戏核心逻辑、渲染、状态机与菜单管理
├── Logic/                   # 滤波器、调度器、倾斜与温度处理逻辑
├── Main/                    # 主函数入口与系统配置文件
├── Objects/ & Listings/     # 编译中间文件与映象文件
├── RTE/                     # 运行环境组件 (CMSIS, Device Startup)
├── src/                     # 源码及辅助头文件
└── Snake.uvprojx            # Keil uVision5 工程文件
