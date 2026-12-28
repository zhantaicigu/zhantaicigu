# Chongyang Wang · 王重阳

**PhD student in Systems Science at Qingdao University** · Expected June 2028

I study how agents coordinate when they receive noisy measurements. On a real SO-101 arm, I train vision-language-action policies and compare their predictions with motor commands, sensor readings and synchronized camera footage to trace grasping failures.

[Email](mailto:wangchongyang9@yeah.net) · [Hugging Face](https://huggingface.co/zhuantai) · [Robotics handbook](https://github.com/zhantaicigu/embodied-robotics-handbook)

## [π0.5 on a real SO-101 arm](https://github.com/zhantaicigu/so101-pi05-posttraining)

[![SO-101 tabletop grasping from the overhead camera on the left and the wrist camera on the right](assets/so101.jpg)](https://github.com/zhantaicigu/so101-pi05-posttraining)

*Overhead and wrist cameras during a color-selection task.*

I collected demonstrations and fine-tuned all parameters of π0.5. On 10 held-out trajectories, mean absolute error across five arm joints fell from **30.93° to 4.87°** after 20,000 training steps on M01. This measures offline prediction error. Real-world trials are documented as individual cases.

[Training code](https://github.com/zhantaicigu/so101-pi05-posttraining) · [Deployment guide](https://github.com/zhantaicigu/so101-pi05-posttraining/blob/main/docs/USAGE.md) · [89 M03 demonstrations](https://huggingface.co/datasets/zhuantai/so101-pi05-latest-ab) · [M01 weights](https://huggingface.co/zhuantai/so101-pi05-model-1-20k) · [M03 weights](https://huggingface.co/zhuantai/so101-pi05-model-2-20k)

## Simulation experiments

| Experiment | Observation |
| --- | --- |
| Three-cube stacking · SAC, ManiSkill | Replaying failure states alongside successful trajectories raised final-state successes from 73 to 87 in 192 paired trials. The change varied across seeds (+17, −4, +1). |
| Bimanual manipulation · Unitree G1, MuJoCo | A stack remained stable for 10 seconds after release in one fixed-base simulation. All three retests on the native model with a different end effector failed. |
| Grasp and lift · PPO, MuJoCo Warp | In two independently evaluated runs, the gripper held the object above the threshold at the end in 124/128 and 126/128 simulated environments. |

## Selected first-author papers

- [Scaled Containment for Multi-Agent Systems with Compound Noises and Multiple Dynamic Leaders](https://doi.org/10.1016/j.neucom.2026.134652) · *Neurocomputing*, 2026
- [Scaled Containment Control for First/Second-order Multi-Agent Systems in a Noisy Environment](https://doi.org/10.1016/j.isatra.2026.06.002) · *ISA Transactions*, 2026
- [Stochastic scaled consensus for high-order multi-agent systems in a noisy environment](https://doi.org/10.1002/asjc.3767) · *Asian Journal of Control*, 2026

<details>
<summary>中文简介与工程经历</summary>

我在青岛大学攻读系统科学博士学位，预计于 2028 年 6 月毕业。硕士毕业于临沂大学控制工程专业，本科毕业于青岛大学。

我的研究关注通信噪声下多智能体系统的一致性与包含控制。在机器人学习方面，我用双相机采集示范，训练和部署视觉语言动作模型，并通过回放定位选色错误与夹爪停机的原因。

- **中电科思仪** · 使用 C++ 和 Qt 开发接收机增益自动调整软件及仪器测试数据库。
- **上海禾早电子** · 完成控制板、STM32 固件和触摸屏联调，实现真空冷镶嵌机的压力控制与自动注胶。

</details>

## Tools and resources

Python · PyTorch · JAX · OpenPI · LeRobot · MuJoCo · ManiSkill · MATLAB · C++ · Qt · LaTeX

- [Embodied robotics handbook](https://github.com/zhantaicigu/embodied-robotics-handbook) — Chinese notes on VLA training, evaluation and real-robot deployment.
- [Qingdao University PhD thesis template](https://github.com/zhantaicigu/QDU-PhD-Thesis-LaTeX-Template) — an unofficial LaTeX template with Chinese and English support.
