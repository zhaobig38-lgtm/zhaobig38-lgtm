# 权大兆 (Dazhao Quan)

厦门大学嘉庚学院 · 自动化专业本科（2028 届）  
主要做具身智能（VLA / 模仿学习真机部署）与嵌入式机器人控制。

- 邮箱：`273515505@qq.com`
- 真机实验录像合集：<https://zhaobig38-lgtm.github.io/embodied-demos/>

## 项目与代码仓库

- **[pi05-piper-rtc-deploy](https://github.com/zhaobig38-lgtm/pi05-piper-rtc-deploy)**：Piper 双臂（14-DoF）叠衣任务的 $\pi_{0.5}$ 部署代码。修复 `LeRobot v0.5.0` 中 `RTCProcessor` 的动作专家 VJP 梯度顺序与填充维掩码问题，结合异步预取、动态双轨迹余弦融合与 105Hz 保单调三次 Hermite 样条插值消除跨 Chunk 顿挫（连续运行 180s / 18,907 帧 CAN 指令 0 报错）。
- **[stm32h7-wheel-leg-robot](https://github.com/zhaobig38-lgtm/stm32h7-wheel-leg-robot)**：基于 `STM32H723VGT6`（FreeRTOS 1kHz）+ `ESP32-C3`（BLE 手柄接收与 UART-DMA 三重帧校验）的轮腿可跳跃机器人完整嵌入式源码，通过双路 CAN-FD MIT 力矩模式驱动 4 台达妙直驱电机，实现一阶倒立摆 LQR 平衡、五连杆 VMC 映射与四阶段跳跃状态机（全国大学生嵌入式芯片与系统设计竞赛南部赛区三等奖）。
- **[embodied-demos](https://github.com/zhaobig38-lgtm/embodied-demos)**：Piper 双臂 $\pi_{0.5}$ 叠衣、校级大创 SO101 机械臂（LeRobot ACT 50k 步）纯视觉抓取及 STM32H723 轮腿机器人的实机测试视频页面。
- **ROS Noetic 移动操作机器人 Docker 环境**：封装 Gazebo GPU 仿真与实机环境替代传统虚拟机，集成 Cartographer SLAM、Berxel 深度相机 YOLO 检测与机械臂抓取任务脚本（2026 RAICOM 全国总决赛国家级三等奖）。

## 常用技术栈

- **策略与训练**：$\pi_{0.5}$、Flow Matching、RTC (Real-Time Chunking)、ACT、PyTorch、LeRobot (`v0.5.0`)、W&B
- **机器人与嵌入式**：Piper 双臂、SO101 主从臂、ROS Noetic、SocketCAN / CAN-FD、STM32H723、ESP32-C3、FreeRTOS、LQR / VMC、Docker、Linux
