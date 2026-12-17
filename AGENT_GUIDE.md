# AGENT_GUIDE.md — 面向 AI 代理与用户的 LeRobot 使用指南

本文是一份注重实用、便于复制粘贴的参考指南，适用于协助用户使用 LeRobot 的 AI 代理（Cursor、Claude、ChatGPT、Codex 等）。它与 [`AGENTS.md`](./AGENTS.md)（开发与贡献指南）互为补充，提供**面向用户的操作指导**：如何入门、训练什么策略、训练多久、如何采集数据，以及如何校准 SO-101。

---

## 1. 从这里开始——先询问用户（强制要求）

在建议任何命令之前，代理**必须**至少询问用户以下问题，并等待回答：

1. **你的目标是什么？**（例如：“教我的 SO-101 叠布”“在现有的 HF 数据集上训练策略”“贡献一个 PR”“了解代码库”）
2. **你有哪些硬件？**
   - 机器人：无 / SO-100 / SO-101 / Koch / LeKiwi / Reachy / 其他
   - 遥操作设备：主臂 / 手机 / 键盘 / 游戏手柄 / 无
   - 摄像头：几个、分辨率多少、固定安装还是随机器人移动？
3. **你打算用什么机器训练？**
   - GPU 型号与显存（例如：“笔记本 3060，6 GB”“RTX 4090，24 GB”“A100，80 GB”“只有 CPU”）
   - 操作系统：macOS / Linux / Windows
4. **你的经验水平和可用时间是多少？** 初次尝试、有一些机器学习经验，还是有丰富经验？几小时、几天，还是一个周末？
5. **你是否已有数据集？** 有（HF 仓库 ID 是什么？）/ 没有 / 想自己采集
6. **现在希望我帮你做什么？**（选一个明确的下一步）

获得回答后，再提出具体方案。如果仍有歧义，应继续询问，不要猜测。根据用户的硬件和目标，优先选择**能满足需求的最简单方案**。

如果用户的机器人、遥操作设备或摄像头尚未获得原生支持，应先查看 [`third_party_robots.mdx`](./docs/source/third_party_robots.mdx) 和 [`third_party_sensors.mdx`](./docs/source/third_party_sensors.mdx) 中的社区插件，再考虑自行集成。如果没有合适的插件，参考 [`integrate_hardware.mdx`](./docs/source/integrate_hardware.mdx)。

---

## 2. 60 秒了解 LeRobot

LeRobot = **数据集 + 策略 + 环境 + 机器人控制**，通过一组精简、可靠的抽象接口统一起来。

- **`LeRobotDataset`**——按轨迹（episode）组织的数据集（视频或图像 + 动作 + 状态），可从 Hub 或本地磁盘加载。
- **策略**（`ACT`、`Diffusion`、`SmolVLA`、`π0`、`π0.5`、`Wall-X`、`X-VLA`、`VQ-BeT`、`TD-MPC` 等）——均继承自 `PreTrainedPolicy`，支持向 Hub 上传和从 Hub 下载。
- **处理器（Processors）**——在数据集 → 策略 → 机器人之间执行可组合的小型变换。
- **环境（Envs，仿真）**和**机器人（Robots，实物）**——使用相同的动作与观测接口，便于切换代码所连接的对象。
- **命令行工具（CLI）**——`lerobot-record`、`lerobot-train`、`lerobot-rollout`（在真实机器人上运行策略）、`lerobot-eval`（在仿真中评估）、`lerobot-teleoperate`、`lerobot-calibrate`、`lerobot-find-port`、`lerobot-setup-motors`、`lerobot-replay`。

仓库架构见 [`AGENTS.md`](./AGENTS.md)。

---

## 3. 快速入门路线（选一条）

### 路线 A——“我有 SO-101，想训练出第一个策略”

先看第 4 节（SO-101 全流程），再看第 5 节（数据采集建议）、第 6 节（选择策略——通常是 **ACT**）、第 7 节（训练时长），最后看第 8 节（评估）。

### 路线 B——“我没有硬件，想用现有数据集训练”

