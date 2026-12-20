# Hi, I'm Yixiyikeyike 👋

> 嵌入式 Linux 应用开发方向 · C / Python / Qt / STM32

关注 Linux 应用层开发、网络编程与物联网系统，喜欢把“设备采集 → 本地处理 → 网络通信 → 可视化”的完整链路跑通。

## 主要项目

### [iot-edge-gateway](https://github.com/Yixiyikeyike/iot-edge-gateway)

四端联动的物联网边缘网关系统：

- **ARM Linux 网关（C）**：多设备 MQTT、SQLite 存储、告警、执行器控制、配置热加载
- **并发状态服务**：epoll Reactor + 固定线程池，非阻塞读写与有界队列
- **Python 服务器**：MQTT → HTTP API
- **Qt 6 上位机**：实时数据、历史曲线、控制与 CSV 导出
- **STM32 温度节点**：ADC 采集、OLED 显示、UART JSON + PC 桥接

状态服务 64 并发 0 错误；通过 120 设备 × 1 条/秒 1 小时压测；在 vexpress-a9/a15 上完成应用层移植验证。

[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](https://github.com/Yixiyikeyike/iot-edge-gateway/blob/main/LICENSE)

## 其他项目

- [git-learning-demo](https://github.com/Yixiyikeyike/git-learning-demo) — C++ 回合制地牢游戏，练习 Git 项目管理
- [bianyiqi](https://github.com/Yixiyikeyike/bianyiqi) — 编译原理课程设计
- [Myt](https://github.com/Yixiyikeyike/Myt) — Android 数独小游戏（Java）

## 技术栈

`C` · `Linux` · `POSIX` · `epoll` · `多线程` · `MQTT` · `SQLite` · `Python` · `Qt 6` · `STM32 HAL` · `Buildroot` · `QEMU` · `Git`

## 目前关注

- 嵌入式 Linux 应用层开发
- 网络编程与并发
- 物联网数据链路与设备接入
<!---
Yixiyikeyike/Yixiyikeyike is a ✨ special ✨ repository because its `README.md` (this file) appears on your GitHub profile.
You can click the Preview link to take a look at your changes.
--->
