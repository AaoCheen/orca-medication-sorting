# 04 · OrcaLab 安装与配置

> 阶段 3：装 OrcaLab、注册账号、订阅资产、导入场景。状态：进行中（已用 A6000 启动；资产/场景待完成）

## 关键结论（2026-12-10 核实）

- Linux / Windows 目前**都没有 .exe / .deb / .tar.gz 安装包**
- 官网下载页 <https://www.orca3d.cn/download/> 只是「注册账号 + 产品文档引导」页，页面原话：exe 安装包"后续版本提供"
- OrcaLab 真正分发形式是 **PyPI 包 `orca-lab`**，装完用 `orcalab` 命令启动 GUI

## 3.1 安装

```bash
conda create -n orcalab python=3.12 -y
conda activate orcalab
pip install orca-lab==26.9.1
orcalab          # 启动 GUI
```

版本对照（2026-12-10 查询 PyPI）：

| 包 | 最新版 | 本项目应装 |
|---|---|---|
| `orca-lab` | 26.10.2 | **26.9.1**（与 README 钉住的 `orca-gym==26.9.1` 配套） |
| `orca-gym` | 26.10.2 | 26.9.1（由 orca-lab 自带，勿手动覆盖） |

注意事项：

- 首次启动自动下载 `orcalab-pyside`（较大），耗时可达数分钟，属正常
- 必须在桌面图形环境启动（有 X11/Wayland），不能纯 SSH
- 启动前确认 `nvidia-smi` 正常，否则会提示无物理引擎
- 系统要求：Ubuntu 22.04/24.04、Python ≥3.12、32 GB+ 内存、RTX 3060 及以上（本机满足）
- 若 26.9.1 有问题再试最新 `pip install orca-lab`，但注意与 `orca-gym` 版本搭配

### 3.1.1 首次启动生成的默认工作区（`~/Desktop/orcaplayground`）

首次启动 `orcalab` 时，它会提示"安装配套 OrcaPlayground"，把 **release/26.9.1 版官方示例仓库**装到桌面：

- 记录文件：`~/.orcalab/playground_meta.json`
  ```json
  {"install_path": "/home/aeon/Desktop/orcaplayground", "conda_env": "orcalab",
   "orcalab_version": "26.9.1", "installed_at": "2026-12-10T12:52:44Z"}
  ```
- 内容：326 MB，`release/26.9.1` 分支示例（character / g1 / fluid 等），**不含 `medication_sorting`**
- 结论：它只是 OrcaLab 自带 demo 的工作区，**不是本项目的代码**；药品分拣代码在 `~/Desktop/Project/OrcaPlayground`（handoff 分支）
- 正确用法：启动时把工作目录指向本项目，不要在桌面那份里开发：
  ```bash
  conda activate orcalab
  cd ~/Desktop/Project/OrcaPlayground
  orcalab .          # 或 orcalab /home/aeon/Desktop/Project/OrcaPlayground
  ```
- 桌面那份可保留作参考，也可删除（约 326 MB）；删除后下次启动可能重新询问安装位置

## 3.2 账号

- 注册资产库账号：官网 <https://www.orca3d.cn/download/> 的「01 前往注册 →」，或首次启动 `orcalab` 时在应用内登录
- 每次登录会自动同步云端资产库订阅

## 3.3 订阅资产包（4 个，缺一不可）

| 资产包 | 内容 |
|---|---|
| `NursingHome` | 房间、工作台、背景家具 |
| `unitree_g1_gripper` | Unitree G1 双臂带夹爪机器人 |
| `AutoProductionLine_Warehouse` | 紫色筐、蓝色筐 |
| `Medical` | 4 件药品（calcium / melatonin / herbbox / pharyngitis） |

操作方式（两种都行）：

- **应用内**：OrcaLab 右下侧「资产库（Asset Library）」→ 搜索框逐个输入上面 4 个名字 → 点「订阅」
- **网页端**：<https://simassets.orca3d.cn/> 搜索 → 订阅

要点：

- 订阅是**资产包维度**，会自动带上该包全部子资产
- 订阅后 **下次启动 OrcaLab 时自动下载/更新**；四个都订阅后重启 `orcalab` 等待同步完成
- 不要用「Download Original」（原始包下载有 12 小时内 3 次限制），正常流程只需订阅
- 若提示「路径冲突」，按提示先取消冲突资产包的订阅再操作