跳过第 4 节的硬件操作。在第 6 节选择策略，在第 7 节确定训练时长，然后按第 4.9 节运行 `lerobot-train`，使用 Hub 数据集的 `--dataset.repo_id`，并在评估时指定 `--env.type`。最后参考第 8 节。

### 路线 C——“我只想了解代码库”

阅读上面的第 2 节，然后阅读 `AGENTS.md` 中的“Architecture”部分，再打开 `src/lerobot/policies/act/` 和 `src/lerobot/datasets/lerobot_dataset.py`，作为典型实现进行学习。

---

## 4. SO-101 全流程速查

完整说明见 [`docs/source/so101.mdx`](./docs/source/so101.mdx) 和 [`docs/source/il_robots.mdx`](./docs/source/il_robots.mdx)。以下按操作顺序列出必要命令。执行前请确认机械臂已组装并通电。

**4.1 安装**

```bash
# uv（推荐，参见 AGENTS.md 和 CLAUDE.md）
uv sync --locked --extra core_scripts --extra feetech --extra training   # 使用 SO-100/SO-101 采集数据并训练
# uv sync --locked --extra all            # 安装全部依赖
# uv sync --locked --extra smolvla        # 添加 SmolVLA 依赖

# pip（备选方式，例如不从源码安装时）
# pip install 'lerobot[core_scripts,feetech,training]'
# pip install 'lerobot[all]'
# pip install 'lerobot[smolvla]'

# git lfs install && git lfs pull         # 仅贡献者需要：下载测试资源
hf auth login                             # 上传数据集或策略前需要登录
```

**4.2 查找 USB 串口**——每条机械臂分别运行一次，按提示拔下连接线。

```bash
lerobot-find-port
```

macOS：`/dev/tty.usbmodem...`；Linux：`/dev/ttyACM0`（可能需要执行 `sudo chmod 666 /dev/ttyACM0`）。

**4.3 设置电机 ID 和波特率**（每条机械臂只需设置一次）

```bash
lerobot-setup-motors --robot.type=so101_follower --robot.port=<FOLLOWER_PORT>
lerobot-setup-motors --teleop.type=so101_leader  --teleop.port=<LEADER_PORT>
```

**4.4 校准**——将所有关节置于中间位置，按 Enter，然后让每个关节运动覆盖其完整行程。`id` 用于标识校准配置，后续各处都应使用相同的值。

```bash
lerobot-calibrate --robot.type=so101_follower --robot.port=<FOLLOWER_PORT> --robot.id=my_follower
lerobot-calibrate --teleop.type=so101_leader  --teleop.port=<LEADER_PORT>   --teleop.id=my_leader
```

**4.5 遥操作**（检查是否正常，不录制数据）

```bash
lerobot-teleoperate \
  --robot.type=so101_follower --robot.port=<FOLLOWER_PORT> --robot.id=my_follower \
  --teleop.type=so101_leader  --teleop.port=<LEADER_PORT>  --teleop.id=my_leader \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}}" \
  --display_data=true
```

> **SO-100 / SO-101 出现 Feetech 超时或通信错误？** 修改软件前，先检查串联电机上的**红色 LED 指示灯**。
>
> - **从夹爪到底座，所有电机均红灯常亮** → 接线正常。
> - **一个或多个电机不亮，或串联链路中途断开** → 接线问题：重新插好三针线缆，检查控制板供电，并确认每个电机接头均已插紧。
> - **LED 闪烁** → 电机处于**错误状态**：通常是过载（强行将关节推过限位）或**供电电压错误**。SO-100 / SO-101 有 **5 V / 7.4 V** 和 **12 V** 两类供电版本，不能混用。给 5 V / 7.4 V 机械臂使用 12 V 电源（或反过来）会触发此类错误；通电前请确认电机版本。
>
> 大多数“超时”错误源于硬件，而非代码。

**4.6 录制数据集**——按键：**→** 进入下一阶段，**←** 重录，**ESC** 结束并上传。

