<h1 align="center">新易物联网沙盘 · NE_IOTSIM</h1>

<p align="center">
  <b>拖几个设备、连一根线、敲一条命令 —— 让物联网协议在你眼前跑起来。</b><br/>
  单文件、零安装、完全离线的物联网教学仿真器。
</p>

<p align="center">
  <a href="https://liuyimr.github.io/NE_IOT/"><img src="https://img.shields.io/badge/在线演示-GitHub%20Pages-2f81f7?style=flat-square" alt="Live Demo"></a>
  <a href="https://github.com/liuyimr/NE_IOT/releases"><img src="https://img.shields.io/badge/版本-v1.6.8-green?style=flat-square" alt="Version"></a>
  <img src="https://img.shields.io/badge/单文件-离线可用-orange?style=flat-square" alt="Single File">
  <img src="https://img.shields.io/badge/协议-10%20种-blueviolet?style=flat-square" alt="Protocols">
  <img src="https://img.shields.io/badge/实验-25%20个-blue?style=flat-square" alt="Labs">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-yellow?style=flat-square" alt="License"></a>
</p>

---

## 为什么做这个？

工业现场和物联网课上，协议总是"看不见"的：

- Modbus 的 CRC 到底怎么算？帧里每个字节是什么意思？
- MQTT 的 QoS 0/1/2 握手差别，讲十遍不如看一遍帧序列。
- LoRa 的 SF、占空比，为什么包发不出去？
- BACnet 的 AI/AV 对象，只读和可写到底差在哪？

**NE_IOTSIM 把这些协议变成可以动手玩的东西**：拖设备搭拓扑、点端口连线、在控制台敲命令，报文监视器逐字节解析，数据看板实时出曲线。不用装环境、不用买硬件、不联网，双击一个 HTML 文件就能开始。

> 面向：物联网 / 工业自动化 / 楼宇智能化教学，也适合工程师快速验证协议概念。
> 教学模拟器，不是真实协议栈；不连真实 Broker、不开真实串口、不采集真实数据。

---

## 亮点

| 特性 | 说明 |
|---|---|
| **单文件交付** | 一个 ~500 KB 的 HTML，自带全部 CSS/JS/图标，拷到 U 盘就能用 |
| **11 类协议/信号** | Modbus RTU/TCP、MQTT、OPC UA、LoRaWAN、NB-IoT、CoAP、BACnet/IP、标准信号、模拟量输出、**开关量 DI/DO**、网关转换 |
| **报文监视器** | 逐字节解析，按协议 / 按当前设备过滤，主从站收发一目了然 |
| **25 个实训实验** | 从接线到排错，含预置故障：断线、波特率不匹配、Topic 写错、占空比超限 |
| **故障注入与手工报文注入** | `crc bad on` / `fault break` / `drop`，或直接构造十六进制帧看解析变化 |
| **可视化页面编辑器** | 数值卡 / 仪表 / 曲线 / 状态灯 / 柱状图，组态终端模式可放按钮 / 设置值与导出独立 HTML；只读 Web 看板模式固定布局、仅显示组件；数据源除主站 / PLC 变量、Broker 点表外，还支持**平台点**（OPC UA 节点 / LoRaWAN 上行 / NB-IoT 平台 / CoAP 资源 / BACnet 对象），可写平台点经协议报文下发（OPC Write / CoAP POST / BACnet WriteProperty） |
| **非模态配置抽屉** | 双击设备或点 ⚙ 打开，桌面右侧 / 手机半屏；**分组可折叠**（点组标题收起/展开）、字段**两列排布**、长说明收进组底「说明」；MQTT 终端按「连接与状态 / 高级 / 发布 / 订阅与接收 / I/O 与输出」分组，常用操作首屏可见 |
| **连线三点交互** | 悬停看两端设备端口，单击选中，拖动改接，右键 / × / Del 删除 |
| **手机 / 平板可用** | 横向设备库、手势缩放、响应式工作台，课堂上用手机也能演示 |
| **类 VRP 命令行** | 简洁命令，`help` 随时查，Tab 自动补全 |

---

## 截图

