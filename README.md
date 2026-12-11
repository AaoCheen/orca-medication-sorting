# VLM控制机器人

在 OrcaLab 仿真中（本例用 MuJoCo 模拟运动与接触，可以把这个场景看成一张供机器人练习抓放的虚拟分拣台），Unitree G1 用左手侧抓两只药瓶放进紫筐，用右手从上方抓两只药盒放进蓝筐。本仓库记录这个药品分拣示例的复现过程，重点介绍选用 **DeepSeek-V4.1-Flash-1017**（项目配置的模型 ID 为 `deepseek-flash`）时，一次看图决策如何变成机械臂的一步动作。

![Unitree G1 双臂分拣药瓶和药盒，10 倍速演示](media/orca_run3_crop_10x.gif)

**代码来源** · OrcaPlayground 的官方上游是 openverse-orca。本仓库收录的药品分拣控制代码取自其 fork 的 `handoff/medication-sorting` 分支，版本为 `7e6f6ad`。控制实现归原项目作者，本仓库整理了演示和中文阅读笔记，并保留原 MIT 许可及版权声明。[官方 OrcaPlayground](https://github.com/openverse-orca/OrcaPlayground) · [本例对应的源码版本](https://github.com/JasonZhw/OrcaPlayground/tree/7e6f6ad3912d112112fbc5950dd3318ee548b74f/examples/euler/medication_sorting) · [LICENSE](LICENSE)

## DeepSeek-V4.1-Flash-1017 怎样指挥一次抓取？

`1017` 对应 2026 年 10 月 17 日的模型更新。本项目使用 API 模型名 `deepseek-flash`，由服务端映射到具体版本。[官方更新公告](https://api-docs.deepseek.com/news/news261017/) · [API 模型说明](https://api-docs.deepseek.com/)

以左手抓药瓶为例，一轮控制分三步。

1. **在头部彩色图上找瓶子。** 程序把药瓶外观描述和头图发给 DeepSeek，要求返回中心像素，例如 `{"u":238,"v":174}`。Python 在头部深度帧的对应像素周围取 3×3 邻域中值，用相机标定把它换算成场景里的三维点。
2. **判断夹爪还差哪一步。** 程序把头图和**当前工作手的腕图**一起发给模型。原始深度帧由 Python 处理，模型通过提示词读到“沿接近方向还差约 3.5cm”这样的测量结果。抓左侧瓶子时使用左腕图，抓右侧盒子时换成右腕图。选落点和放置对准只用头图。
3. **执行后再看一眼。** 模型返回动作和建议距离。控制器结合实测余量确定步长，求解关节运动并检查碰撞；移动后重新取图。左手侧抓时 `forward` 表示水平前伸，右手顶抓时同一个词表示下降。

### 提示词与返回值

抓取微调的提示词有固定指令，也会填入当前药品、工作手、测距读数和最近的执行步骤。以下摘自 `decide_grasp_action`。[完整提示词](examples/euler/medication_sorting/tools.py#L722-L738)

> 你是机器人抓取控制器。只输出一行 JSON 指令，不要解释、不要分析过程、不要代码块。
>
> ② 横向居中后看接近深度：若指尖离物体夹持区还有明显距离（未进入指缝/未降到盒体上沿），选 forward；

下面是符合该提示词的**输出示例**：

```json
{"action":"forward","dist_cm":3.5,"seen":"瓶身在两指前方","reason":"还需前伸"}
```

`action` 决定下一步，`dist_cm` 给出模型建议的厘米数，`seen` 和 `reason` 记录它看到了什么、为什么这样选。假设执行时指尖到夹持区还有 **2.4 cm**，`forward` 分支会按实测值生成 **2.4 cm** 的目标位移。能夹时模型给出 `grasp`，程序进入合爪和试抬流程。[步长计算](examples/euler/medication_sorting/agent.py#L498-L519)

“8 个动作词”是两个阶段动作的并集。抓取时可选 `grasp / left / right / forward / backward / retreat / skip`；放置时可选 `aligned / left / right / forward / backward`。例如 `{"action":"aligned","dist_cm":0,"seen":"药瓶位于紫筐口上方"}` 表示模型建议下放。松爪后，仿真中的物体与筐的几何关系决定是否记为成功。

## “动作原语”具体指什么？

这里的**动作原语**指控制程序可以重复调用的一项基本操作。例如，`micro_adjust(arm, dx, dy, dz)` 让指定手臂的夹爪在三个轴上移动一小段（单位为米），`grasp(arm, closure, seconds)` 按指定闭合程度和时长驱动夹爪。模型返回的 JSON 先由 Python 解释，再由程序选用这些操作。[微调实现](examples/euler/medication_sorting/tools.py#L278) · [夹爪实现](examples/euler/medication_sorting/tools.py#L372)

| 此刻要解决的问题 | DeepSeek 的输出示例（仅列关键字段） | Python 接下来做什么 |
|---|---|---|
| 药瓶在哪？ | `{"u":238,"v":174}` | 在头图上定位，再结合深度估算目标位置。这里的两个数是像素。 |
| 指尖还要往哪走？ | `{"action":"forward","dist_cm":3.5}` | 解释抓取方向，用实测余量确定步长，调用 `micro_adjust`。这里的数是建议移动的厘米数。 |
| 现在能夹了吗？ | `{"action":"grasp","dist_cm":0}` | 进入夹取流程，控制夹爪闭合，再试抬检查物体是否跟随。 |
| 药瓶该落在筐里哪里？ | `{"ready":true,"dx_cm":-3,"dy_cm":0,"seen":"左侧空"}` | 以筐中心为基准解释偏移量，结合筐口范围和已放物体的位置确定落点。 |

因此，读日志时先看**是哪一个函数在问模型**。`point` 问的是图像位置，`decide_grasp_action` 问的是下一步动作，`plan_placement` 问的是筐内落点。像 `aligned` 这样的回复表达“可以下放”的判断，随后才轮到控制程序检查并驱动机械臂。

## 从哪些函数读起？

| 函数 | 输入 | 输出或执行效果 |
|---|---|---|
| [tools.py · point](examples/euler/medication_sorting/tools.py) | 相机图像字典、目标外观描述 | 模型回复像素 `(u,v)`；函数融合标定与可用深度后返回世界坐标 `(x,y)`，失败返回 `None` |
| [tools.py · decide_grasp_action](examples/euler/medication_sorting/tools.py#L690) | 工作手、目标描述、图像，可附测距文字、动作历史和反馈 | 解析模型 JSON，返回 `(action, reason, seen, dist_m)`；函数返回的距离单位是米 |
| [agent.py · execute_tasks](examples/euler/medication_sorting/agent.py#L58) | 工具对象、任务配置、双臂初始位姿、运行记录目录 | 串起定位、对准、抓取、搬运和入筐校验，返回任务是否完成 |
| [tools.py · micro_adjust](examples/euler/medication_sorting/tools.py) | 工作手、三轴位移（米）、目标或被搬运物体 | 执行一次微调，返回含成功状态与结果码的 `SkillResult` |

各阶段 JSON 对照表、深度不可用时的处理，以及放置与恢复策略见 [模型接口笔记](notes/08-模型接口.md)。安装、启动和运行验收见 [笔记索引](notes/README.md)。

## 换一个 VLM，能比较什么？

接入其它模型更适合作为具身空间推理能力的横向对比实验。保持场景、初始摆放、提示词和控制器一致，可以分别记录目标点是否准确、首次抓取是否成功、微调次数和最终入筐数。这样能区分两种容易混在一起的能力：认出药瓶，以及判断指尖是否已经伸到能夹住它的位置。

- **EmbodiedBench** 在四个环境的 1,128 个任务上评估了 24 个多模态模型。表现最好的 GPT-4o 平均得分为 28.9%，低层操作比高层语义任务更具挑战。这也解释了为何本例值得单独观察抓取微调。[论文](https://arxiv.org/abs/2502.09560)
- **VLABench** 提供 100 类面向机械臂的操作任务，可进一步考察模型在不同物体、空间关系和长程任务上的表现。[论文](https://arxiv.org/abs/2412.18194)
- **Code as Policies** 展示了语言模型如何调用感知与控制函数来组织机器人行为，可对照本例中模型决策与 Python 控制函数的接口来读。[论文](https://arxiv.org/abs/2209.07753)
