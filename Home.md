# RigPanel 插件开发指南

外部 Luau 插件描述一款外设，并将设备协议映射到 RigPanel 的标准能力和插件专属设置。插件可以是单个 `.rgp.luau` 文件，也可以是含设备图和 EQ 预设的 `.rgp` 包。

## 插件在控制面做什么

| 层 | 职责 |
| --- | --- |
| 交互层 | 桌面和 CLI 展示设置、当前值和操作结果。 |
| 核心能力与状态引擎 | 验证设置值和授权，持有会话物理绑定，管理写前快照、写后读回和恢复。 |
| 插件宿主与协议适配 | 宿主监督短时运行的 worker。Luau 回调解析设备读数、预编码设置报文。 |
| 传输与系统抽象 | Windows PnP、Core Audio 和 HID 负责枚举与传输。设备操作限定在已验证的目标。 |

播放和采集直接走 Windows 音频路径，RigPanel 的四层控制面在这条路径之外。宿主用单进程 Windows Job Object 监督和回收 worker，Luau 沙箱限定可用接口、内存和执行时间。设备发现和导入只解析静态包数据。主动校验、离线测试和获授权的实机操作才启动脚本。

## 当前支持范围

| 状态 | 你可以做什么 |
| --- | --- |
| 当前支持 · 新型号开发 | 为任意新型号写插件。在桌面静态导入 `.rgp.luau` 或 `.rgp`，也可让 CLI 发现放入插件目录的外部包。用桌面或 CLI 的 `RGP0` worker 校验模块、运行离线 HID 夹具。 |
| 当前支持 · 包内资源 | 在 `.rgp` 中声明静态 PNG 或 WebP 设备图和 PEQ 预设。`plugin check` 完整解码声明的静图并预检预设。预设可在设备页预览，应用到设备须通过实机策略和操作授权。 |
| 当前支持 · 离线诊断 | 用 `rigpanel.log` 输出分级日志，在离线夹具里查看假 HID Trace，并在 VM 提供位置时定位 Luau 行号和调用栈。 |
| 当前支持 · 保存后重跑 | 用 `plugin watch` 在保存插件或夹具后自动重跑。桌面可复用本次会话的夹具一键重跑，在「调试输出」抽屉查看结果。 |
| 当前支持 · HID 集合枚举 | 用 `hid list [--toml]` 只读查看 Windows HID 集合元数据，证据完整时可生成清单片段。 |
| 当前支持 · 已核验协议（`Verified`） | 外部插件按设置使用内置策略，宿主逐字节核对查询和写入，并独立解码回复。目前覆盖 NICEHCK PureAural 的固件版本、设备音量和输出增益。音量和输出增益写入须核实固件为 `0.5`。 |
| 3A · 社区直通（`DirectHid`） | 对内置策略未覆盖的设置，可在用户明确授权后，以外部 Luau 插件访问唯一绑定的 HID 集合。宿主检查报告 ID、帧长、调用预算和解码后的值。 |
| 3B · 清单 v3 插件专属设置 | 清单可单独声明专属设置，也可与标准能力混合声明。设备设置页按分组呈现开关、整数和档位。实机访问使用独立的社区直通授权。 |
| 4A · 静态 HTTPS 插件源 | 可在桌面浏览官方源、镜像和第三方源，显式选择版本，校验后导入并单独授权。官方源已首发 `example.pureaural-peq-direct 1.0.0`，包内附合成预设。安装后的插件从本机离线运行。 |

## 实机试点与待验

2026-12-06，PureAural 固件 `0.5` 单机试点通过。3A 验证了外部十段 PEQ 和独立 DAC 全局增益的提交、完整读回、同值跳过、断电保留和原值恢复。3B 验证了桌面自动读取的只读 PEQ 预设编号与同一连接代次的独立内置读回一致，用新指纹的包替换同 ID 已安装包后须重新授权。基础播放和采集分别确认在 RigPanel 完整退出前后连续。

实机仍待验收的项目包括此前未内置支持的新外设免编译接入、同型号双机隔离、休眠唤醒隔离和可写的插件专属设置。4B 的 PureAural 迁移须先完成 3A、3B 实物验收，并取得厂商预设再分发依据。实机录制 `--record-fixture` 留待单独评审，涉及授权、协议证据和脱敏规则。

## 从哪里开始

- 创建单文件插件并跑通第一条模拟查询。[10 分钟写出第一个 RigPanel 插件](Quickstart-First-Plugin)
- 查清单字段、添加设备图和预设、生成 `.rgp`。[插件清单与打包](Manifest-and-Packaging)
- 实现回调，核对 HID 帧和沙箱预算。[Luau API 与沙箱](Luau-API-and-Sandbox)
- 编写写入和异常回归夹具，核对指纹和诊断错误。[测试与故障排查](Testing-and-Troubleshooting)

## 源码参考

- [控制面与 worker](https://github.com/IZRINO/RigPanel/blob/main/docs/architecture.md) · [Luau 沙箱](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/runtime.rs)
- [插件调试设计](https://github.com/IZRINO/RigPanel/blob/main/docs/plugin-debugging-design.md) · [验收指南](https://github.com/IZRINO/RigPanel/blob/main/docs/testing.md)
- [外部实机策略](https://github.com/IZRINO/RigPanel/blob/main/plugins/nicehck-pureaural/src/shareable.rs) · [插件管理与里程碑](https://github.com/IZRINO/RigPanel/blob/main/docs/plugin-management-design.md)
- [ADR 0006 社区直通](https://github.com/IZRINO/RigPanel/blob/main/docs/adr/0006-scoped-direct-hid-for-luau-plugins.md) · [ADR 0005 插件专属控件](https://github.com/IZRINO/RigPanel/blob/main/docs/adr/0005-plugin-specific-device-settings.md)
- [PureAural 实机记录](https://github.com/IZRINO/RigPanel/blob/main/docs/pureaural-development.md) · [官方插件源仓库](https://github.com/IZRINO/RigPanel-Plugins)