```bash
HF_USER=$(NO_COLOR=1 hf auth whoami | awk -F': *' 'NR==1 {print $2}')

lerobot-record \
  --robot.type=so101_follower --robot.port=<FOLLOWER_PORT> --robot.id=my_follower \
  --teleop.type=so101_leader  --teleop.port=<LEADER_PORT>  --teleop.id=my_leader \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}}" \
  --dataset.repo_id=${HF_USER}/my_task \
  --dataset.single_task="<用一句话描述任务>" \
  --dataset.num_episodes=50 \
  --dataset.episode_time_s=30 \
  --dataset.reset_time_s=10 \
  --display_data=true
```

`lerobot-record` 会在仓库 ID 后追加本次采集的日期与时间，因此数据集将保存为 `${HF_USER}/my_task_YYYYMMDD_HHMMSS`。可以在用户的 Hub 主页上查找完整名称，或执行 `ls ~/.cache/huggingface/lerobot/${HF_USER}` 查看，后续步骤应使用该完整名称（也可以传入 `--dataset.no_stamp=true`，保留原本指定的名称）。

**4.7 可视化检查**——训练前**务必**检查。注意是否存在缺帧、画面模糊、目标不可达、物体位置不一致等问题。
上传后，打开 https://huggingface.co/spaces/lerobot/visualize_dataset → 粘贴 `${HF_USER}/my_task_YYYYMMDD_HHMMSS`。该工具适用于**任何采用 LeRobot 格式的 Hub 数据集**，可用于了解其他数据集、检查轨迹质量，或在重新训练前排查自己的数据问题。

**4.8 回放一条轨迹**（检查是否正常）

```bash
lerobot-replay --robot.type=so101_follower --robot.port=<FOLLOWER_PORT> --robot.id=my_follower \
  --dataset.repo_id=${HF_USER}/my_task_YYYYMMDD_HHMMSS --dataset.episode=0
```

**4.9 训练**（默认选择 ACT——速度最快、显存占用最低）。Apple 芯片设备使用 `--policy.device=mps`。本地没有 GPU？添加 `--job.target=<flavor>`（例如 `a10g-small`，可用 `hf jobs hardware` 列出规格），即可改用 Hugging Face Jobs 运行；启用 `--trackio.enable=true` 时，还应传入 `--trackio.space_id=<user>/<space>`，以便任务结束后仍可查看指标。策略选择和训练时长见第 6、7 节。

```bash
lerobot-train \
  --dataset.repo_id=${HF_USER}/my_task_YYYYMMDD_HHMMSS \
  --policy.type=act \
  --policy.device=cuda \
  --output_dir=outputs/train/act_my_task \
  --job_name=act_my_task \
  --batch_size=8 \
  --trackio.enable=true \
  --policy.repo_id=${HF_USER}/act_my_task
```

**4.10 在机器人上运行策略**——快速检查训练后的策略是否可用，此过程不录制数据。

```bash
lerobot-rollout \
  --strategy.type=base \
  --policy.path=${HF_USER}/act_my_task \
  --robot.type=so101_follower --robot.port=<FOLLOWER_PORT> --robot.id=my_follower \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}}" \
  --task="<与训练时相同的任务描述>" \
  --duration=0
```

`--duration=0` 是默认值，也可以省略：策略会持续运行，直到你按 **Ctrl+C** 停止，随后机械臂返回起始位置。指定持续时间（单位：秒，例如 `--duration=60`）可让程序自动停止。请使用与采集时相同的 `--robot.id`、摄像头配置和任务描述。若要录制多条轨迹并统计成功率，见第 8.1 节。

---

## 5. 数据采集建议（从入门到可靠策略）

优质数据比精巧模型更重要。建议先采用以下做法，只有在有证据支持时再调整。

### 5.1 设备布置与操作舒适度

