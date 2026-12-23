# PIPER 双臂 Demo 使用说明书

双 CAN 独立总线控制 PIPER 双臂：**can1=左臂、can2=右臂**（各自独立 USB-CAN 适配器，均 1Mbps，默认 ID 无偏移）。板载 MCP2515 占用 can0，接口由 `can_ifaces.py` 统一解析。

> **重要**：如果左右臂接反，用 `swap_arms.py` 识别并交换，所有脚本都支持 `--left/--right` 参数指定 CAN 口。

## 目录结构

```
demo/
├── piper_menu.py         # 统一交互入口（诊断/需求测试）
├── arm_doctor.py         # 现场诊断修复助手（子菜单）
├── can_fix.sh            # CAN 口诊断与修复（gs_usb 驱动问题）
├── setup_env.sh          # 一键环境配置（依赖 + CAN 口拉起）
├── zero_arms_test.py     # 双臂安全归零
├── joint_test.py         # 所有关节测试（逐关节往返运动）
├── swap_arms.py          # 左右臂 CAN 口识别/交换
├── dual_arm_fruit_demo.py # 需求 2-1 主程序（水果递送全流程）
├── params.yaml           # 全部现场可调参数（点位/夹爪/速度/抓取，改这一个文件）
├── params.py             # 参数加载器（YAML 覆盖 + 内置默认值 + 启动打印）
├── voice_stream.py       # 实时麦克风流式识别 + 声纹门控（--who 指定单人）
├── voice_asr_mic.py      # 麦克风 ASR + VAD 切句（可下载模型）
├── voice_tcp_example.py  # TCP JSON 接入范例
├── voice_module.py        # 语音接入层（指令契约 + 订单状态机）
├── voice_sim.py           # 语音交互模拟器（不碰 CAN）
├── test_voice_offline.py  # 语音状态机用例回归
├── test_voice_integration.py  # 语音端到端集成测试（假臂）
├── fruit_test.py          # 需求 2-1 交互式功能测试（子菜单）
├── monitor_arms.py       # 位姿实时监控（只收不发，被主程序自动调用）
├── calibrate_pose.py     # 标定辅助（读末端位姿写入 YAML）
└── 离线检查工具（均不接触 CAN）——
    ├── arm_frames.py             # 世界系<->右臂 base 坐标变换（520mm 外参）
    ├── collision_check.py        # 连杆级双臂碰撞计算
    ├── audit_points.py           # 各点位 FK + 关节限位审计
    ├── audit_flow.py             # 按需求时序逐段碰撞审计
    ├── audit_flow2.py            # 穿插高位候选对比
    ├── raise_grasp_point.py      # 抬高抓取点并求关节角（DLS 逆解）
    ├── check_cup_target_reachable.py # 校验 MOVE_P 笛卡尔目标可达性
    └── _selftest_frames.py       # 坐标系往返一致性自检
```

## 快速开始

```bash
# 0. 统一交互入口（推荐）
python3 piper_menu.py
# 主菜单选择 [1] 诊断与修复，或 [2] 需求 2-1 功能测试

# 1. 环境配置（安装依赖 + 拉起全部 can 接口）
sudo bash setup_env.sh

# 2. 检查 CAN 口是否正常（机械臂失联时先跑这个）
sudo bash can_fix.sh

# 3. 确认左右臂映射（J1 会小幅转动，观察哪只臂在动）
python3 swap_arms.py

# 4. 双臂归零
python3 zero_arms_test.py

# 5. 关节测试（验证每个关节正常）
python3 joint_test.py

# 6. 运行主程序
python3 dual_arm_fruit_demo.py
```

## 开发与部署（虚拟机 → 3588）

**约定：`demo/` 是唯一权威副本，改代码只在虚拟机上改。**  
3588 上的 `~/demo/` 是部署产物，不要直接在板子上改代码——改了下次部署就被覆盖。

完整流程：

```bash
# 虚拟机上
vim demo/xxx.py                        # 1. 改代码
git add demo/ && git commit -m "..."   # 2. 提交
bash demo/deploy.sh                    # 3. 打包上传 + 远端自动校验

# 3588 上
bash ~/demo/start.sh --motor-info-hz 50   # 4. 启动（自动 source 环境）
```

