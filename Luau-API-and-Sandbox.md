# Luau API 与沙箱

插件入口只在受监督的 worker 内执行。编辑器可载入 `docs/rigpanel.d.luau` 获取宿主 API 的类型提示。[Wiki 首页](Home) · [第一个插件](Quickstart-First-Plugin)

## 模块导出

入口脚本返回无元表的模块表。下列键区分大小写，必须用这些原名直接放在表里。缺少必选键或已提供的回调类型有误时，模块加载会失败。v1 和 v2 始终要求 `encode`，只读包可在该回调中调用 `rigpanel.err("unsupported_operation")`。v3 只有在声明任一可写能力或专属设置时才要求 `encode`。

| 导出和签名 | 必须 | 调用约定 |
| --- | --- | --- |
| `inspect(hid) → string` | 否 | 设备检查只读取 `device.firmware_version`，清单须有该能力的读取声明。省略时改用 `read(hid, "device.firmware_version")`。 |
| `check_write_support(hid) → string?` | 否 | 提供此回调时须声明固件读取。写前按当前信任路径使用读取权限，成功结果在此次适配器会话内复用。支持时返回兼容的版本，发现固件不兼容时调用 `rigpanel.err("unsupported_firmware")`。直通回调返回 `nil` 也会拒绝写入。 |
| `read(hid, key) → (RigPanelValue, RigPanelReadContext?)` | 是 | `key` 是清单声明的能力或专属设置键。第一项返回值，第二项可附比较标记。格式或类型不符时会产生 `InvalidResponse`。 |
| `encode(key, value, context?) → { RigPanelPlannedReport }` | 见上文 | 将同一设置预编码为 `1–32` 帧。使用无元表、从 `1` 起连续且没有额外键的数组。此回调执行时没有活动 HID 句柄。报文与可选间隔的规则见下文。 |
| `write(hid, key, value, frames) → ()` | 否 | 按数组顺序调用 `hid.send`，每帧恰好一次。`frames` 的表被冻结，元素是缓冲区副本，发送时仍逐字节核对。省略 `write` 时由宿主按序发送，宿主随后独立调用读取回调确认。 |

`key` 对标准能力沿用原 ID，例如 `audio.eq.peq`。专属设置使用 `setting.<local_id>`，例如 `setting.peq_preset_index`。宿主用已核对的插件 ID 区分各包的专属设置，标签和分组仅用于呈现。`encode` 和 `write` 接收 `RigPanelSettingValue`，即布尔值、整数、档位 ID 或 PEQ 曲线。`read` 的 `RigPanelValue` 还包含固件文本和电量记录。

HID 方法使用点调用，如 `hid.query(request, matches)`。普通脚本异常按阶段映射，模块加载通常为 `InvalidDescriptor`，检查或读取为 `InvalidResponse`，编码或提交为 `UnsafeWrite`。已知的类型化错误会保留，超时及 VM 内存错误也有独立映射。

### 标准值

| 清单 `type` | Luau 类型与结构 |
| --- | --- |
| `bool` | `boolean`。 |
| `integer` | 精确整数，在 `−(2^53−1)` 到 `2^53−1` 内，并满足清单和标准能力的单位、范围及步进。 |
| `choice` | 清单 `values` 中的标准字符串键，例如 `low`、`medium`、`high`。 |
| `firmware_version` | 一个或多个非空 ASCII 数字段，以点分隔。最多 32 字节，保留读到的文本，例如 `"0.10"`。 |
| `peq` | `{ bands = …, preamp_db = … }`。`bands` 有十段，每段恰有 `frequency_hz`、`gain_cdb`、`q_centi` 三个整数键。`preamp_db` 为 `−12..8` 的整数。 |
| `battery_status` | `{ percent = …, charging = … }`，`percent` 是 `0..100` 的整数，`charging` 是布尔值。 |

