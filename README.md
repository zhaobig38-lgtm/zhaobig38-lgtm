# 权大兆 (Dazhao Quan)

厦门大学嘉庚学院 · 自动化专业本科（2028 届）  
主要做具身智能（VLA / 模仿学习真机部署）与嵌入式机器人控制。

- 邮箱：`273515505@qq.com`
- 真机推理演示视频：<https://zhaobig38-lgtm.github.io/embodied-demos/>

## 项目与代码

- **[pi05-piper-rtc-deploy](https://github.com/zhaobig38-lgtm/pi05-piper-rtc-deploy)**：Piper 双臂（14-DoF）叠衣任务的 $\pi_{0.5}$ 部署代码。修复 `LeRobot v0.5.0` 中 `RTCProcessor` 的动作专家 VJP 梯度顺序与填充维掩码问题，结合异步预取、动态双轨迹余弦融合与 105Hz 保单调三次 Hermite 样条插值消除跨 Chunk 顿挫（连续运行 180s / 18,907 帧 CAN 指令 0 报错）。
- **[embodied-demos](https://github.com/zhaobig38-lgtm/embodied-demos)**：Piper 双臂 $\pi_{0.5}$ 叠衣与校级大创 SO101 机械臂（LeRobot ACT 50k 步）纯视觉抓取的真机实验录像页面。
- **STM32H7 轮腿跳跃救援机器人**：STM32H7（FreeRTOS 1kHz）+ ESP32-C3（BLE 遥控 UART-DMA 三重校验），双路 CAN-FD MIT 力矩模式驱动 4 台达妙电机，实现一阶倒立摆 LQR 平衡、五连杆 VMC 与行进间跳跃状态机（全国大学生嵌入式芯片与系统设计竞赛南部赛区三等奖）。
- **ROS Noetic 移动操作机器人 Docker 环境**：封装 Gazebo GPU 仿真与实机环境，集成 Cartographer SLAM、Berxel 深度相机 YOLO 检测与机械臂抓取任务脚本（2026 RAICOM 全国总决赛国家级三等奖）。

## 常用技术栈

- **策略与训练**：$\pi_{0.5}$、Flow Matching、RTC (Real-Time Chunking)、ACT、PyTorch、LeRobot (`v0.5.0`)、W&B
- **机器人与嵌入式**：Piper 双臂、SO101 主从臂、ROS Noetic、SocketCAN / CAN-FD、STM32H7、FreeRTOS、LQR / VMC、Docker、Linux