`deploy.sh` 自动完成打包、scp 上传、远端解压，并对所有 `.py`/`.sh`  
做语法自检 + 关键文件存在性检查（`MotorInfoPublisher`、`start.sh`）。

| 脚本                  | 运行位置 | 作用                    |
| ------------------- | ---- | --------------------- |
| `deploy.sh`         | 虚拟机  | 一键打包上传到 3588（含语音模型同步） |
| `start.sh`          | 3588 | 启动主程序，自动 source 环境并自检 |
| `setup_env_3588.sh` | 3588 | 装 apt/pip 依赖（首次部署用一次） |

覆盖 `PIPER_3588_HOST` / `PIPER_3588_DIR` 可换目标机器。

### 语音模型随部署一起同步

语音模型共 268MB（SenseVoice 240MB + 声纹 38MB + silero VAD），板子连不上  
GitHub/hf-mirror，只能从本机推。`deploy.sh` 会**逐文件比对 sha256**，板上缺哪个补  
哪个，全都一致时一个字节都不发（正常部署只多几百毫秒）。

模型源目录固定为 `demo/asr_models/`（已被 `.gitignore` 忽略，不进代码包）：

```
demo/asr_models/
├── silero_vad.onnx                                            632K  VAD 切句
├── 3dspeaker_..._zh-cn_16k-common.onnx                         38M  声纹
└── sherpa-onnx-sense-voice-...-2024-07-17/{model.int8.onnx, tokens.txt}
                                                             228M+308K  识别
```

换新机器重建这个目录：

```bash
cd demo && mkdir -p asr_models
# SenseVoice：从官方 int8 包解出，注意解压后目录名不带 -int8
tar xjf ../sherpa-onnx-sense-voice-zh-en-ja-ko-yue-int8-2024-07-17.tar.bz2 \
    -C asr_models sherpa-onnx-sense-voice-zh-en-ja-ko-yue-2024-07-17/{model.int8.onnx,tokens.txt}
# 声纹
cp ../3dspeaker_speech_eres2net_base_200k_sv_zh-cn_16k-common.onnx asr_models/
# VAD：只有小文件，从任意已有板子取回即可
scp neardi337-local:'~/asr_models/silero_vad.onnx' asr_models/
```

| 参数           | 效果           |
| ------------ | ------------ |
| （默认）         | 按 sha256 缺则补 |
| `--voice`    | 强制重传全部 268MB |
| `--no-voice` | 完全跳过模型同步     |

板子上建议跑 `pip3 install sherpa-onnx`（板子版本 1.13.8 已验证可用）；apt/pip  
依赖由 `setup_env_3588.sh` 负责。

### 为什么必须用 `start.sh` 而不能直接 `python3`

`dual_arm_fruit_demo.py` 依赖 `com_interfaces` 消息包，它装在 ROS2 工作空间的  
`install/` 下。不 source 工作空间的话 import 失败，程序会**静默跳过**  
`/Control/MotorInfo` 发布——机械臂动作一切正常，但话题一个字节都不发。  
`start.sh` 启动前会强制检查环境，不满足就直接退出、不碰机械臂。

### 验证话题

```bash
# 另开终端，注意两个终端都要 source 同样的环境
source /opt/ros/humble/setup.bash && source ~/ros2_ws/install/setup.bash
ros2 topic list | grep MotorInfo
ros2 topic echo /Control/MotorInfo --once
```

## 各脚本详细说明

### piper_menu.py — 统一交互入口

```bash
python3 piper_menu.py
```

主菜单：

- `[1]` 诊断与修复：进入 `arm_doctor.py`，运行诊断、查看错误报警、清除错误、使能、归零、关节测试等。
- `[2]` 需求 2-1 功能测试：进入 `fruit_test.py`，测试语音占位、跳舞、夹水果、夹杯子、放杯口及完整流程。
- `[3]` 点位限位审计：打印各示教点的 FK 位置与关节限位违规。
- `[4]` 全流程碰撞审计：按需求时序逐段计算两臂连杆最小间距。
- `[5]` 递送 MOVE_P 可达性：校验二维码放置点及其上方点是否在实机限位内有解。
- `[6]` 坐标系自检：验证世界系<->右臂 base 变换往返一致。
- `[0]` 退出。

> `[3]`~`[6]` 为**离线检查**，不连接 CAN，机械臂可保持不动，适合改完点位先验证再上机。