<table>
  <tr>
    <td width="50%"><img src="assets/overview.png" alt="主界面"><br/><b>主界面 · 拓扑搭建与报文监视</b></td>
    <td width="50%"><img src="assets/dashboard.png" alt="数据看板"><br/><b>实时曲线看板</b></td>
  </tr>
  <tr>
    <td><img src="assets/mqtt.png" alt="MQTT 报文"><br/><b>MQTT QoS 握手逐帧解析</b></td>
    <td><img src="assets/gateway.png" alt="协议转换"><br/><b>Modbus → MQTT 转换前后帧并列</b></td>
  </tr>
  <tr>
    <td><img src="assets/opcua.png" alt="OPC UA"><br/><b>OPC UA 地址空间与服务帧</b></td>
    <td><img src="assets/mobile.png" alt="手机端"><br/><b>手机端 · 横向设备库与画布手势</b></td>
  </tr>
</table>

---

## 30 秒上手

1. 打开 **[在线演示](https://liuyimr.github.io/NE_IOT/)**，或下载 [`NE_IOTSIM.html`](NE_IOTSIM.html) 双击打开。
2. 点顶栏 **实训实验** → 加载「Modbus RTU 读温湿度」。
3. 点 **▶ 运行**，双击画布上的 `Master-01`，输入：
   ```
   poll 1 40001 2 every 600
   ```
4. 切到 **报文监视器** 看 `01 03 00 00 00 02 C4 0B` 的逐字节解析；切到 **数据看板** 看温度曲线。

想试 MQTT？加载「Broker 连接与 Topic 规划」，双击节点在配置抽屉点「连接 Broker」，再用「发布」组一键发 AI1 / DI1 / AO1 当前值（每行直接改主题、勾周期）；放两台 MQTT I/O 终端，一台点发布、另一台订阅同一主题，卡片「订阅值」直接显示（不需要大屏）。也可以继续用控制台 `connect`、`pub factory/line1/temp 26.5 -q 1 -r`。

完整教程见 **[使用说明.md](使用说明.md)**。

---

## 协议一览

| 协议 | 仿真内容 |
|---|---|
| **Modbus RTU / TCP** | 完整帧结构、CRC16、MBAP 头、多从站轮询、01/03/05/06 功能码；**主站变量 = 采集点（tag）**：按变量表的「轮询周期」自动发 03 读帧写入主站缓存，看板 / 大屏读缓存（未轮询到或轮询失败 / 停止时显示 `—` 并提示原因）；大屏 / 按钮写主站变量时由主站下行 **06 写单寄存器 / 05 写单线圈** 帧（报文监视器可见）；通用 PLC 变量直接读本机寄存器 |
| **MQTT 3.1.1** | CONNECT（Clean Session / Will / 用户名密码 / 遗嘱标志位与载荷）、CONNACK、PUBLISH（变长剩余长度）、SUBSCRIBE、QoS 0/1/2 握手（发布端与订阅端两侧 ACK）、Retain（空载荷清除）、LWT、通配符、Clean Session、ClientId 冲突踢旧连接、断链检测；**状态与控制分离**：终端/节点发布 `.../state`（Retain）并自动订阅 `.../set`，执行后回发状态主题；**Broker MQTT 变量表**：分「订阅变量（读状态主题）」与「发布变量（写控制主题）」两类（LED/DO1/AO1 成对生成，AI1/DI1/采集值只有订阅），每条带数据类型（位 BOOL / 有符号字 INT / 字 WORD / 双字 DINT / 浮点 REAL）、比例/量程，**一键从网内终端成对生成点表**，旧工程单行「读写」变量自动拆分迁移；大屏数据源只列已添加设备的变量（MQTT 经 Broker 点表），数值卡/曲线只绑订阅变量、按钮/设置值只绑发布变量（带类型校验），设备执行后状态回写；「发布」组按通道发 AI1/DI1/AO1、订阅值卡片直接显示、网内发布主题快捷订阅；多台终端默认主题自动分线（line1 / line2…）；**MQTT I/O 终端（含原 ESP32 采集节点）**：AI1± / DI1 / DO1 / AO1± 外接端子 + PWR/GND 电源端子，DO1（开关量）与 AO1（数值量）为可读可写点（状态主题 + 控制主题），DI1 / AI1 输入只读；AI1 数据源可选「外接变送器 / 内置仿真信号」；模拟量采集从站通道数 2/4 可配；设备库设备与画布左下「T 文字」均支持拖拽到画布指定位置 |
| **OPC UA**（简化） | 服务器 IP:4840；地址空间变量节点、Browse / Read / Subscribe / Write；客户端抽屉按钮操作；节点表可增删改（类型下拉 / 小数位 / 本机寄存器 / **只读(1/0) AccessLevel** / **绑定现场变量（主站·PLC）**）并随工程保存；只读节点拒写；可视化终端添加 OPC UA 服务器后可绑定节点（读）/ 写入可写节点（产生 WriteRequest / WriteResponse 帧） |
| **LoRaWAN**（简化） | 服务器 IP 可配；入网（**必须有 LoRaWAN 服务器**才算 JoinAccept）、Class A 上行、SF/BW、FCnt、RSSI/SNR、占空比；服务器把已入网节点的上行值作为平台点，供可视化终端读取（只读） |
| **NB-IoT**（简化） | 节点 → 基站 → **NB-IoT 物联网平台**（基站 ETH ↔ 平台 ETH）；RSRP/SINR、速率/时延、PSM 深睡与唤醒；平台记录终端 IP 与上行值，作为平台点供可视化终端读取（只读） |
| **CoAP**（简化） | 服务器 IP:5683；REST 资源（可绑定本机寄存器 / 主站·PLC 变量）、GET/POST、Observe 订阅；可视化终端把 GET 资源当只读点、POST 资源当可写点（产生 CoAP POST 帧） |
| **BACnet/IP**（简化） | 设备 IP:47808；对象属性模型、ReadProperty / WriteProperty、AI 只读 AV 可写；对象可绑定主站 / PLC 变量；可视化终端读对象、写 AV/BV（产生 WriteProperty 帧） |
| **标准信号** | 4–20mA 两线制、0–10V 三线制、AI/AO 模块、断线/短路/超量程 |
| **边缘网关** | Modbus 寄存器 → MQTT Topic 映射，比例换算，前后帧并列 |
| **报文注入** | 五协议十六进制帧手工构造与实时解析 |

---

## 设备与实验

**37 种设备类型**（原「MQTT 采集节点（ESP32）」已并入 **MQTT I/O 终端**，原「4 路采集从站」已并入 **模拟量采集从站** 的 4 路配置，原「Web 看板」已并入 **可视化终端** 的只读看板模式；v1.6.8 新增 **NB-IoT 物联网平台**）：传感器/变送器、继电器、AO 模块、开关量采集/输出模块、手动开关、指示灯、**串口服务器（RS485↔以太网）**、Modbus 主站/PLC、边缘网关、交换机（8 口）、MQTT Broker、规则引擎、OPC UA 服务器/客户端、LoRa 节点/网关/服务器、NB-IoT 节点/基站/物联网平台、CoAP 服务器/节点、BACnet 设备/客户端、可视化终端（组态终端 / 只读 Web 看板两种模式）……
设备库按**链路角色**分 7 类：传感器与仪表、I/O 与执行、采集与主控、网络与网关、协议终端、平台与服务、应用与展示。

**25 个实验**，分组覆盖：标准信号接入、Modbus 串口、工业以太网、执行输出、MQTT 平台、排错实训、OPC UA、LPWAN 与网关、报文注入、Web 与楼宇协议。

---

## 文档

- [使用说明.md](使用说明.md)：界面导览、五步闭环、10 类协议实操、故障排查清单、页面导出、FAQ
- [在线演示](https://liuyimr.github.io/NE_IOT/)：直接用浏览器体验

---

## 仓库结构（发布包）

```
.
├── NE_IOTSIM.html    # 成品：单文件离线仿真器（下载版）
├── docs/index.html   # GitHub Pages 入口（与成品相同）
├── assets/           # README 截图
├── README.md
├── 使用说明.md
└── LICENSE           # MIT
```

构建源码、验证脚本与内部迭代记录不随发布包提供。

---

## 边界

- 帧按公开规范生成和解析，但**不打开真实串口、不连真实 Broker、不接真实 PLC/传感器**。
- OPC UA / LoRaWAN / NB-IoT / CoAP / BACnet 为语义或链路简化模型，不做完整二进制编码与 MAC 层。
- 页面编辑器导出的 HTML 是数据快照 + 循环回放，用于展示，不是实时通道。
- 工程配置仅保存在浏览器 localStorage 与用户导出的 `.txt` 文件里。

---

## 关键词

`iot` `iiot` `industrial-automation` `modbus` `mqtt` `opc-ua` `lorawan` `nbiot` `coap` `bacnet` `scada` `plc` `protocol-simulator` `iot-simulator` `education` `teaching-tool` `offline-first` `single-file` `html5` `visualization`

## 许可与作者

MIT License · 新易科技工作室（NewE）· Liuyi <yimr@sohu.com>