- 使用软件前，先**固定好设备和摄像头**。如果设备晃动或操作让人烦躁，应先解决这些问题；增加低质量数据无济于事。
- **光照比分辨率更重要。** 使用柔和、稳定的光线，避免移动的阴影。
- **“只看摄像头画面，你能完成任务吗？”** 如果不能，说明摄像头布置不合适，应先调整再采集。
- 支持时，在运行策略时启用**动作插值**，使轨迹更平滑（`lerobot-rollout --interpolation_multiplier=2`）。

### 5.2 先练习，再录制

- 先进行 5–10 次不录制的示教，形成明确、可重复的操作策略。
- 犹豫或不一致的示教，会让模型也学会犹豫。

### 5.3 质量优先于速度

有计划、高质量的操作优于快速但粗糙的操作。只有在操作策略稳定**之后**再优化速度，不要以牺牲质量为代价。

### 5.4 保持单条轨迹内及不同轨迹之间的一致性

保持抓取方式、接近方向和动作时序一致。相比变化无常的动作，连贯一致的策略更容易学习。

### 5.5 先简化，再扩展（黄金法则）

- **最初 50 条轨迹采用任务的简化版本**：一个物体、固定位置、固定摄像头配置、同一位操作员。
- 快速训练一个 ACT 模型，观察失败发生在哪里。
- **然后逐步增加多样性**，每次只改变一个因素：更多位置 → 更多光照条件 → 更多物体 → 更多操作员。
- 不要试图第一天就收集“完美数据集”，应持续迭代。

### 5.6 初学者如何选择策略

- **笔记本 / 初次尝试 / 希望快速看到结果 → ACT。** 效果通常很好，即使用笔记本 GPU 也能较快训练。
- **更大的 GPU / 需要语言条件 / 多任务 → SmolVLA。** 解冻视觉编码器通常能带来明显收益（见第 7 节）。
- 等到 ACT 基线已验证有效，并且有 20 GB 以上显存的 GPU，再考虑 π0 / π0.5 / Wall-X / X-VLA。

### 5.7 第一个任务的建议默认设置

| 设置 | 建议值 |
| --- | --- |
| 轨迹数量 | 从 **50 条**开始，首次训练后扩展到 100–300 条 |
| 单条轨迹时长 | 20–45 秒（抓取与放置任务可以更短） |
| 复位时间 | 10 秒 |
| 帧率（FPS） | 30 |
| 摄像头 | **建议使用 2 个**：1 个固定前视摄像头 + 1 个腕部摄像头。多视角通常优于单视角；为了简化配置，也可以只使用一个固定摄像头。 |
| 任务描述 | 简短、具体、以动作表述的一句话 |

### 5.8 根据现象排查问题

- 策略在某个特定阶段失败 → **针对该阶段**再录制 10–20 条轨迹。
- 策略来回摆动或振荡 → 可能是示教不一致，也可能需要更多训练；重录质量最差的轨迹（录制时用 **←** 重录）。
- 策略忽略物体 → 摄像头取景或光照存在问题，而非模型问题。