指定 CAN 口：`python3 piper_menu.py --left can1 --right can2`。

### 坐标系约定（重要）

**世界系 = 左臂 base 系**。右臂 base 相对左臂为 `(0, -520, 0) mm`（实测：两臂中心相距 520mm、同向安装），定义在 `arm_frames.RIGHT_BASE_XYZ`。

- 示教点常量（`LEFT_*` / `RIGHT_*`）都是**各臂自身 base 系的关节角**，用 MOVE_J 下发，不需转换。
- 视觉/二维码给出的**世界系笛卡尔坐标**，下发右臂前必须经 `arm_frames.world_to_right()` 转换，否则会因臂展不足而触发 0x04 或误动作。
- 关节角（度）与笛卡尔（mm）**不可混用**——历史上多次故障源于此。

### arm_doctor.py — 现场诊断修复助手（子菜单）

交互式诊断修复，自动检查并引导你解决各种突发状况：

```bash
python3 arm_doctor.py                          # 交互式诊断+修复
python3 arm_doctor.py --left can1 --right can2 # 指定 CAN 口
python3 arm_doctor.py --auto                   # 自动诊断（不交互，只报告问题）
```

自动检查：CAN 口状态、gs_usb 驱动错误、左右臂反馈、使能状态、左右臂映射、关节错误报警。  
交互菜单：修复 CAN 口、**查看错误报警**（0x261-0x266 状态字节，列出电压过低/过温/过流/碰撞/堵转等）、**清除关节错误**（0x475 clear_err=0xAE）、使能、归零（单臂/双臂）、关节测试（单臂）、左右臂识别。

**现场遇到问题先跑这个脚本。**

### can_fix.sh — CAN 口诊断与修复

解决 candleLight USB-CAN（`1d50:606f`）与 gs_usb 驱动的兼容性问题（"Unexpected out of range echo id" 等错误导致 CAN 口静默失联）。

```bash
sudo bash can_fix.sh          # 诊断 + 修复
sudo bash can_fix.sh --check  # 仅诊断，不修复
```

检查项：USB-CAN 数量、CAN 接口、dmesg gs_usb 错误、3 秒数据流、txqueuelen。  
修复动作：重载 gs_usb 驱动 → 重新拉起 can1/can2（1Mbps + txqueuelen 1000）。

**机械臂失联时先跑这个脚本**，再跑归零。

### setup_env.sh — 环境配置

```bash
bash ./start.sh --voice-who lf --no-dancesudo bash setup_env.sh
```

安装依赖（g++、can-utils、python-can、piper_sdk），拉起所有 CAN 口（1Mbps + txqueuelen 1000）。

### zero_arms_test.py — 双臂安全归零

```bash
python3 zero_arms_test.py                          # 双臂，默认 can1=左臂 can2=右臂
python3 zero_arms_test.py --left can1 --right can2 # 显式指定
python3 zero_arms_test.py --left can1              # 只归零左臂
python3 zero_arms_test.py --right can2             # 只归零右臂
python3 zero_arms_test.py --duration 30            # 归零时长（默认 20 秒）
```

流程：清除关节错误（0x475）→ 使能（0x471 motor=7）→ 100ms 流式归零 → 验证关节角与使能状态。

> **注意**：PIPER 关节控制是流式指令，停止发送会失能坠落。归零期间不要中断。

### joint_test.py — 所有关节测试

```bash
python3 joint_test.py                          # 双臂，默认 can1=左臂 can2=右臂
python3 joint_test.py --left can1 --right can2 # 显式指定
python3 joint_test.py --left can1              # 只测左臂
python3 joint_test.py --right can2             # 只测右臂
```

流程：使能 → 回零 → 逐关节 ±10° 往返 2 次 → 读取反馈判断是否到位 → 夹爪开合测试（开→合→开）→ 结束回零。输出每个关节及夹爪的 OK/异常 结果表。

### swap_arms.py — 左右臂识别/交换

```bash
python3 swap_arms.py                          # 识别当前映射对应哪只臂
python3 swap_arms.py --left can1 --right can2 # 指定候选 CAN 口
python3 swap_arms.py --swap                   # 直接输出交换后的配置（不测试）
```

依次在指定 CAN 口使能并小幅转动 J1，提示你观察哪只臂在动，输入"左/右"，自动判断当前配置是否反了并输出交换结果。

