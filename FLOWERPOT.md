# 盆栽信号灯（Flowerpot Signal Light）v0.1.0

一句话说明：把终端里看不见的 agent 状态，变成桌上一盆会亮灯的花——花头是 3D 打印的装饰件（可换），底座统一，底座里装灯，agent 干活时花盆跟着变色。

本 fork 与上游关系：Fork 自 [starlight36/vibecoding-signal-light](https://github.com/starlight36/vibecoding-signal-light)。一期（本文档覆盖的范围）不修改任何上游 Rust 代码，只是在上游 Rust 原生运行时 + MCP2221A USB-GPIO 方案之上，套一个盆栽造型的 3D 打印外壳，把裸露的三色 LED 藏进花盆底座里。软件层面完全复用上游 `signal-light-native` 二进制、hook 脚本和信号语言，方便以后随时直接同步上游更新，不产生代码冲突。

## 一期方案：单盆有线版

一期沿用上游的 Rust 原生运行时和 MCP2221A USB-GPIO 方案，电脑用一根 USB 线直接驱动花盆里的灯，没有无线、没有电池、也不需要烧录额外固件。目标是先把灯语跑通，验证整个信号链路，为二期的无线多盆方案打基础。

### 关键设计

底座里用一颗共阳 RGB LED（买不到共阳 RGB 的话，三颗单色 LED 平替效果一样）。三个颜色通道正好对应上游驱动的三路 GPIO：`gp0` 接绿色通道，`gp1` 接黄色通道，`gp2` 接红色通道，默认低电平点亮。一颗 RGB 灯珠就能表达全部灯语，包括绿黄红单色常亮、闪烁，以及三色都亮时呈现的白光——这个白光状态在自检命令 `test --dry-run` 里能直接看到，也是验证三色接线是否正确最直观的办法。

### 硬件购物清单（BOM）

以下淘宝关键词和价格区间是大致估计，仅供参考，具体以实际下单为准。

| 元件 | 用途 | 淘宝搜索关键词建议 | 大致价格区间（仅供参考） |
|---|---|---|---|
| MCP2221A USB转GPIO模块 | 上游运行时驱动灯的硬件桥接，电脑通过 USB 控制三路 GPIO | MCP2221A USB转GPIO转I2C UART 开发板 | 单片约 8～20 元 |
| 共阳 RGB LED 灯珠（或三颗单色 LED） | 花盆底座里的发光元件，三通道对应绿/黄/红 | 共阳 RGB LED 5mm 三色发光二极管 | 灯珠 10 颗约 5～15 元；单色 LED 更便宜，10 颗约 3～8 元 |
| 220Ω～1kΩ 限流电阻 | 每路串一颗，防止 LED 过流烧毁 | 电阻 220欧 1/4W 精密电阻包 | 一包上百颗约 5～10 元 |
| 杜邦线 | 连接 MCP2221A、电阻、LED 之间的线路 | 杜邦线 公对母 母对母 20cm | 一套约 8～15 元 |
| USB 连接线 | 电脑到 MCP2221A 模块的供电与通信线 | USB转Micro USB/Type-C 数据线 短款 | 一根约 5～15 元 |

### 接线说明

默认配置是低电平点亮（`SIGNAL_LIGHT_ACTIVE_LOW` 默认为 true），公共正极接线方式：MCP2221A 的 3.3V 输出接到 RGB LED 的公共正极（common anode），绿、黄、红三路各自的负极端分别串一颗 220Ω～1kΩ 限流电阻后，接到 MCP2221A 的 GP0（绿）、GP1（黄）、GP2（红）三个 GPIO 引脚。

如果手上的灯是共阴极、习惯高电平点亮，接法反过来：每路 GPIO 经限流电阻接到 LED 正极，负极统一接 GND，同时把环境变量 `SIGNAL_LIGHT_ACTIVE_LOW` 设成 `0`（或 `false`/`no`/`off`）。引脚本身也能覆盖，默认值分别是 `SIGNAL_LIGHT_GREEN_PIN=gp0`、`SIGNAL_LIGHT_YELLOW_PIN=gp1`、`SIGNAL_LIGHT_RED_PIN=gp2`。

硬件安全提醒：MCP2221A 的 GPIO 只适合直接驱动小电流 LED，不要直接接 5V/12V 灯组、灯带或继电器这类大电流负载，超出小电流范围一定要加三极管、MOSFET、继电器模块或专用 LED 驱动芯片中转，不然容易烧模块。

### 结构说明

USB 线从盆底走线，整根线藏在底座下方，桌面上看不到线材裸露。花头是纯装饰件，本身不带电，可以按心情换不同造型，因为发光元件全部在底座里，光是从底座往花头方向打上去，透过花头材料本身的透光性呈现出来。

3D 打印件推荐用白色或半透明 PETG 材料，透光效果比不透光的材料好很多，灯光透出来会更均匀柔和，不会出现一个刺眼的点光源。

## 灯语表

12 个 signal 定义在上游代码 `native/src/signals.rs` 的 `build_definitions()` 里，花盆这边直接沿用，不做改动。

| Signal | 含义 | 灯光表现 | 需要你做什么 |
|---|---|---|---|
| `idle` | Agent 空闲 | 绿灯常亮 | 不需要关注 |
| `thinking` | Agent 已收到任务，正在思考/工作 | 绿→黄→红渐变循环 | 不用处理 |
| `working` | Agent 正在执行工具、读写文件或跑命令/测试 | 绿→黄→红渐变循环 | 不用处理 |
| `tool_done` | 一次工具调用完成，仍在工作流中 | 绿→黄→红渐变循环 | 不用处理 |
| `attention` | Agent 停下来等你读结果或继续回复 | 黄灯闪烁（8 次循环） | 需要你看一眼 |
| `permission` | 请求授权/需要明确批准 | 黄灯闪烁（12 次循环，比 attention 更急促持久） | 需要立即关注 |
| `blocked` | 遇到阻塞、失败或无法继续 | 红灯闪烁（12 次循环） | 需要你处理 |
| `done` | 任务已完成 | 黄灯闪烁（8 次循环） | 建议查看最终答复 |
| `session_start` | 会话开始 | 绿灯常亮 | 不需要关注 |
| `session_end` | 会话结束，回到当前聚合状态 | 绿灯常亮 | 不需要关注 |
| `session_done` | 某个 agent 会话结束的提示 | 绿灯柔和闪烁（6 次） | 不用处理 |
| `off` | 关闭所有灯 | 全灭 | 不需要关注 |

多个会话并发时，实际点亮哪个状态由 `aggregate_signals` 函数按优先级决定，从高到低依次是：

`blocked` > `permission` > (`attention` 或 `done`) > (`thinking`/`working`/`tool_done`) > `idle`

也就是说红灯和黄灯这类告警状态不会被另一个正在工作的会话覆盖掉，只要有一个会话卡住或者在等你确认，花盆会一直提醒你，直到那个会话被处理完。

## Claude Code 事件映射表

Claude Code 的各类 hook 事件，通过 `native/src/hooks/claude_code.rs` 里的 `EVENT_TO_SIGNAL` 表映射成上面的 signal。

| Claude Code 事件 | 映射到的 Signal |
|---|---|
| SessionStart | `session_start` |
| UserPromptSubmit | `thinking` |
| PreToolUse | `working` |
| PostToolUse | `tool_done` |
| PostToolUseFailure | `blocked` |
| PreCompact | `working` |
| SubagentStart | `working` |
| SubagentStop | `tool_done` |
| Stop | `turn_end`（内部控制信号，不属于上面 12 个可见 signal；如果 stop_reason 是 max_tokens 或 error，会被强制改成 `blocked` 红灯闪烁） |
| Notification | `attention` |
| PermissionRequest | `permission` |
| SessionEnd | `session_end` |
| 其他未匹配的事件 | 默认落到 `attention` |

## 软件安装与验证

一期不需要改任何代码，只需要编译上游的 Rust 运行时，再用 dry-run 命令确认信号逻辑和自检流程没问题，硬件到手之后再接线联调。

### 前置条件

需要装好 Rust 工具链（`cargo` 和 `rustc`）。macOS 上如果还没装，可以用 `brew install rust`。

### 构建

```bash
cd native && cargo build --release
```

或者不切目录，直接在仓库根目录指定 manifest：

```bash
cargo build --manifest-path native/Cargo.toml --release
```

构建产物在 `native/target/release/signal-light-native`。

### dry-run 自检（不需要接硬件也能跑）

```bash
./native/target/release/signal-light-native list
./native/target/release/signal-light-native play idle --dry-run --speed 0.05
./native/target/release/signal-light-native play working --dry-run --speed 0.05
./native/target/release/signal-light-native play attention --dry-run --speed 0.05
./native/target/release/signal-light-native play blocked --dry-run --speed 0.05
./native/target/release/signal-light-native play permission --dry-run --speed 0.05
./native/target/release/signal-light-native test --dry-run
```

`test --dry-run` 是接线自检命令，会按红→黄→绿→白的顺序依次点亮，跑 2 轮，接线完成之后跑一遍正好用来确认三色接线是否正确——白色就是三通道全开的效果。

还可以模拟一次真实的 Claude Code hook 事件，走的是和线上一样的解析链路：

```bash
echo '{}' | ./native/target/release/signal-light-native claude-code-hook --event PreToolUse --dry-run
```

踩坑提醒：`--speed` 参数是时长乘数，不是倍速。数值越大动画越慢，代码里是拿 `duration_ms * speed` 算出实际播放时长，不是数值越大放得越快。第一次测试的时候用了 `--speed 20`，结果一个 working 动画卡了两分多钟才播完（27 帧 × 2 轮 × 160ms × 20 ≈ 172 秒）。想快速过一遍自检，`--speed` 要用小数值，代码里下限是 0.05（`speed.max(0.05)`），所以测试的时候用 `--speed 0.05` 是跑得最快的。

### install-hooks（硬件到手、接线完成后再跑，现在不要执行）

`scripts/install-hooks` 会往 `~/.claude/settings.json` 的 `hooks` 字段里写入 Claude Code 各事件对应的 hook 命令（指向 `scripts/claude-code-signal-hook`），超时时间一般是 5 秒，`PermissionRequest` 是 10 秒；写入前会自动把原文件备份成 `settings.json.bak-signal-light-install-<时间戳>`。如果同时装了 Codex 支持，还会往 `~/.codex/hooks.json` 写入对应的 Codex hook 配置。

这里只是先说明用途，现在硬件还没接好，不代表要立刻执行。

## 二期规划（计划中，尚未实现）

一期是有线单盆方案，二期计划改成 BLE 无线多盆方案，目前还只是规划，代码没有动。

思路是把电脑端聚合出来的状态直接编码进 BLE advertising 广播包里，花盆端换成 ESP32-C3，只做被动扫描，不建立连接，靠扫到的广播包驱动 LED。这样零连接、可以同时支持多个花盆，电脑这边不用一对一维护连接。

供电计划用小锂电池或者 AAA 电池，不考虑纽扣电池，因为 BLE 扫描本身就要一直耗电，纽扣电池的容量撑不住长期扫描。

## 版本说明

花盆版从 v0.1.0 起步，基于上游 `native/Cargo.toml` 里的 v0.1.2 代码，上游代码零修改。之所以从零开始编号而不是跟着上游版本走，是因为花盆这边改的是硬件形态和文档，不是代码本身，独立编号方便以后区分哪些改动来自上游同步、哪些改动是花盆自己的迭代。
