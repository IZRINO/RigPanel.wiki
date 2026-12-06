# 测试与故障排查

在 Windows 11 x64 上用 `plugin check` 检查最终分发包，再用 `plugin test` 验证标准能力、插件专属设置和合成 HID 报文。两条命令通过离线 RGP0 worker 直接读取指定包，在设备离线、包尚未导入或授权时也能运行。[第一个夹具](Quickstart-First-Plugin#编写夹具)

## CLI 命令与授权

安装版可在安装目录中用 PowerShell 执行 `.\rigpanel-cli.exe`。从仓库根目录开发时可改用前缀 `cargo run --locked -p rigpanel-cli --`。把下表参数接到任一前缀之后，带空格的路径加引号。无参数、`--help` 或 `-h` 显示用法。

| 参数 | 用途与前置条件 |
| --- | --- |
| `plugin check <包路径> [--log-level <级别>]` | 校验 `.rgp.luau` 或 `.rgp` 的格式与清单，预检已声明的资源，再检查 Luau 模块。通过时输出 `plugin_id`、`content_sha256`、声明能力和专属设置。 |
| `plugin test <包路径> --fixture <JSON 路径> [--trace] [--log-level <级别>]` | 在假 HID 会话运行用例，逐项输出通过或失败，可另外开启离线报文时间轴。 |
| `plugin watch <包路径> [--fixture <JSON 路径>] [--no-trace] [--log-level <级别>]` | 在 Windows 上监听所选文件，保存后重跑离线校验及可选的夹具测试。 |
| `hid list [--toml]` | 只读枚举 Windows HID 顶级集合的元数据。`--toml` 仅为证据完整的集合输出清单候选片段。[枚举和复制条件](Manifest-and-Packaging#只读枚举-hid-集合) |
| `scan` | 枚举 Windows 设备并列出静态校验通过的本地插件及在线、授权状态。外部条目还显示 `content_sha256`、声明能力及是否支持设备检查（`inspect`），设备离线时仍可列出。 |
| `install <插件 ID>` | 为随附插件授予设备检查权限。首次启用需要连接匹配设备。 |
| `install <插件 ID> --sha256 <内容指纹>` | 为当前用户的指定外部包授予 `inspect`。使用从 `scan` 核对过的 `content_sha256`，即 64 个小写十六进制字符。首次启用需要宿主支持该包至少一项实机操作，且有匹配设备在线。 |
| `inspect <插件 ID>` | 使用有效的 `inspect` 授权运行设备检查。外部插件需支持通过设备检查读取固件，并能绑定唯一的已核验 HID 目标。 |
| `grant-read <插件 ID>` | 为已启用且支持设置读取的当前版本单独授予 `read`。授予阶段只处理权限，实际绑定在读取时发生。 |
| `settings <插件 ID>` | 使用 `read` 权限读取当前设备上宿主支持的设置。CLI 逐项输出，部分读取失败时返回非零退出码。 |
| `grant-direct <插件 ID> --sha256 <指纹> --allow <类别>` | 为指定外部包预览并交互确认社区直通权限。在真实交互终端输入 `DIRECT` 后按回车。 |
| `inspect <插件 ID> --direct-hid --sha256 <指纹>` | 使用该版本的 `DirectHid/inspect` 权限运行固件检查。 |
| `settings <插件 ID> --direct-hid --sha256 <指纹>` | 使用该版本的 `DirectHid/read` 权限读取走直通路径的标准能力和专属设置。 |
| `remove <插件 ID>` | 撤销检查和设置权限，设备离线时也可执行。接受随附插件、可识别的外部包或有授权记录的外部 ID。 |
| `plugin source describe <包>` | 输出制品的静态声明、字节长度、原始 SHA-256 与 `content_sha256`。 |
| `plugin source verify-index <index.json> <索引 HTTPS URL> [--official \| --verify-key <key_id> <公钥十六进制>]` | 按指定 URL 校验本地索引。省略验签参数时只校验格式和条目，`--official` 使用宿主内置公钥，`--verify-key` 使用指定公钥。 |
| `plugin source sign <payload.json> <索引 HTTPS URL> <key_id> <PKCS#8 DER 私钥路径>` | 用本地 Ed25519 私钥签名并输出索引。正式发布还须核对线上制品。 |
| `plugin source verify-snapshot [快照目录]` | 使用宿主内置公钥校验索引和随附制品。省略目录时检查可执行文件旁的 `plugin-snapshot/`。 |

存放包（stage）用桌面「插件管理」导入，或把普通 `.rgp.luau` / `.rgp` 文件放入 `%LOCALAPPDATA%\RigPanel\plugins\`，再运行 `scan`。已核验路径用 `install` 与 `grant-read` 授权。外部条目的「已安装」表示当前版本已获 `Verified/inspect` 设备检查授权。要删除包文件，可使用桌面「插件管理」的删除操作，该操作先撤销授权再删文件。桌面的撤销设置权限操作仅涉及 `read`、`adjust` 和 `onboard`。真实写入从桌面确认对应权限后发起。

`grant-direct --allow` 接受逗号分隔的 `inspect`、`read`、`adjust`、`onboard`，调节或板载保存必须同时选 `read`。授权前核对插件 ID、完整指纹、目标集合和操作范围。直通查询会发出输出报告，即使读取也可能改变设备状态。取得 `read` 且目标可唯一绑定时，进入设备设置页会自动读取。[Luau API 与沙箱](Luau-API-and-Sandbox)

更改一行注释、换行或重新打包造成字节变化时，重新检查、扫描并核对新指纹，再授予需要的权限。外部包命令的 `--sha256` 接收由 `check` 或 `scan` 输出的 `content_sha256`，这个指纹覆盖清单、脚本、资源及分发包原始字节。[清单与打包](Manifest-and-Packaging)

`hid list --toml` 将候选片段写到 stdout，未生成片段的原因和枚举诊断走 stderr。枚举完成即退出 `0`，包括未发现集合或没有候选片段。参数无效、枚举失败或平台不受支持时退出 `1`。

## 日志与 HID Trace

在仓库根目录用 PureAural v3 示例包和 v2 夹具运行下列命令，可把日志采集阈值设为 `debug`，并为夹具测试开启 HID Trace。

```powershell
cargo run --locked -p rigpanel-cli -- plugin check plugins/examples/pureaural-peq-direct.rgp --log-level debug
cargo run --locked -p rigpanel-cli -- plugin test plugins/examples/pureaural-peq-direct.rgp --fixture plugins/examples/pureaural-peq-direct.fixture.json --trace --log-level debug
```

`check` 和 `test` 默认采集 `info` 及以上的 `rigpanel.log` 消息。用 `--log-level` 设置最低采集级别，取值为 `trace`、`debug`、`info`、`warn`、`error`。`--log-level trace` 采集全部日志等级，`test --trace` 独立开启假 HID 时间轴。[Luau 日志 API](Luau-API-and-Sandbox#离线日志)

校验摘要与逐项测试结果走 stdout，失败用例保留阶段和错误码。失败提示与诊断走 stderr，包括日志、可用的 Luau 源码行和调用栈，以及按需开启的 HID Trace。时间轴显示查询、发送、候选输入的匹配结果和首个报文差异，报告 ID 在偏移 `0`。达到诊断预算上限时会标记为截断。校验成功或全部用例通过时退出 `0`，失败或参数错误时退出 `1`。

按 ADR 0007，离线诊断中的自由文本和报文字节仅供本地排查。公开故障报告使用最小合成夹具和已核对的型号级信息。

## 保存后自动重跑

```powershell
cargo run --locked -p rigpanel-cli -- plugin watch plugins/examples/pureaural-demo.rgp.luau --fixture plugins/examples/pureaural-demo.fixture.json
```

`watch` 启动即运行一轮。只提供包路径时，每轮仅运行 `check`。指定 `--fixture` 时同时监听包和夹具，每轮冻结两份文件的字节，`check` 通过后用同一份包运行 `test`。运行中的文件变更合并到下一轮。直接保存、原子替换、移除和重建后，默认在最后一次目标文件变更 300 ms 后重跑。单轮读取、校验或测试失败后继续监听。

`watch` 默认从 `debug` 采集日志。带夹具时默认开启 HID Trace，可用 `--no-trace` 关闭。输出沿用 `check` 和 `test` 的约定。按 Ctrl+C 停止调度并回收本轮 worker，回收成功时退出 `0`。监听发生终止性错误或回收待确认时退出 `1`。

## 桌面调试输出

在「插件管理」展开「调试输出」抽屉，查看本次桌面会话中最近一次主动发起的插件操作。离线校验、测试和组合重跑可显示日志及可用的 Luau 源码行和调用栈，离线测试还会采集假 HID Trace。离开管理页后记录仍保留，后台刷新和托盘轮询不会覆盖它。点击「清空」可移除记录。

离线操作默认采集 `debug` 及以上日志，抽屉的「显示级别」默认是 `info`。切到 `debug` 可立即查看本轮已采集的 `debug` 日志。要看 `trace`，先切到 `trace` 再发起一次离线操作。若本轮按 `debug` 采集，抽屉会提示重跑后才能查看更低级别的日志。组合重跑的校验和测试使用同一采集级别。[桌面离线测试步骤](Quickstart-First-Plugin#在桌面导入和测试)

「复制摘要」只复制来源、阶段、操作、错误码、事件计数和截断状态。离线记录有详情时，可选择「复制离线原文」，确认敏感数据提示后复制本轮已采集的日志、VM 错误详情和假 HID Trace。原文已裁剪并转义，仍需检查内容后再分享。实机检查、读取和提交只显示并可复制宿主生成的白名单摘要。

## 夹具格式

夹具是最大 512 KiB 的普通 UTF-8 JSON 文件。顶层、用例、报文交换及 PEQ 结构都按各自字段校验，多余字段会报错。每个清单能力和专属设置各写一个用例。未声明或重复的目标、错误版本会使整个夹具无效，缺失项会逐项报「夹具，`InvalidDescriptor`」。运行和汇报先列标准能力，再列专属设置，各自按清单顺序。

| JSON 字段 | 类型与规则 |
| --- | --- |
| `version` | 必填整数。v1 夹具继续适用于标准能力。v2 通过模拟直通传输测试标准能力和专属设置。 |
| `cases` | 必填数组，覆盖清单全部标准能力和专属设置。 |
| `cases[].capability` | v1 必填，取清单能力 ID，例如 `"device.firmware_version"`。 |
| `cases[].target` | v2 必填，二选一。标准能力用 `{"standard":"audio.eq.peq"}`，专属设置用 `{"custom":"peq_preset_index"}`，其中 `custom` 取清单里的局部 ID。 |
| `cases[].before` | 必填，表示首次读取的期望值。 |
| `cases[].write` | 可写项必须提供不同于 `before` 的目标值。只读项省略此字段或使用 `null`。 |
| `cases[].reject` | 期望被值域或预编码检查以 `ConstraintViolation` 或 `UnsafeWrite` 拒绝的值数组，省略时为 `[]`。v2 可写项至少有一个拒绝用例，其中可写专属项至少有一个值违反清单约束。 |
| `cases[].exchanges` | 必填的有序交换数组。纯计算读取可用 `[]`。 |
| `cases[].inspect_exchanges` | 仅用于固件能力的可选交换数组。省略或填 `null` 时复制 `exchanges`，显式 `[]` 则使用空序列。 |
| `exchanges[].query` | `{"query":{"request":"4b01","replies":["4b0100"]}}` 表示一次查询和按顺序投递的候选输入。`request` 与 `replies` 必填。 |
| `exchanges[].send` | v1 用 `{"send":{"request":"4b0201"}}`。v2 可加节拍，例如 `{"send":{"request":"4b0201","after_ms":20}}`。`after_ms` 省略时为 `0`，须与预检计划一致，范围 0–50 ms，每次提交累计至多 500 ms。`inspect` 阶段只安排查询。 |
| `exchanges[].clean_input_timeout` | v2 用 `{"clean_input_timeout":{"request":"4b01"}}` 模拟输出已完成、输入等待超时且读操作已回收。若插件在 `hid.try_query` 返回 `nil` 后补询，按顺序为同一个 `request` 写下一条查询交换。 |

`before`、`write` 和 `reject` 中的每个值均使用单键类型标签，Luau 回调使用对应的原生值。`integer` 服从清单的最小值、最大值和步进，标准能力还受宿主规定的值域约束。`choice` 必须匹配清单中的选项。专属设置只用 `bool`、`integer`、`choice`。[Luau API 与沙箱](Luau-API-and-Sandbox)

| 标签 | 局部示例或子字段 |
| --- | --- |
| `bool` | `{"bool":false}`，例如设备静音。 |
| `integer` | `{"integer":20}`，JSON 有符号整数，例如设备音量。 |
| `choice` | `{"choice":"low"}`，例如输出增益。 |
| `firmware_version` | `{"firmware_version":"0.10"}`，保留原始数字字段，最多 32 字节。使用 ASCII 数字，多个字段以点连接，每段至少一位。 |
| `peq` | 对象包含 `preamp_db`（−12 至 8 的整数 dB）及 `bands`（恰好十项）。每段包含 `frequency_hz`（20–20,000）、`gain_cdb`（−1200 至 1200，百分之一 dB）、`q_centi`（20–1200，Q 值的百分之一）。 |
| `record` | 对象内每个字段仍带类型标签。例如 `power.battery` 用 `{"record":{"percent":{"integer":70},"charging":{"bool":false}}}`，整数百分比为 0–100，记录键须唯一。 |
| `list` | `{"list":[{"integer":1}]}` 可解析为标准 `Value`，在当前外部能力的夹具中可作为错类型的 `reject`。 |

`request` 与 `replies` 的每项均为成对十六进制数字，接受大小写，省略 `0x` 和空格。输出从 `output_report_id` 开始，长度为 1 至 `output_bytes` 字节。夹具精确匹配脚本递交的字节，Windows 补零发生在真机传输层。有效输入从 `input_report_id` 开始，长度恰为 `input_bytes`。一次查询选取第一个被匹配函数接受的回复，该交换内的其余候选随本次查询丢弃。

## 用例顺序和故障复现

每个目标初始化自己的 Luau 模块和假 HID 会话。成功读取要完全匹配 `before`。随后依次检查 `reject`，其中符合值域的可写值还会进入预编码。可写用例检查原值可编码，并预检目标值的写入计划。插件导出 `check_write_support(hid)` 时，在预检阶段核验固件兼容性，成功后在本会话内复用检查结果。此回调要求清单声明 `device.firmware_version` 可读，相关查询放在该可写用例的 `exchanges` 中。

准备后的写入只发送目标值。`encode` 需生成 1–32 帧，写回调发送的帧须与预编码结果按序相同，每帧恰好一次。写入后再次读取同一设置，读回值须等于 `write`，比较标记也须与首次读取一致。最后检查预期交换已全部消费且没有发生未预期的 I/O。原值的预编码是可写性检查，夹具的成功路径到写后读回结束。

固件用例先运行 `read`，再用独立的 Luau VM 和假 HID 序列运行 `inspect`。插件省略 `inspect` 导出时，宿主改用 `read`。`inspect` 必须返回 `before` 中的固件版本，并完成该会话的全部预期报文交换。v1 示例覆盖固件、音量和增益，v2 示例覆盖固件、整条 PEQ 的提交与读回，以及只读的专属预设编号。[仓库示例夹具](#源码参考)

| 场景 | 写法和期望 |
| --- | --- |
| 查询超时 | 使用 `replies: []`，或只提供错误报告 ID、匹配函数判为 `false` 的候选。假传输立即产生 `TimedOut`。在发送后的查询使用空回复可复现「读回，`TimedOut`」。 |
| 干净输入超时与补询 | v2 使用 `clean_input_timeout`，让 `hid.try_query` 在允许的条件下返回 `nil`。补询仍按交换顺序、阶段和预算核对。 |
| 回复格式错误 | 给出报告 ID 正确但长度错误的候选，期望 `InvalidResponse`。匹配函数返回非布尔值也会得到 `InvalidResponse`。 |
| 顺序、类型或字节错 | 改动预期 `request`、交换类型或顺序，期望当前操作失败。若所有回调成功但还剩交换，失败阶段是「报文交换」，`inspect` 会话的剩余交换归入「固件检查」。 |
| 读回错误 | 返回合法但与 `before` 或 `write` 不同的值，或在写后返回不同的比较标记，期望 `ReadbackMismatch`。 |
| 沙箱资源耗尽 | 用独立测试包里的超时回调或超过堆限制的分配，验证 `TimedOut` 或 `ResponseTooLarge`，并核对失败阶段。 |

`reject` 仅断言值域和预编码边界。其他故障用独立夹具或专用测试包，在外部断言 CLI 非零退出、失败项、阶段和错误码。所有用例连同 `inspect` 共用 worker 内 3400 ms 截止时间，单次 Luau VM 堆上限为 16 MiB，宿主另有 8 秒离线监督预算。某个用例耗尽共享期限后，后续用例也可能超时。

假 HID 使用固定绑定，按夹具核对发送的字节和节拍。拔插、休眠唤醒、多机归属、Windows HID I/O、授权与音频连续性需要宿主集成测试或独立实机验收。2026-12-06 的 PureAural `0.5` 单机试点核对了已核验路径的固件、音量及输出增益，以及社区直通的十段 PEQ、独立增益断电保留与恢复、专属预设编号只读。退出 RigPanel 前后分别确认了基础播放和采集连续。未内置支持的新实物、同型号双机隔离、休眠唤醒和可写专属设置仍待验收。[PureAural 实测记录](#源码参考)

## 按错误排查

`plugin test` 的单项失败会显示阶段和 `CapabilityError`，例如「读取，`TimedOut`」。「夹具」「模块」先查输入或模块初始化。「读取」「固件检查」对照各自会话的首读值和剩余交换。「边界校验」「预编码」检查约束、原值、目标值、帧和兼容性查询。「写入」「读回」「报文交换」从第一次偏离的发送或查询找起。整包错误由管理层输出，`inspect` 和 `settings` 的实机错误通常由呈现层翻译为中文。

### 包加载 `LoadError`

包加载在执行 Luau 前完成。`scan` 只列出注册成功的包，查看被拒绝条目及原因请打开桌面「插件管理」。

| 错误 | 排查 |
| --- | --- |
| `Io` / `UnsupportedFormat` / `UnsafeFile` | 检查路径、读取权限和小写扩展名。使用普通文件与目录，避开链接、目录联接和 Windows 重解析点。 |
| `PackageTooLarge` | 核对包原始字节和 ZIP 解压总量各至多 4 MiB，清单至多 64 KiB，ZIP 至多 128 条目。插件目录另有 64 个候选包及 32 MiB 的解码内容预算。 |
| `MissingManifest` / `MissingSource` | 检查单文件首行 `--[[rigpanel` 和单独的 `]]` 行，或 ZIP 根目录的 `manifest.toml` 与 `plugin.luau`。 |
| `InvalidManifest` / `InvalidSource` | 校验 UTF-8、TOML、清单版本和能力声明。脚本语法或导出失败见模块检查。 |
| `InvalidZip` / `UnsafeEntry` / `DuplicateEntry` | 使用无加密的单卷 ZIP32 和 Store 或 Deflate。核对条目清单、路径和重复名称，确认本地与中央头引用同一条目。 |
| `InvalidResourcePath` / `MissingResource` | 确认在 `.rgp` 中声明资源，路径符合对应目录和扩展名，并与包内条目的大小写一致。 |
| `DuplicatePluginId` / `ReservedPluginId` | 同 ID 多份会一起被拒绝。用桌面导入确认替换或只保留一个活动包，自建 ID 应与随附插件区分。 |

完整的打包规则和资源字段见清单页。[清单与打包](Manifest-and-Packaging)

### 资源 `ResourceError`

`plugin check` 在初始化 Luau 前对显式声明的 `device_image` 和 `eq_presets` 做预检。资源不合格时 CLI 退出 `1`，可按 stderr 文案定位。设备页加载图片失败时，卡片回退到内置图（如有）或设备类别线稿。预设库错误报告为 `InvalidPreset`。[包内资源规则](Manifest-and-Packaging#设备图和预设库)

| 预检错误 | CLI 提示与排查 |
| --- | --- |
| `InvalidImage` | 「包内设备图的格式、静态帧或尺寸不符合要求」。使用静态 PNG 或 WebP，单边至多 2048 像素，总计至多 2,097,152 像素。 |
| `ImageDecode` | 「无法在规定的内存上限内完整解码包内设备图」。重新导出图片，检查像素流是否损坏。完整解码后的 RGBA8 像素数据至多 8 MiB。 |
| `EqPresets` | 「包内均衡器预设不符合要求」，括号里给出具体原因，参照下表检查。 |
| `TimedOut` | 资源预检用完 worker 的共享时间预算时，CLI 沿用「Luau 模块检查失败（TimedOut）」提示。可用更小的图片或预设库复查。 |

预设库依次校验文件大小、结构和版本、预设数量、PEQ 能力、采样率、文字及曲线。

| 错误 | 排查 |
| --- | --- |
| `PresetFileTooLarge` / `InvalidPresetFile` / `InvalidPresetCount` | 使用至多 128 KiB 的版本 `1` JSON、正确字段和 1–64 套预设。 |
| `UnsupportedPeq` / `SampleRateMismatch` | 声明 `audio.eq.peq`，库的 `sample_rate_hz` 与清单 `eq_sample_rate_hz` 一致。 |
| `InvalidPresetText` / `DuplicatePresetName` | 名称须非空，最多 48 字符，说明最多 240 字符。去除首尾空白和控制字符，按小写比较时每个名称须唯一。 |
| `InvalidCurve` | 检查十段、总增益和每段值域，并确认每段 `2 × frequency_hz < sample_rate_hz`。 |

### 管理层 `ManagementError`

| 错误 | 排查 |
| --- | --- |
| `ReadFixture` / `FixtureTooLarge` / `Fixture` | 核对普通文件路径和 512 KiB 上限，再查 JSON、版本、字段、十六进制格式及用例目标。 |
| `Package(LoadError)` / `Module(CapabilityError)` | 分别定位到包加载与 Luau 模块。模块阶段先查脚本语法、顶层代码和导出。v1/v2 清单要求 `read` 和 `encode`，v3 只读包可省略 `encode`。 |
| `OfflineResponse` / `Operation(CapabilityError)` | 检查使用项目支持的 Windows CLI 和同一安装版本的 worker。按内部错误码区分回包格式、超时、目标和运行故障。 |
| `LocalData` / `PluginDirectory` / `SavePackage` / `Grant` | 检查 `LOCALAPPDATA` 指向可访问的绝对路径，检查插件目录、授权和锁目录的预期文件类型及当前用户的读写权限。 |
| `Busy` / `Changed` | 等待当前操作完成并刷新。重新选择包并核对指纹后再导入、删除或授权。 |
| `DeletePackage` / `DeletePackageAfterRevocation` | 确认可删除的目标和文件占用情况。出现后一项时权限已经撤销，刷新桌面列表确认包文件状态。 |
| `InvalidTemplate` / `SaveTemplate` | 创建桌面模板时核对设备名、VID/PID，并检查模板和类型声明的保存路径。 |

管理层会把包错误、模块错误和 worker 失败显示为不同消息。`Operation` 中的 `TargetInvalid`、`TargetAmbiguous`、`UnsupportedCapability`、`TimedOut` 有专用中文提示。

### 能力与 worker `CapabilityError`

| 错误 | 排查 |
| --- | --- |
| `InvalidDescriptor` / `ConstraintViolation` | 核对声明类型、值域、步进、枚举和夹具覆盖，按失败阶段检查预期值、Luau 模块的返回结构或预编码输入。 |
| `InvalidResponse` / `ResponseTooLarge` / `ReadbackMismatch` | 检查报告 ID、长度、回调返回结构、VM 内存和输出边界，逐项比对预期回包、标准设置值与比较标记。 |
| `PermissionDenied` / `GrantUnavailable` | 检查包与 `content_sha256` 是否仍匹配、检查和读写权限是否齐备，以及授权目录和锁是否可读写。 |
| `UnsupportedOperation` / `UnsupportedCapability` / `UnsupportedFirmware` | 核对清单操作与宿主支持。固件只读时停止写入，先读回确认。 |
| `TargetInvalid` / `TargetAmbiguous` / `EnumerationFailed` | 重新枚举并确认只连接一台目标设备，核对 HID 集合与连接状态，再建立新会话。 |
| `UnsafeWrite` / `ExternalChange` | 核对帧、比较标记和最新读取值。遇状态变化时重新读取后再决定是否提交。 |
| `Busy` / `CleanupPending` / `TimedOut` / `Unconfirmed` | 查清当前操作和 worker 状态。若发生在实机提交中，待原 worker 退出后先发起新的只读核查，再决定是否写入。 |
| `WorkerFailed` / `WorkerIo` / `WorkerExited` / `UnsupportedPlatform` | 使用受支持的 Windows 环境，检查运行版本和失败阶段。必要时用最小合成夹具复现 worker 问题。 |
| `SettingsStorage` / `InvalidPreset` / `DuplicatePreset` / `PresetNotFound` / `PresetSource` | 核对预设来源、本地目录权限、名称和曲线。插件包内预设优先对照上节的结构规则。 |

实机写入遇超时、读回不符或 worker 退出时，设备可能已经应用设置。先确保原操作结束，再用新的会话读取状态并由操作者决定下一步。

## 离线发布检查

- 用预备发布的确切文件跑 `plugin check` 与 `plugin test`，记录插件版本、`content_sha256`、各项用例结果。覆盖每个已声明项的读取，对可写项验证写入、读回和拒绝路径，并检查适用的错报文和超时。修改包后以新产物重跑。
- 在隔离的 `LOCALAPPDATA` 中验证导入、`scan` 和同 ID 替换。带图片或预设的包用桌面确认实际渲染、曲线预览与权限状态。核对授权、撤销和版本变化后的重新授权。
- 发布说明列出已核对的型号、连接模式、型号级 VID/PID、固件、Windows 构建、测试步骤和结果。标明实机待验证项。计划交付实机操作时，另行验证目标归属、读取、授权写回与恢复，并分别验收基础播放、采集和退出 RigPanel 后的连续性。保持独立测试环境的系统驱动、服务和默认音频路由，实机写入仅针对已核验、已授权的专用目标。
- 公开夹具使用合成报文和数据。公开材料仅保留型号级证据，删去设备实例路径与实例串、序列号、端点 GUID、连接代次、录音、设备日志、账户路径、凭据及未获准公开的厂商数据。提交故障报告时优先附最小合成复现、命令、版本、失败阶段和错误码。
- 发布到自建静态 HTTPS 插件源，或向官方 `RigPanel-Plugins` 提交时，按源仓发布指南准备清单、夹具和制品。`index.json` 中如有 `evidence_url`，须使用严格的 HTTPS URL，地址中不能带凭据或 `#` 片段。[源仓发布指南](https://github.com/IZRINO/RigPanel/blob/main/docs/plugin-source-publishing.md)

## 源码参考

- [CLI 参数和命令分发](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/main.rs) · [离线命令和结果输出](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/plugin.rs) · [保存后重跑](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/plugin/watch.rs) · [HID 集合枚举命令](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/hid.rs) · [CLI 故障测试](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/tests/plugin.rs)
- [社区直通授权命令](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/direct.rs) · [离线插件源命令](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/plugin/source.rs) · [直通试点 CLI 测试](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/tests/direct_hid.rs)
- [夹具解析、执行与失败阶段](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/plugin_management/offline.rs) · [模拟 HID 的报文匹配](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/transport.rs)
- [v1 示例夹具](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-demo.fixture.json) · [v2 示例夹具](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-peq-direct.fixture.json) · [桌面调试输出的会话状态](https://github.com/IZRINO/RigPanel/blob/main/crates/desktop/src/panel/debug_output.rs) · [桌面调试抽屉与复制操作](https://github.com/IZRINO/RigPanel/blob/main/crates/desktop/src/panel/debug_output/view.rs)
- [标准值、约束和能力错误](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/schema.rs) · [能力清单校验](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/manifest.rs)
- [Luau 回调和报告边界](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/runtime.rs) · [适配器读写与设备检查](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/adapter.rs) · [Luau 执行限额](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/lib.rs)
- [设备发现、授权和 worker 错误](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/lib.rs) · [设置读取权限](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/controls.rs) · [外部插件的授权和实机策略](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/external.rs)
- [包加载、指纹和资源路径](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/loader.rs) · [插件管理和错误映射](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/plugin_management.rs)
- [图像预检和预设校验](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/resources.rs) · [资源错误映射](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/package_resources.rs) · [桌面图像回退](https://github.com/IZRINO/RigPanel/blob/main/crates/desktop/src/panel/illustrations.rs) · [实机错误文案](https://github.com/IZRINO/RigPanel/blob/main/crates/presentation/src/lib.rs)
- [项目测试指南](https://github.com/IZRINO/RigPanel/blob/main/docs/testing.md) · [插件开发与设备证据](https://github.com/IZRINO/RigPanel/blob/main/docs/plugin-development.md) · [PureAural 实测记录](https://github.com/IZRINO/RigPanel/blob/main/docs/pureaural-development.md) · [实机写入架构](https://github.com/IZRINO/RigPanel/blob/main/docs/architecture.md) · [ADR 0007 诊断数据边界](https://github.com/IZRINO/RigPanel/blob/main/docs/adr/0007-offline-plugin-diagnostics.md)