### dual_arm_fruit_demo.py — 需求 2-1 主程序

```bash
python3 dual_arm_fruit_demo.py                 # 完整递送流程 + 后台位姿监控
python3 dual_arm_fruit_demo.py --count 3       # 直接指定水果数量 M（跳过语音）
python3 dual_arm_fruit_demo.py --voice         # 启用语音下单（stdin 模拟源）
python3 dual_arm_fruit_demo.py --dance-only    # 仅舞蹈（无命令状态）
python3 dual_arm_fruit_demo.py --no-monitor    # 关闭后台监控
python3 dual_arm_fruit_demo.py --bpm 90        # 舞蹈节拍
```

流程：语音下单 → 右臂抓杯子 → 视觉给水果坐标 → 左臂抓取放入杯中（循环）→ 右臂递送杯子到目标点。无命令时双臂舞蹈。  
后台自动启动 `monitor_arms.py` 监控位姿（日志 monitor.log）。

### params.yaml — 现场参数总表（改参数只改这一个文件）

`dual_arm_fruit_demo.py` / `test_grasp_fruit_right.py` / `move_test.py` 的所有可调量  
（示教关节角、夹爪行程与力矩、速度、容差、超时、抓取深度/倾角/工具长）统一放在  
`params.yaml`，**改完重启程序即生效，不需要动代码**。

```yaml
points:        # 示教关节角（①夹草莓 ②安全高度 ③放草莓 ⑤夹杯 ⑥持杯位 零位/保持位）
gripper:       # 开/合行程、力矩（默认/水果/杯子分开）、到位容差与超时
motion:        # 各段速度 %、到位容差、运动超时、流式发送间隔
dance:         # 舞蹈节拍与摆幅
vision_grasp:  # 工具长、沿轴回退、夹持深度、预抓高度、倾角搜索范围、时序、逆解参数
```

- 单位：关节角/角度 = 度，行程/位移/坐标 = mm，力矩 = 0.001N·m（5000 = 5N·m），速度 = %（1-100），时间 = s
- **删掉某一项** → 自动回落 `params.py` 里的内置默认值（文件缺失也能跑）
- **键名写错或多出未知键** → 启动时在 stderr 点名报出，不会静默用默认值
- **启动时会逐行打印全部生效值**（前缀 `[参数]`），现场核对「改的是哪一版」看这段即可
- `params.py` 只做加载与转发，`demo/` 下各脚本从它 import 常量，不要直接改脚本里的数值

### 语音模块

语音识别由**独立模块**负责（ASR 不在本工程内置），本工程只维护订单状态机与流程控制。

```bash
python3 voice_sim.py            # 交互式语音模拟（不碰 CAN）
python3 voice_sim.py --demo     # 跑一遍典型对话
python3 voice_sim.py --cases    # 跑语音用例回归
python3 test_voice_offline.py   # 状态机用例（31 项）
python3 test_voice_integration.py  # 端到端集成（13 项，假臂）
```

### 语音流式识别（voice_stream.py）

```bash
# 列出声纹库
python3 voice_stream.py --list

# 登记声纹（需说 3 段，每段 5s）
python3 voice_stream.py --enroll --name 小元
# 没麦克风时：先用手机/电脑录 3 段 16k 单声道 wav，再登记
python3 voice_stream.py --name 小元 --enroll-file a.wav b.wav c.wav

# 只认指定人（推荐）
python3 voice_stream.py --who 小元

# 直接识别（不做声纹门控）
python3 voice_stream.py
```

- `plughw:4,0`（DJI Mic Rx）→ VAD 切句 → SenseVoice 识别 → 终端流式回显
- 声纹库 `~/.piper_voice/voiceprints.npz`（每人独立向量），旧版 `voiceprint.npy` 自动升级
- `--who NAME`：只认指定一个人。空库/缺模型/名字不存在时会报错退出
- 模型需放在 `~/asr_models/`（`deploy.sh` 会自动同步到板子）

指令词：唤醒「小元小元」；水果「西梅/草莓/橘子」；数量 1~10；「现在开始」；控制「暂停/恢复/停止/复位」。

接入真实语音模块：继承 `voice_module.VoiceInterface` 实现 `_source()`（产出 `{"text": ...}`）与  
`_emit(event)`（接收 `order_start`/`paused`/`speech` 等事件），传给 `VoiceStateMachine` 即可。

