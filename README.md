# 王重阳 · Chongyang Wang

**青岛大学 · 系统科学博士研究生**　｜　机器人学习 · 多智能体控制

PhD student in Systems Science at Qingdao University · Robot Learning & Multi-Agent Control

我在 SO-101 机械臂上训练和部署视觉语言动作模型（VLA），用双相机录像和控制日志分析抓取失败的原因。我也研究通信受到噪声干扰时，多个智能体如何协调行动。

[邮箱](mailto:wangchongyang9@yeah.net) · [Hugging Face](https://huggingface.co/zhuantai) · [实验录像](#实验录像) · [学术论文](#学术论文)

## 公开项目

| 项目 | 主要内容 |
| --- | --- |
| [SO-101 · π0.5 后训练](https://github.com/zhantaicigu/so101-pi05-posttraining) | 双相机示范采集、全参数后训练、真机部署和评测记录 |
| [具身机器人学习与工程手册](https://github.com/zhantaicigu/embodied-robotics-handbook) | 448 篇中文笔记，涵盖 VLA、数据评估、后训练与真机控制，附离线阅读版 |
| [青岛大学博士论文模板](https://github.com/zhantaicigu/QDU-PhD-Thesis-LaTeX-Template) | 非官方 LaTeX 模板、示例 PDF 和 Windows 编译脚本 |

## 实验录像

**“把绿色方块放进粉色杯子。”** 同一条指令下，机械臂有时也会把蓝块放进粉杯。我把选色、抓取和放置分开评估，再对照顶视与腕视录像，定位出错的环节。

[![SO-101 抓取实验，左侧为顶视画面，右侧为腕部相机画面](assets/so101.jpg)](https://zhantaicigu.github.io/2691e38816708a9e9b/preview/green.mp4)

**SO-101 真机 · M04**　[▶ 正确选绿 · 10 秒](https://zhantaicigu.github.io/2691e38816708a9e9b/preview/green.mp4)　[▶ 误选蓝块 · 11 秒](https://zhantaicigu.github.io/2691e38816708a9e9b/preview/blue.mp4)

**仿真**　[▶ SAC 三方块堆叠 · 8 秒](https://zhantaicigu.github.io/2691e38816708a9e9b/preview/round6.mp4)　[▶ 宇树 G1 双臂堆叠 · 19 秒](https://zhantaicigu.github.io/2691e38816708a9e9b/preview/deploy.mp4)

<details>
<summary>公开模型、示范数据与评测结果</summary>

- **SO-101 真机** · 以上 M04 录像仅作案例展示，尚无统一评测协议下的真机成功率统计。公开的两版权重分别为 [M01](https://huggingface.co/zhuantai/so101-pi05-model-1-20k) 和 [M03](https://huggingface.co/zhuantai/so101-pi05-model-2-20k)。[89 条示范数据](https://huggingface.co/datasets/zhuantai/so101-pi05-latest-ab)对应 M03，按 79 / 5 / 5 划分训练、验证和测试集。
- **M01 离线评测** · 训练 20,000 步后，模型在 10 条留出轨迹上的五关节动作预测平均绝对误差从 30.93° 降至 4.87°。[查看离线评测记录](https://github.com/zhantaicigu/so101-pi05-posttraining/blob/main/evaluation/model_1_historical_offline_results.json)
- **SAC · ManiSkill** · 加入失败状态回放后，192 次配对仿真中，回合结束时堆叠成功的次数从 73 增至 87。三个随机种子的变化分别为 +17、−4 和 +1。
- **宇树 G1 · MuJoCo** · 固定基座派生模型有一次在松手后保持堆叠稳定至少 10 秒。原生机体更换末端执行器后，三次仿真复测都未通过。
- **PPO · MuJoCo Warp** · 两轮独立评估中，回合结束时仍抓持并抬起物体的仿真环境分别为 124/128 和 126/128。

</details>

## 学术论文

我研究带噪声通信下的多智能体一致性与包含控制，关注智能体如何仅凭邻居信息保持指定的比例关系，或跟随多个动态领导者。

<details>
<summary>第一作者期刊论文 · 5 篇</summary>

- [Scaled Containment for Multi-Agent Systems with Compound Noises and Multiple Dynamic Leaders](https://doi.org/10.1016/j.neucom.2026.134652) · *Neurocomputing*, 2026
- [Scaled Containment Control for First/Second-order Multi-Agent Systems in a Noisy Environment](https://doi.org/10.1016/j.isatra.2026.06.002) · *ISA Transactions*, 2026
- [Stochastic scaled consensus for high-order multi-agent systems in a noisy environment](https://doi.org/10.1002/asjc.3767) · *Asian Journal of Control*, 2026
- [Scaled Consensus for Second-Order Multi-Agent Systems Subject to Communication Noise with Stochastic Approximation-type Protocols](https://doi.org/10.1016/j.isatra.2023.11.006) · *ISA Transactions*, 2024
- [Stochastic Bipartite Consensus for Second-Order Multi-Agent Systems with Communication Noise and Antagonistic Information](https://doi.org/10.1016/j.neucom.2023.01.031) · *Neurocomputing*, 2023

</details>

<details>
<summary>教育背景与工程经历</summary>

- **青岛大学** · 系统科学博士在读，预计 2028 年 6 月毕业。本科毕业于青岛大学，硕士毕业于临沂大学控制工程专业。
- **中电科思仪** · 用 C++ 和 Qt 开发接收机增益自动调整软件及仪器测试数据库。
- **上海禾早电子** · 联调控制板、STM32 固件和触摸屏，实现真空冷镶嵌机的压力控制与自动注胶。

</details>