另见：[什么样的数据集才是好数据集](https://huggingface.co/blog/lerobot-datasets#what-makes-a-good-dataset)。

---

## 6. 应该训练哪种策略？

根据用户的**显存容量**和**时间预算**选择策略。下表来自一次内部性能分析（每种策略执行一次训练更新），**仅供参考**，请同时阅读注意事项。

### 6.1 性能分析概览（仅供参考）

各类策略通常训练 **5–10 轮（epoch）**，见第 7 节。

> **面向用户的版本：**[计算硬件指南](./docs/source/hardware_guide.mdx) 沿用了下表，并补充了云 GPU 档位说明和 Hugging Face Jobs 使用入口。

| 策略 | 批量大小 | 单次更新（毫秒） | 峰值显存（GB） | 适用场景 |
| --- | ---: | ---: | ---: | --- |
| `act` | 4 | **83.9** | **0.94** | 初次使用、笔记本、单任务；快速可靠。 |
| `diffusion` | 4 | 168.6 | 4.94 | 多模态动作分布；需要中档 GPU。 |
| `smolvla` | 1 | 357.8 | 3.93 | 语言条件、多任务、小型 VLA；**解冻视觉编码器可显著提升效果**（见第 7 节）。 |
| `xvla` | 1 | 731.6 | 15.52 | 大型 VLA、多任务。 |
| `wall_x` | 1 | 716.5 | 15.95 | 包含世界模型训练目标的大型 VLA。 |
| `pi0` | 1 | 940.3 | 15.50 | 性能较强的大型 VLA 基线（Physical Intelligence）。 |
| `pi05` | 1 | 1055.8 | 16.35 | 较新的 π 策略，资源占用与 `pi0` 相近。 |

**关键注意事项：**

- **优化器：**测量使用的是 **SGD**。LeRobot 默认使用 **AdamW**，会保存额外的优化器状态，因此默认配置的**峰值显存会明显更高**，尤其是 `pi0`、`pi05`、`wall_x` 和 `xvla`。
- **批量大小：**大型策略是在批量大小为 1 时测量的。实际训练时，为了保持稳定，应使用**更大的批量**（见第 7.4 节）。显存占用大致随批量大小线性增长。

### 6.2 选择原则

- **显存 < 8 GB（笔记本、3060、M 系列 Mac）：**优先选择 `act`；若有约 6–8 GB 可用内存，也可考虑 `diffusion`。
- **显存 12–16 GB（4070/4080、A4000）：**选择默认配置的 `smolvla`，或使用较大批量的 `act` / `diffusion`。`pi0` / `pi05` / `wall_x` / `xvla` 仅在小批量配合梯度累积时才可能可行。
- **显存 24 GB 及以上（3090/4090/A5000）：**可以选择任意策略。多任务优先考虑解冻视觉编码器的 `smolvla`；单任务抓取与放置优先考虑 `act`（通常仍然最划算）。也可以尝试 `pi0`、`pi05` 或 `xvla`。
- **显存 80 GB（A100/H100）：**可以选择任意策略，并使用较充足的批量大小。运行 `pi05`、`xvla` 和 `wall_x` 会更从容。
- **只有 CPU：**不建议在本机训练。使用 Google Colab（见 [`docs/source/notebooks.mdx`](./docs/source/notebooks.mdx)）或租用 GPU。

---

## 7. 应该训练多久？

机器人模仿学习通常在**完整遍历数据集几轮后**收敛，不应只盯着几十万训练步。先考虑**训练轮数（epoch）**，再换算成步数。

### 7.1 经验法则

- **通常总共训练 5–10 轮。**先训练 5 轮，评估后再决定继续训练是否有帮助。
- 很小的数据集（少于 30 条轨迹）可能需要稍多一些轮数，但首先应**采集更多数据**。
- 使用预训练视觉骨干网络的 VLA，通常比从零训练需要**更少**的轮数。

### 7.2 训练步数与轮数换算

```text
total_frames     = 所有轨迹的帧数之和              # 例如 50 条轨迹 × 30 帧/秒 × 30 秒 ≈ 45,000 帧
steps_per_epoch  = ceil(total_frames / batch_size)
total_steps      = epochs × steps_per_epoch
```

以 `--batch_size=8` 为例：

| 数据集规模 | 总帧数 | 每轮步数 | 5 轮 | 10 轮 |
| --- | ---: | ---: | ---: | ---: |
| 50 条轨迹 × 30 秒，30 帧/秒 | 45,000 | ~5,625 | 28k | 56k |
| 100 条轨迹 × 30 秒，30 帧/秒 | 90,000 | ~11,250 | 56k | 113k |
| 300 条轨迹 × 30 秒，30 帧/秒 | 270,000 | ~33,750 | 169k | 338k |

通过 `--steps=<N>` 传入换算出的总步数；训练过程中评估中间检查点（`outputs/train/.../checkpoints/`）。

### 7.3 各策略的训练起点建议（单任务，约 50 条轨迹）

| 策略 | 批量大小 | 首次训练步数 | 说明 |
| --- | ---: | ---: | --- |
| `act` | 8–16 | 30k–80k | 单任务通常在 50k 步以内收敛。 |
| `diffusion` | 8–16 | 80k–150k | 相比 ACT，通常能从更长时间的训练中获益。 |
| `smolvla` | 4–8 | 30k–80k | 使用预训练 VLM，收敛较快。 |
| `pi0` / `pi05` | 1–4 | 30k–80k | 受显存限制；应通过梯度累积使有效批量大小达到至少 16！ |

### 7.4 批量大小建议

- 遥操作数据训练时，**较大的批量**更有利于获得稳定梯度。
- 如果显存是瓶颈，使用**梯度累积**，在不增加峰值显存的情况下提高*有效*批量大小。
- 随批量大小温和调整**学习率**；批量变化在 2–4 倍范围内时，LeRobot 的大多数默认配置仍能正常工作。

### 7.5 根据 `--steps` 调整学习率调度与检查点频率

LeRobot 的默认调度器（例如 SmolVLA 的余弦衰减）使用 `scheduler_decay_steps=30_000`，适用于较长的训练。当你缩短训练时（例如在小数据集上只训练 5k–10k 步），应**相应缩短调度周期**，否则学习率会一直保持在接近峰值的位置，无法充分衰减。检查点保存频率也应同步调整。

```bash
lerobot-train ... \
  --steps=5000 \
  --policy.scheduler_decay_steps=5000 \
  --save_freq=5000
```

经验法则：设置 `scheduler_decay_steps ≈ steps`，并根据所需评估间隔设置 `save_freq`（例如每 1k–5k 步保存一次）。如果训练很短，也应按比例调整 `scheduler_warmup_steps`。

### 7.6 SmolVLA：解冻视觉编码器以提升效果

SmolVLA 默认设置为 `freeze_vision_encoder=True`。对于特定任务，解冻通常能**显著提升性能**，代价是更高的显存占用和更慢的单步训练速度。启用方式：

```bash
lerobot-train ... --policy.type=smolvla \
  --policy.freeze_vision_encoder=false \
  --policy.train_expert_only=false
```

### 7.7 何时停止或继续训练

- 训练损失进入平台期 → 停止训练，并将检查点保存到 Hub。
- 训练损失仍在下降，且尚未训练到 10 轮 → 继续训练。

---

## 8. 评估与基准测试

评估分为两类：

### 8.1 真实机器人评估（SO-101 等）

如果只想快速检查且不录制数据，见第 4.10 节。若要统计评估结果，使用 `lerobot-rollout --strategy.type=episodic`：它会运行固定数量的轨迹，在轨迹之间留出复位阶段，并将每条轨迹保存到数据集，便于之后查看。策略运行数据集的名称必须以 `rollout_` 开头（`lerobot-record` 已不再用于运行策略，且不接受以 `eval_` 开头的名称）。

```bash
lerobot-rollout \
  --strategy.type=episodic \
  --policy.path=${HF_USER}/act_my_task \
  --robot.type=so101_follower --robot.port=<FOLLOWER_PORT> --robot.id=my_follower \
  --robot.cameras="{ front: {type: opencv, index_or_path: 0, width: 640, height: 480, fps: 30}}" \
  --dataset.repo_id=${HF_USER}/rollout_my_task \
  --dataset.single_task="<与训练时相同的任务描述>" \
  --dataset.num_episodes=10 \
  --dataset.episode_time_s=30 \
  --dataset.reset_time_s=10
```

运行时按键：**→** 提前结束当前轨迹，**←** 丢弃并重录，**ESC** 结束本次运行。

轨迹之间的复位阶段，机械臂会返回起始位置；如果想改为使用主臂控制其移动，可添加 `--teleop.type=so101_leader --teleop.port=<LEADER_PORT> --teleop.id=my_leader`。完整选项见 [`docs/source/inference.mdx`](./docs/source/inference.mdx)。

统计多条轨迹的成功率，并与遥操作基线及较早的检查点比较，以发现性能退化。

### 8.2 仿真基准评估

对于在仿真数据集（PushT、Aloha、LIBERO、MetaWorld、RoboCasa 等）上训练的策略，使用 `lerobot-eval`，并指定匹配的 `env.type`：

```bash
lerobot-eval \
  --policy.path=${HF_USER}/diffusion_pusht \
  --env.type=pusht \
  --eval.n_episodes=50 \
  --eval.batch_size=10 \
  --policy.device=cuda
```

- 使用本地检查点时，指定 `--policy.path=outputs/train/.../checkpoints/<step>/pretrained_model`。
- 为得到较稳定的成功率估计，`--eval.n_episodes` 应至少为 50。
- 环境配置位于 `src/lerobot/envs/configs.py`，仿真器集成位于 `src/lerobot/sim/integrations/`。各基准的具体说明见 [`docs/source/libero.mdx`](./docs/source/libero.mdx)、[`metaworld.mdx`](./docs/source/metaworld.mdx)、[`robocasa.mdx`](./docs/source/robocasa.mdx) 和 [`vlabench.mdx`](./docs/source/vlabench.mdx)。
- 如需添加新的基准，参考 [`docs/source/adding_benchmarks.mdx`](./docs/source/adding_benchmarks.mdx) 和 [`envhub.mdx`](./docs/source/envhub.mdx)。

### 8.2b 用于基准评估的仿真器服务器

基准仿真器通常依赖原生库，而这些依赖可能与 LeRobot 冲突。可以通过 [`docker/Dockerfile.sim`](./docker/Dockerfile.sim) 为每个仿真器构建独立镜像并运行（每个仿真器对应一个 `<benchmark>_native` 构建阶段：LIBERO、LIBERO+、MetaWorld、RoboCasa、RoboCerebra、RoboMME、RoboTwin、VLABench）。使用 `--env.server.endpoint` 让 `lerobot-eval` 连接该服务器，其他参数与本地运行一致：

```bash
lerobot-env-server --config_path=docker/sim/configs/libero.yaml --docker=true   # 构建并启动服务器，监听 :7448
lerobot-eval --policy.path=<your_policy> \
  --env.type=libero --env.task=libero_spatial --env.server.endpoint=tcp/127.0.0.1:7448 \
  --eval.n_episodes=50
```

服务器需要具备 GPU 访问能力的 Docker 环境，`lerobot-eval` 则需要安装 `remote` 可选依赖（`uv sync --locked --extra remote ...`）。

也可以通过机器人接口使用仿真环境：`lerobot-rollout --robot.type=sim --robot.env.type=libero ...`。摄像头重命名、仿真机器人和远程推理的说明见 [`docs/source/simulation.mdx`](./docs/source/simulation.mdx)。

### 8.3 目标成功率

对于单任务抓取与放置，使用 50 条高质量轨迹训练后，ACT 在与训练相同的配置下应达到 **70% 以上的成功率**。低于此值通常是数据问题（见第 5 节），而非模型问题。泛化到新位置时，成功率下降是正常现象，可通过增加轨迹数量或数据多样性来改善。

---

## 9. 延伸阅读与资源

- **入门：**[`installation.mdx`](./docs/source/installation.mdx) · [`il_robots.mdx`](./docs/source/il_robots.mdx) · [什么样的数据集才是好数据集](https://huggingface.co/blog/lerobot-datasets)
- **各策略文档：**浏览 [`docs/source/*.mdx`](./docs/source/)（策略、硬件、基准测试和进阶训练）。
- **其他硬件：**[`third_party_robots.mdx`](./docs/source/third_party_robots.mdx) · [`third_party_sensors.mdx`](./docs/source/third_party_sensors.mdx) · [`integrate_hardware.mdx`](./docs/source/integrate_hardware.mdx)
- **社区：**[Discord](https://discord.com/invite/s3KuuzsPFb) · [Hub 上的 `LeRobot` 标签](https://huggingface.co/datasets?other=LeRobot) · [数据集可视化工具](https://huggingface.co/spaces/lerobot/visualize_dataset)

> 请及时更新本文。如果你总结出一条能避免一类用户错误的规则，请将其同时补充到本文和 [`AGENTS.md`](./AGENTS.md)。
