# CRISP-Pose

**从 WiFi 中识别动作与节奏，结合动作先验生成三维人体运动。**

[English](README.md) · [数据格式](docs/data-format.md)

![CRISP-Pose 概览](docs/assets/overview.png)

## 项目简介

CRISP-Pose 从商用 WiFi CSI 中识别动作与朝向，提取逐帧运动节奏，再由条件扩散模型结合动作先验生成身体坐标系中的骨架序列。采样时，零参数物理一致性引导约束生成动作的全身速度，使其跟随实测运动能量的时间起伏。

本仓库公开数据下载入口、片段元数据与固定评价划分；训练、推理和评价代码计划在论文接收后公开。

## 自采数据集

| 项目 | 内容 |
|---|---|
| 正式片段数 | 1,392 |
| 用户 | 5 名，S01–S05 |
| 位置 | 4 个，A–D |
| 动作 | 拾取、坐、坐到站、站、原地踏步、伸展、挥手 |
| 朝向 | 面向相机 F、侧身 S |
| 设备 | Intel WiFi Link 5300；1 台发射机、2 台接收机，每台 3 根天线 |
| 频段与包率 | 5 GHz，每条收发链路约 600 Hz |
| 骨架 | 同步单目视频经 WHAM 提取，16 个关节 |
| 处理后表示 | 每段约 5–6 秒，抽取 30 个骨架时间槽，保留时间戳与有效性掩码 |

30 个骨架时间槽不表示 CSI 以 30 Hz 采样。每个骨架槽通过时间戳关联到对应的局部 CSI 时间窗。

本仓库只整理本文使用的 1,392 段正式自采数据。PerceptAlign Scene4 属于另一公开数据集，不在这里重新分发。

## 发布状态

- 片段元数据、骨架定义、LOLO 四折与 LOSO 五折划分：已整理在仓库内。
- CSI 与骨架数据：[百度网盘下载](https://pan.baidu.com/s/1L7YbatDlPH00cRYN1QSUkQ?pwd=5ax7)，提取码 **`5ax7`**，分享文件夹为 `mlposedata`。
- 训练、推理与评价代码：论文接收后公开。

下载后保持目录结构不变。原始采集目录保留 1,600 段数据，包含 walk 和未纳入论文实验的片段；**论文正式基准为 `metadata/clips.json` 中的 1,392 段**。完整帧骨架共有 1,598 段，`cache30/` 包含 1,392 段正式缓存。同步、尺度和文件路径说明见下载目录中的 `README_CRISP-Pose.md` 与 `DATA_FORMAT_CRISP-Pose.md`。

## 固定评价划分

`splits/lolo/` 包含跨位置四折，`splits/loso/` 包含跨用户五折。每个 JSON 含互不重叠的 `train`、`val`、`test` 片段列表。各折的三部分合计均为 1,392 段。

归一化和训练统计量只使用训练集估计，验证集用于选择模型。跨用户测试时，不使用测试用户的姿态真值拟合其骨长，采用训练用户的平均骨长。

## 论文与联系

论文题目：*WiFi Knows What and When, Not How: Physics-Guided Recognize-then-Generate for Realistic 3D Human Motion*。

论文链接与引用信息将在可用后补充。数据与划分相关的问题可以通过 GitHub Issues 提出。