专属设置使用布尔值、有符号 32 位整数或清单 `values` 中的档位 ID。记录只接受列出的键，记录及数组均须无元表。适配器按清单验证返回值，文本先经过 UTF-8 和 128 字节长度检查，再应用对应的约束。[清单与打包](Manifest-and-Packaging#清单-v3-与插件专属设置)

### 读回比较标记

`read` 的第二项可缺省或为 `nil`，也可为 `0..2^53−1` 的整数，或恰好 8 字节的小端 `u64` 缓冲区。宿主按数值比较整数和缓冲区。`encode` 收到的是同一设置最近一次成功读回的标记，保留该次读回的 Luau 表示形式。一次读取开始时会清除该设置的旧标记。当前已核验的 PureAural 外部策略只接受 `nil`。

宿主比较会话读数和写前快照的标记，再由提交 worker 复读设置值和标记，与快照核对。写前预检先为原值编码，再为目标值编码，因此两者都须能稳定编码。确认已经是目标值时可以返回 `AlreadySet`。实际提交前再次核对包、授权和绑定。进入发送阶段会消耗预检结果及此次读数，同一设置再次编码前要先读回。

同一会话写后读回须同时匹配目标值和原来的标记，才会返回 `Applied`。标记应描述写入前后应保持一致的上下文。[实机结果与诊断](#实机结果与诊断)

## HID 调用

`rigpanel.hid` 转发到当前回调的 HID 句柄，与传给回调的 `hid` 使用相同的权限和目标。句柄只在本次回调期间有效。`inspect`、`check_write_support`、`read` 以及可选的 `write` 可按策略查询。模块加载和 `encode` 阶段没有活动句柄，保存旧句柄也无法延长权限。宿主拥有物理绑定，并在 I/O 前后检查时限和目标。

| 调用 | 报告约定 |
| --- | --- |
| `hid.query(request: buffer, matches: (buffer) → boolean) → buffer` | 在指定集合发送输出报告并等待匹配的输入。输入 ID 不符会跳过，ID 相同但长度不等于 `input_bytes` 会失败。匹配函数只检查候选报告，返回 `true` 接受、`false` 继续等待。在其中再次调用 HID 会被拒绝，回调异常或返回非布尔值会终止查询。 |
| `hid.try_query(request: buffer, matches: (buffer) → boolean) → buffer?` | 仅 `DirectHid` 和对应的离线夹具提供。正常返回匹配报告，符合下文的干净输入超时条件时返回 `nil`。 |
| `hid.send(request: buffer) → ()` | 仅在预检后的 `write` 可用。缓冲区必须逐字节等于下一帧，禁止缺帧、重复、改字节和调换顺序。 |

输出报告长度为 `1..output_bytes`，首字节（缓冲区偏移 `0`）是 `output_report_id`。输入报告首字节是 `input_report_id`。清单的 `input_bytes`、`output_bytes` 各限 `1..4096`，包含报告 ID。Windows 传输会将短输出补零至声明长度，离线夹具比较插件提交的原始字节。两种查询都发送输出报告。直通查询受宿主的目标、阶段和帧约束，命令语义由插件解释，读取也可能改变设备设置或板载状态。[清单与打包](Manifest-and-Packaging)

### 预检报文与节拍

`Verified` 的 `encode` 返回缓冲区数组。`DirectHid` 可在同一数组中使用 `buffer` 或 `{ report = buffer, after_ms = ... }`。`after_ms` 是 `0–50 ms` 的整数，省略时默认为零，单次提交的累计间隔最多 `500 ms`。宿主在首帧前冻结报文和节拍并核算时间，在每个设置报告成功发送后等待约定间隔再允许下一次输出，包含后续查询。`write` 收到的 `frames` 仍是缓冲区数组。

设置计划冻结后，`hid.query` 和 `hid.try_query` 均禁止发送与预检中的任一设置报告相同的内容，比较也覆盖 Windows 补零后的等价形式。`inspect`、读取、写前快照、兼容性探测和写后读回阶段均禁止调用 `hid.send`。

### 干净输入超时与补询

`hid.try_query` 仅在输出报告已完整提交、输入等待超时、读 I/O 已确认回收、绑定仍有效且时间和补询额度有余量时返回 `nil`。发送或回收结果不明、输入无效、匹配函数出错、额度耗尽均会结束操作。

收到 `nil` 后，可中止操作或在同一设置、同一阶段、同一句柄上用原请求字节补询一次。每个直通 worker 最多有 3 次这样的补询机会，仍计入查询次数和时间预算。补询也未匹配时结束操作。成功补询后，由插件按协议取得完整读数并核对一致性。

### 直通传输预算

| 作用范围 | 上限与计数 |
| --- | --- |
| 单个 worker 的输出 | 最多 64 次查询、32 次设置报告，合计最多 96 次输出。`query`、`try_query` 和补询都计入查询次数，进入 I/O 即占用额度。 |
| 单个 worker 的输入 | 最多 512 帧，含清理的旧报告、丢弃的报告和匹配响应。 |
| 单次查询的输入 | 发包前最多清理 32 帧旧报告。达到上限仍无法证明队列已空时拒绝发包。发包后最多处理 32 个候选，错误 ID 和被 `matches` 拒绝的候选均占额度。 |

## 错误与 DSP

`rigpanel.err(code: RigPanelErrorCode) → never` 中止当前调用。只识别下列字符串。其他字符串、非字符串参数和普通 `error(...)` 引发一般脚本错误，由当前阶段映射。`PermissionDenied`、`TimedOut` 等由宿主判定。

| 错误码 | 适用情况 |
| --- | --- |
| `constraint_violation` | 参数或设置超出已声明的约束。 |
| `invalid_response` | 设备回包的格式、内容或解码结果无效。 |
| `unsupported_capability` | 适配器不支持请求的标准能力。 |
| `unsupported_firmware` | 固件版本不支持当前操作。 |
| `unsupported_operation` | 已知能力不支持请求的操作，例如只读能力无法编码写入。 |
| `unsafe_write` | 无法安全生成或按约定提交报文。 |

`rigpanel.dsp.peaking_biquad_q2_30(band: RigPanelEqBand, sample_rate_hz: number) → { number }` 计算一段峰值滤波器。`band` 的三个整数键分别是 `frequency_hz`（`20..20000` Hz）、`gain_cdb`（`−1200..1200`，单位 `0.01 dB`）和 `q_centi`（`20..1200`，单位 `0.01`）。采样率是无符号 32 位整数并严格大于该中心频率的两倍。参数格式或取值范围不符会产生 `ConstraintViolation`。

返回从 `1` 开始的五个有符号 32 位 Q2.30 整数，依次为 `b0, b1, b2, -a1, -a2`。归一化系数乘 `2^30` 后取最近整数，恰好一半时向正无穷舍入。溢出或量化后极点落在单位圆上或圆外产生 `UnsafeWrite`。协议报文的字节顺序、全局增益和发送序列由适配器负责。

## 离线日志

模块初始化和各个回调都可调用 `rigpanel.log(level: RigPanelLogLevel, message: string) → ()`。

```luau
rigpanel.log("debug", "进入固件读取回调")
```

等级从低到高为 `trace`、`debug`、`info`、`warn`、`error`，必须小写。消息须为 Luau 字符串。宿主先校验两项参数，再按离线采集阈值过滤。实机关闭自由文本采集，仍执行相同校验。全局 `print` 保持禁用。日志按 UTF-8 字符边界裁剪并转义控制字符。[CLI 采集级别与输出](Testing-and-Troubleshooting#日志与-hid-trace)

## RGP0 v2 诊断预算

单次离线 worker 的完整回复正文上限为 32 KiB，按 JSON 序列化后的 UTF-8 字节数计，包含结果和转义。模块初始化和各夹具用例共用下列额度，超限时标记截断。

| 诊断区 | 单次上限 | 条目细节 |
| --- | --- | --- |
| 日志 | 4 KiB、32 条 | 每条消息最多取 512 个输入字节。 |
| VM 错误 | 4 KiB、4 项 | 每项最多取 512 个消息字节和 6 层调用栈。 |
| 假 HID Trace | 16 KiB、96 个事件 | 以十六进制显示每帧最多 256 个原始字节的前缀。 |

VM 提供源码位置时，单文件包用逻辑文件名 `plugin.rgp.luau`，行号自动加回清单头的行数，兼容 LF 和 CRLF。ZIP 包用 `plugin.luau` 的原始行号。

ADR 0007 将脚本自由文本、Luau 原始错误、调用栈和 HID 报文原文限定在 RGP0 本地诊断。[实机结果与诊断](#实机结果与诊断)

## 沙箱与时间预算

模块以 Luau 文本加载。全局环境、标准库表、`rigpanel`、`rigpanel.dsp`、`rigpanel.hid` 和活动的 `hid` 表均只读。脚本可使用局部状态。可用标准库为 `bit32`、`buffer`、`math`、`string`、`table`、`utf8`。基础全局白名单为 `_G`、`_VERSION`、`assert`、`error`、`getmetatable`、`ipairs`、`next`、`pairs`、`rawequal`、`rawget`、`rawlen`、`rawset`、`select`、`setmetatable`、`tonumber`、`tostring`、`type`、`typeof`、`unpack`，外加宿主提供的 `rigpanel`。

沙箱移除了 `require`、`package`、`io`、`os`、`debug`、`loadstring`、`loadfile`、`dofile`、`getfenv`、`setfenv`、`pcall`、`xpcall`、`coroutine` 和 `print` 等全局，脚本也无文件、网络、环境变量、进程、设备枚举或音频接口。外部和离线路由在读取正文前核对 Windows Job Object 的单进程上限及关闭 Job 和未处理异常的退出规则，宿主保留 Job 句柄负责回收。

| 范围 | 上限 |
| --- | --- |
| 每个 Luau VM 的堆 | **16 MiB**。 |
| 单次外部设备 worker | **3400 ms**，重核验、打开设备、模块初始化、批量或单次回调和 HID I/O 共用同一截止时刻。 |
| 单次离线 worker 评估 | **3400 ms**，解析包和夹具、资源预检、初始化模块及夹具用例共用。每个用例和固件检查的独立 VM 也受共同期限约束。 |
| 单次实际 Windows HID 查询或发送 | **650 ms** 或当前会话余量，取较小者。查询的清理、发送和等待回复共用这段时间。 |
| 宿主监督 | 设备调用每次派发 **4 秒**。离线调用含上传 **8 秒**。失败后最多额外等 **1 秒**确认进程退出，未确认时返回 `CleanupPending`。 |

宿主通过 Luau 中断和 API 边界检查截止时刻。超时产生 `TimedOut`，VM 内存超限产生 `ResponseTooLarge`。设备 IPC 请求及全部 IPC 回复正文各限 32 KiB，离线 IPC 上传正文另限 5 MiB。

## 离线和在线范围

`plugin check` 在 RGP0 离线 worker 预检清单和声明资源，再加载源码并检查模块导出。`plugin test` 用假 HID 按夹具顺序测试读回、预编码、写入和写后比较，也可验证固件检查与非法输入。测试结论限于夹具的报文和标准值。[测试与排错](Testing-and-Troubleshooting)

外部包实机操作先按 VID:PID 和完整 HID 集合规格查找 Rust 策略，再按所请求的设置分路。固定检查按对应的标准能力单独判断。每项操作的快照、兼容性查询、提交和读回沿用同一路径。

| 匹配情况 | 实机路径 |
| --- | --- |
| 唯一策略覆盖该设置的读取和写入 | `Verified`。宿主核对完整查询和设置报告，接受相符的零补齐，独立解码回复并检查固件兼容性。 |
| 唯一策略只覆盖读取 | 通过 `Verified` 读取，该设置的写入禁用。 |
| 唯一策略只覆盖写入，或多个策略匹配集合 | 拒绝该实机操作。 |
| 没有匹配策略，或唯一策略完全未覆盖该设置 | 经用户确认插件指纹和操作类别后走 `DirectHid`。专属设置当前走此路径。 |

两条路径分别授权。核验失败、授权缺失、固件不符、目标含混、超出预算或报文有误均禁止自动改走直通。宿主在实机 I/O 前复核授权及唯一物理绑定。外部 `Verified` 策略当前覆盖 PureAural `3302:4322` 的固件、音量和输出增益，后两项仅在固件 `0.5` 开放写入。[授权入口](Quickstart-First-Plugin)

### 实机结果与诊断

`DirectHid` 实机操作使用 RGP2 的 `scoped` v1 正文，包含信任路径和标准或专属设置键。设置读取与固定检查分别核权。宿主和 worker 核对版本、路径、设置键、授权及目标绑定。直通提交的 `Applied` 表示插件在同一句柄解码出的值和比较标记通过宿主核对。

如果输出报告可能已发送而设备状态无法确认，即使当时只在查询，也会返回 `Unconfirmed`。如果 worker 或 I/O 的回收尚未确认，则返回 `CleanupPending`。对应绑定失效，须在确认原 worker 退出后由用户显式读取并建立新绑定。宿主停止发送，禁止自动重发设置报告、Flash 或整笔提交，以及自动补偿写入。

实机诊断只显示 ADR 0007 允许的宿主结构化摘要，例如来源、阶段、操作、标准错误码、事件计数和截断状态。设备读数只供对应业务界面和 CLI 使用。摘要禁止携带原始报文、自由文本、VM 错误、调用栈、设备标识、绑定和授权记录。PureAural `0.5` 的单机试点核对了十段 PEQ、独立增益、只读预设编号及诊断摘要。[单机试点](Home#实机试点与待验)

## 源码参考

- [Luau 类型声明][types]、[运行时][runtime]、[适配器][adapter]、[沙箱回归测试][runtime-tests]
- [外部清单][manifest]、[标准值校验][schema]、[PEQ 与 DSP][settings]
- [Windows HID 会话][windows-hid]、[假 HID 传输][transport]、[设置控制][controls]
- [worker 协议与监督][host]、[离线 worker][offline]、[诊断预算实现][diagnostics]、[仓库示例][example]
- [策略选择][registry]、[已核验传输][verified-transport]、[社区直通传输][scoped-transport]、[Windows 直通 HID][windows-direct]、[实机 scoped 路由][scoped-control]、[PureAural 策略][pureaural-policy]
- [架构][architecture]、[ADR 0006 社区直通][direct-hid]、[ADR 0007 诊断数据边界][offline-diagnostics]

[types]: https://github.com/IZRINO/RigPanel/blob/main/docs/rigpanel.d.luau
[runtime]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/runtime.rs
[adapter]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/adapter.rs
[transport]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/transport.rs
[runtime-tests]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/tests/runtime.rs
[scoped-transport]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/direct.rs
[schema]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/schema.rs
[settings]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/settings.rs
[manifest]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/manifest.rs
[host]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-host/README.md
[windows-hid]: https://github.com/IZRINO/RigPanel/blob/main/crates/devices/src/windows/hid.rs
[windows-direct]: https://github.com/IZRINO/RigPanel/blob/main/crates/devices/src/windows/hid/direct.rs
[controls]: https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/controls.rs
[scoped-control]: https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/controls/scoped.rs
[registry]: https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/registry.rs
[verified-transport]: https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/external.rs
[pureaural-policy]: https://github.com/IZRINO/RigPanel/blob/main/plugins/nicehck-pureaural/src/shareable.rs
[offline]: https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/plugin_management/offline.rs
[diagnostics]: https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/diagnostics.rs
[example]: https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-demo.rgp.luau
[architecture]: https://github.com/IZRINO/RigPanel/blob/main/docs/architecture.md
[direct-hid]: https://github.com/IZRINO/RigPanel/blob/main/docs/adr/0006-scoped-direct-hid-for-luau-plugins.md
[offline-diagnostics]: https://github.com/IZRINO/RigPanel/blob/main/docs/adr/0007-offline-plugin-diagnostics.md