## 3.4 导入场景并运行仿真

> OrcaLab 已在运行时（当前正是如此）：直接切到窗口操作，**不要另开一个实例**。

1. 菜单「文件 → 打开布局」
2. 选择 `~/Desktop/Project/OrcaPlayground/docs/assets/medication_sorting/drag_classfication.json`
3. 启动方式选 **「无仿真程序（手动启动）」**
4. 点 **▶ 运行**，场景应处于运行/监听状态

## 3.5 验证

- 界面能看到工作台、G1 双臂、两个筐、4 件药品
- 场景保持运行状态，供 Python 端连接（后续 `--selfcheck` 会检查端口与相机画面）

## 3.6 固定用 A6000 渲染启动（已验证 2026-12-10）

**背景**：引擎（O3DE）的 Vulkan 默认选中了 GT710 的 NVK 驱动（`Game.log`：`Using physical device: NVK GK208B`），渲染时 GPU trap 导致整机卡死。只给 OrcaLab 进程指定 NVIDIA Vulkan 驱动即可，**不需要**改接线、分辨率、Xorg 或系统驱动；GT710 继续负责 HDMI 显示。

**标准启动命令（下次直接用这段）**：

```bash
source ~/miniconda3/etc/profile.d/conda.sh
conda activate orcalab
cd ~/Desktop/Project/OrcaPlayground

VK_DRIVER_FILES=/usr/share/vulkan/icd.d/nvidia_icd.json \
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/nvidia_icd.json \
__NV_PRIME_RENDER_OFFLOAD=1 \
__VK_LAYER_NV_optimus=NVIDIA_only \
__GLX_VENDOR_LIBRARY_NAME=nvidia \
orcalab .
```

- 变量只作用于本次启动，重启后原样可用
- **OrcaLab 已在运行时不要重复启动**（会抢 50051 / 50151 端口）
- 若资产库同步失败，先确认终端里有代理：`echo $https_proxy`（应为 `http://127.0.0.1:7893`）

**验证（三项都通过）**：

| 检查 | 命令 | 期望 |
|---|---|---|
| 引擎设备 | `grep "Using physical device" ~/Orca/OrcaStudio/*/user/log/Game.log \| tail -1` | `NVIDIA RTX A6000` |
| 渲染节点 | `ls -l /proc/<PID>/fd \| grep -o '/dev/dri/[a-zA-Z0-9]*' \| sort -u` | `/dev/dri/renderD128`（10DE:2230） |
| 显存占用 | `nvidia-smi --query-compute-apps=pid,process_name,used_memory --format=csv` | 该进程显示 C+G |

**实测（2026-12-10，PID 332611）**：`Game.log` → `Using physical device: NVIDIA RTX A6000`；进程打开 `/dev/dri/renderD128`；启动阶段 523 MiB，加载场景后约 1.4 GB；期间无新增内核显卡错误。

## 参考资料

- 下载/注册：<https://www.orca3d.cn/download/>
- 官方文档：<https://docs.orca3d.cn/>（JS 渲染，用浏览器看左侧导航）
- OrcaGym：<https://github.com/openverse-orca/OrcaGym>

## 执行记录

| 日期 | 动作 | 结果 |
|---|---|---|
| 2026-12-10 | `pip install orca-lab==26.9.1` | 成功；`orcalab` 命令位于 `~/miniconda3/envs/orcalab/bin/orcalab` |
| 2026-12-10 | 首次启动 `orcalab` | 自动把配套 OrcaPlayground release/26.9.1 装到 `~/Desktop/orcaplayground`（326 MB，无 medication_sorting） |
| 2026-12-10 | 首次启动卡死 | 引擎选中 GT710/NVK（`Using physical device: NVK GK208B`）→ nouveau trap → 整机卡死，详见 `06-排错.md` |
| 2026-12-10 | 用 A6000 渲染启动 | PID 332611；`Game.log` → `Using physical device: NVIDIA RTX A6000`；打开 `/dev/dri/renderD128`；nvidia-smi 为 C+G（523 MiB → 1.4 GB）；无新增内核显卡错误 |
| 2026-12-10 | 登录资产库账号 | 已登录（存在 `~/Orca/orcalab_token.json`） |
| 待办 | 订阅 4 个资产包 | 未确认 |
| 待办 | 导入 `drag_classfication.json` 并 ▶ 运行 | 未做 |
