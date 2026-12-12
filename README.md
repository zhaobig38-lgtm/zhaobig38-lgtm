# 权大兆 (Dazhao Quan)

厦门大学嘉庚学院 · 自动化专业本科（2028 届）  
邮箱：`273515505@qq.com`

---

## 一、具身智能与视觉动作策略（VLA / 模仿学习推理）

- **真机策略推理录像页**：<https://zhaobig38-lgtm.github.io/embodied-demos/>
- **[pi05-piper-rtc-deploy](https://github.com/zhaobig38-lgtm/pi05-piper-rtc-deploy)**：Piper 双臂（14-DoF）叠衣任务的 $\pi_{0.5}$ 远程推理与 105Hz 控制代码。修复 `LeRobot v0.5.0` 中 `RTCProcessor` 的动作专家 VJP 梯度顺序与填充维掩码问题，结合异步预取、动态双轨迹余弦融合与 105Hz 保单调三次 Hermite 样条插值消除跨 Chunk 顿挫（连续运行 180s / 18,907 帧 CAN 指令 0 报错）。
- **[embodied-demos](https://github.com/zhaobig38-lgtm/embodied-demos)**：Piper 双臂 $\pi_{0.5}$ 叠衣与校级大创 SO101 机械臂（树莓派 5 + LeRobot ACT 50,000 步）纯视觉“取块—放块”自主推理实验记录。
- **在读预研方向**：精读跟进动作条件世界模型无参考奖励建模（`ACWM-RM` 动作/视频互补失配偏好对与 `Flow-GRPO` 后训练），为双臂多视角世界模型研发做储备。

---

## 二、嵌入式运动控制与机器人系统（传统动力学控制 / ROS）

- **轮腿底层控制实机演示页**：<https://zhaobig38-lgtm.github.io/stm32h7-wheel-leg-robot/>
- **[stm32h7-wheel-leg-robot](https://github.com/zhaobig38-lgtm/stm32h7-wheel-leg-robot)**：第九届（2026）全国大学生嵌入式芯片与系统设计竞赛南部赛区三等奖作品。基于 `STM32H723VGT6`（FreeRTOS 1kHz）+ `ESP32-C3`（BLE 手柄接收与 UART10-DMA 三重帧校验），双路 CAN-FD MIT 纯力矩模式驱动 4 台达妙直驱电机，实现一阶倒立摆 LQR 平衡、五连杆 VMC 雅可比力矩映射及四阶段跳跃状态机。
- **ROS Noetic 移动操作机器人 Docker 环境**：2026 RAICOM 全国总决赛国家级三等奖。使用 Docker 封装 Gazebo GPU 仿真与实机环境替代传统虚拟机，集成 Cartographer SLAM、Berxel 深度相机 YOLO 检测与机械臂抓取任务脚本。

---

## 技术栈分类

- **具身策略与训练**：$\pi_{0.5}$、Flow Matching、RTC (Real-Time Chunking)、ACT、PyTorch、LeRobot (`v0.5.0`)、W&B、国产 DCU 算力平台
- **嵌入式与机器人控制**：STM32H723、ESP32-C3、FreeRTOS、LQR、五连杆 VMC、CAN-FD / SocketCAN、ROS Noetic、Docker、Linux