### fruit_test.py — 需求 2-1 交互式功能测试

```bash
python3 fruit_test.py
```

交互菜单可单独测试每个功能，每个动作支持**固定点**（预设示教位姿）或**自选点**（输入笛卡尔坐标 X,Y,Z,RX,RY,RZ mm,deg）：


| 选项  | 功能            | 说明            |
| --- | ------------- | ------------- |
| [1] | 语音模块          | 占位，输入水果种类/数量  |
| [2] | 跳舞            | 指定 BPM 和时长    |
| [3] | 夹草莓           | 固定点/自选点       |
| [4] | 夹杯子           | 固定点/自选点       |
| [5] | 左手夹草莓放右手上方2cm | 固定点/自选点       |
| [6] | 归零            | 双臂回零位         |
| [7] | 完整动作测试        | 固定点，按需求步骤 1-7 |
| [8] | 完整动作测试（自选点位）  | 逐点位询问，未设置用固定点 |

### monitor_arms.py — 位姿实时监控

```bash
python3 monitor_arms.py --duration 60          # 监控 60 秒
python3 monitor_arms.py --duration 0           # 持续监控
python3 monitor_arms.py --log monitor.log      # 指定日志文件
```

只收不发，不干扰机械臂。解析双臂关节角/末端位姿/使能状态，实时打印 + 写日志。

### calibrate_pose.py — 标定辅助

```bash
python3 calibrate_pose.py --can can1 --yaml src/task_manager/config/tasks/fruit_delivery/value_01.yaml
```

读取当前末端位姿（mm/度）→ 自动换算（mm→米、度→四元数）→ 列出 YAML 中所有 target_pose 行 → 选择覆盖 → 写入并备份。

## 协议速查（msg_v2，大端序）

| 帧             | 功能                      | 数据                                                                       |
| ------------- | ----------------------- | ------------------------------------------------------------------------ |
| 0x151         | MotionCtrl_2            | [ctrl_mode, move_mode, spd_rate, mit_mode, residence, install_pos, 0, 0] |
| 0x152/153/154 | 末端位姿 XY/ZRX/RYRZ        | 各 2×int32 BE，0.001mm / 0.001°                                            |
| 0x155/156/157 | 关节 J1J2/J3J4/J5J6       | 各 2×int32 BE，0.001°                                                      |
| 0x159         | 夹爪                      | [angle int32, effort uint16, status, set_zero]                           |
| 0x471         | 使能/失能                   | [motor_num, 0x02使能/0x01失能, 0×6]                                          |
| 0x475         | 关节配置                    | [joint_num, set_zero, acc_eff, acc_H, acc_L, clear_err, 0, 0]            |
| 0x2A5/2A6/2A7 | 标准关节反馈 J1J2/J3J4/J5J6   | 各 2×int32 BE，0.001°                                                      |
| 0x3A4/3A5/3A6 | 当前实机关节反馈 J1J2/J3J4/J5J6 | 各 2×int32 BE，0.001°                                                      |
| 0x2A8 / 0x3A7 | 夹爪反馈                    | angle(int32), effort(int16), status(u8)                                  |
| 0x261-0x266   | 驱动器低速状态                 | Byte5 bit6=使能                                                            |

## 关键注意事项（实机实测）

1. **使能必须用 `motor_num=7`**（`471#0702000000000000`），不能用 0xFF（含夹爪会失败）
2. **关节控制是流式指令**，停止发送会失能坠落 → 必须持续循环发送
3. **双臂必须同一循环同时发送**（顺序发送时等待的臂会失能坠落）
4. **发送间隔 100ms**（频率过高 CAN 缓冲区满 Errno 105）
5. **驱动器错误锁存**会导致整臂不响应运动指令 → 归零脚本已自动清除（0x475 clear_err=0xAE）
6. **0x261-0x266 低速反馈的角度字段是异常值**，真实关节角在标准 `0x2A5/0x2A6/0x2A7`；当前实机重启后反馈映射为 `0x3A4/0x3A5/0x3A6`，程序会自动识别
7. **gs_usb 驱动问题**导致 CAN 口静默 → 跑 `sudo bash can_fix.sh`

## 新增脚本规范

**以后新增任何脚本，必须在本 README 的"各脚本详细说明"中补充用法说明。**
