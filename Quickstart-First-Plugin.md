# 10 分钟写出第一个 RigPanel 插件

这个例子用合成 VID/PID 和 HID 报文模拟固件版本 `0.1`，全程无需连接真实设备。使用 Windows 11 x64 上带「插件管理」的 RigPanel 桌面版，或在 RigPanel 源码仓库根目录用 Cargo 调用 CLI。

## 为真实设备查清单字段

为实机开发时，可用 `rigpanel-cli hid list --toml` 只读枚举 Windows HID 集合。通过 Cargo 调用时，在仓库根目录执行下列命令。

```powershell
cargo run --locked -p rigpanel-cli -- hid list --toml
```

证据完整的集合会输出一组 `[match]` 和 `[hid]` 候选字段。查看 VID/PID、接口、UsagePage/Usage、报告长度和报告 ID，核实目标后再填入插件清单。字段不足时可用 `hid list` 查看元数据和原因。下面的模拟示例仍使用合成字段。[只读枚举 HID 集合](Manifest-and-Packaging#只读枚举-hid-集合)

## 路径 A · 用桌面模板开始（推荐）

1. 在「我的设备」点「插件」进入「插件管理」，再点「新建模板」。设备名称填 `RigPanel Wiki Demo`，VID 填 `FFFF`，PID 填 `0001`，选择设备品类和供电方式后点「生成模板」。在表单里，VID 和 PID 各填四位十六进制字符，数值不能为零。
2. 点「打开目录」。生成的 `local.usb-ffff-0001.rgp.luau`（重名时带数字后缀）和 `rigpanel.d.luau` 在插件目录 `%LOCALAPPDATA%\RigPanel\plugins\`。模板已进入外部插件列表，可以通过模块校验。回调和 HID 字段还需填写。
3. 用 VS Code 打开该文件夹，安装 **Luau Language Server**（扩展 ID `JohnnyMorganz.luau-lsp`）。将以下配置合入工作区的 `.vscode/settings.json`，`rigpanel.d.luau` 路径以打开的文件夹为准。重新打开 `.rgp.luau`，输入 `rigpanel.` 查看补全。

```json
{
  "luau-lsp.platform.type": "standard",
  "luau-lsp.types.definitionFiles": {
    "rigpanel": "rigpanel.d.luau"
  }
}
```

4. 把模板的 `[hid]` 表及 `]]` 之后的脚本换成下面对应的两段。保留生成的 `plugin_id`、`schema_version = 2`、`version` 及已有的固件能力声明。保存后返回「我的设备」，重新进入「插件管理」以读取修改后的包。

## 路径 B · 手写一个单文件插件

把以下内容保存为 `demo.rgp.luau`。用 UTF-8 无 BOM，第一行直接写 `--[[rigpanel`。这里用清单 v1，打包页会把它升级到 v2。`read` 发起一次模拟的固件查询。设备检查（`inspect`）默认复用 `read`。清单 v1 和 v2 要求只读插件也导出 `encode`，这里返回 `unsupported_operation`。[回调契约](Luau-API-and-Sandbox)

```luau
--[[rigpanel
schema_version = 1
grant_version = 1
plugin_id = "example.wiki-demo"
device = "RigPanel Wiki Demo"
short_name = "Wiki Demo"
category = "dac_amp"
power_source = "wired_only"
capabilities = [
    { id = "device.firmware_version", type = "firmware_version", access = "read", readback = "exact" },
]

[match]
vid = 0xffff
pid = 0x0001
connection = "usb"

[hid]
interface = 0
usage_page = 0xff00
usage = 1
input_bytes = 4
output_bytes = 4
input_report_id = 1
output_report_id = 1
]]
--!strict

local function read(hid: HidHandle, capability: string): (RigPanelValue, RigPanelReadContext?)
    if capability ~= "device.firmware_version" then
        return rigpanel.err("unsupported_capability")
    end
    rigpanel.log("debug", "Query firmware version")
    local request = buffer.fromstring(string.char(0x01, 0x10))
    local reply = hid.query(request, function(report)
        return buffer.readu8(report, 1) == 0x10
    end)
    return string.format("%d.%d", buffer.readu8(reply, 2), buffer.readu8(reply, 3)), nil
end

local plugin: RigPanelPlugin = {
    read = read,
    encode = function()
        return rigpanel.err("unsupported_operation")
    end,
}
return plugin
```

## 编写夹具

两条路径都使用下面的 `demo.fixture.json`。`0110` 是完整的模拟查询请求，首字节 `01` 是报告 ID。夹具先回一个操作码不匹配的报告 `01110000`，再回能解出 `0.1` 的完整四字节报告 `01100001`。`reject` 验证固件文本 `0.` 会被拒绝。

```json
{
  "version": 1,
  "cases": [
    {
      "capability": "device.firmware_version",
      "before": { "firmware_version": "0.1" },
      "reject": [{ "firmware_version": "0." }],
      "exchanges": [
        {
          "query": {
            "request": "0110",
            "replies": ["01110000", "01100001"]
          }
        }
      ]
    }
  ]
}
```

## 用 CLI 校验和测试

在 RigPanel 源码仓库根目录执行下列命令。示例假定两份文件也在当前目录。走模板路线时将 `.\demo.rgp.luau` 换成生成的模板路径，夹具路径也按保存位置填写。使用安装包附带的 CLI 时，可从安装目录调用 `.\rigpanel-cli.exe`，接上从 `plugin` 开始的命令和相应文件路径。

```powershell
cargo run --locked -p rigpanel-cli -- plugin check .\demo.rgp.luau --log-level debug
cargo run --locked -p rigpanel-cli -- plugin test .\demo.rgp.luau --fixture .\demo.fixture.json --trace --log-level debug
```

`check` 先预检声明的资源，再初始化模块并列出 `plugin_id`、`content_sha256` 和声明能力。对路径 B 应看到 `example.wiki-demo` 和 `device.firmware_version`。`test` 用假 HID 跑回调，成功时显示 `device.firmware_version：通过`，退出码为 `0`。测试时用 `--log-level debug` 可在 stderr 看到示例的查询日志，`--trace` 开启假 HID 时间轴。[日志与 HID Trace](Testing-and-Troubleshooting#日志与-hid-trace)

`watch` 启动或检测到插件、夹具保存时先跑校验，通过后运行夹具测试。带夹具时默认开启 HID Trace。按 Ctrl+C 停止监听。[保存后自动重跑](Testing-and-Troubleshooting#保存后自动重跑)

```powershell
cargo run --locked -p rigpanel-cli -- plugin watch .\demo.rgp.luau --fixture .\demo.fixture.json
```

## 在桌面导入和测试

1. 手写的包点「插件管理 → 导入插件」，选择 `demo.rgp.luau`。在「导入预览」核对 `example.wiki-demo`、VID/PID、声明能力和完整 SHA-256。指纹应与 `check` 的 `content_sha256` 一致。点「确认导入」会保存生成预览时读取的包。如果在预览期间改过源文件，请重新选择。模板生成的插件可直接进入下一步。
2. 在该外部插件条目点「校验」，应看到「离线校验通过」。再点「运行离线测试」，选择 `demo.fixture.json`，应看到「离线测试通过」。标有「仅供离线验证」的插件也可以执行这两步。
3. 应用在当前桌面会话中按插件记住上次选定的夹具。修改已列出的插件包后，点「重载并重跑上次测试」，先校验当前包，再用记住的夹具测试。重启应用后重新选择夹具。
4. 点「调试输出」展开或收起抽屉，查看最近一次操作的日志、可用的 VM 错误位置和测试的假 HID Trace。[桌面调试输出](Testing-and-Troubleshooting#桌面调试输出)
5. 编辑插件目录外的分发副本时，保持 `plugin_id` 不变。再次导入会显示新 SHA-256，点「替换插件」可原子替换现有包。旧操作授权随替换失效，导入同 ID 且指纹相同的包时会保留现有包和授权。同一桌面会话中，替换后可继续重跑上次选过的夹具。

用同一份脚本和夹具可继续打包含 EQ 预设的 `.rgp`。需要写入断言时，参考页底的 PureAural 示例。[打包步骤](Manifest-and-Packaging#将快速入门示例打成-v2-zip)

## 浏览插件源与选装

在「我的设备」打开「插件 → 插件源」，从「可选装的插件」查看匹配设备的候选。取消勾选「只看匹配的设备」可浏览全部条目。官方源需要含正式签名公钥的宿主构建。

选择兼容版本，点「下载并预览」，核对来源、插件 ID、目标和完整 SHA-256，再点「确认导入」。安装包附有已验签的本地快照时，可对相应条目点「离线预览」。实机权限在导入后单独确认。已安装版本从本机离线运行，更新需再次确认。

## 参考 v3 示例与授权社区直通

仓库中的 `plugins/examples/pureaural-peq-direct` 提供清单 v3、Luau 源码和夹具生成脚本。示例将标准 PEQ 和只读的 `setting.peq_preset_index` 放在同一包，随包曲线为合成预设。可先用页底的成品包和 JSON 夹具做离线验证。

在对应实物上调试直通时，可在「插件管理」选中已导入的包，点「授权社区直通」，核对目标 HID 集合、完整 SHA-256 和勾选的操作范围。`hid.query` 先发送输出报告，读取也可能改变设备状态。只读核对预设编号可授予 `read`，应用 PEQ 还需授予 `onboard`。

也可在交互终端授权。下面用 `$contentSha256` 保存 `plugin check` 所示的完整 `content_sha256`。核对终端列出的授权内容后，输入 `DIRECT` 并按回车确认。

```powershell
cargo run --locked -p rigpanel-cli -- grant-direct example.pureaural-peq-direct --sha256 $contentSha256 --allow read
```

## 源码参考

- [桌面插件管理](https://github.com/IZRINO/RigPanel/blob/main/crates/desktop/src/panel/plugin_management.rs) · [桌面界面](https://github.com/IZRINO/RigPanel/blob/main/crates/desktop/src/panel/plugin_management/view.rs)
- [模板生成](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/plugin_management/template.rs) · [导入与替换](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/plugin_management.rs)
- [单文件加载](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/loader.rs) · [离线夹具执行](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/plugin_management/offline.rs)
- [CLI 离线命令](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/plugin.rs) · [HID 集合枚举](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/hid.rs) · [安装包文件清单](https://github.com/IZRINO/RigPanel/blob/main/installer/rigpanel.iss)
- [类型声明](https://github.com/IZRINO/RigPanel/blob/main/docs/rigpanel.d.luau) · [Luau Language Server 扩展配置](https://github.com/JohnnyMorganz/luau-lsp/blob/main/editors/code/package.json)
- [PureAural 示例插件](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-demo.rgp.luau) · [示例夹具](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-demo.fixture.json)
- [PureAural v3 示例清单](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-peq-direct/manifest.toml) · [Luau 源码](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-peq-direct/plugin.luau) · [夹具生成脚本](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-peq-direct/build-fixture.py)
- [PureAural v3 成品包](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-peq-direct.rgp) · [v2 离线夹具](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-peq-direct.fixture.json)
- [插件源界面](https://github.com/IZRINO/RigPanel/blob/main/crates/desktop/src/panel/plugin_management/view/source_view.rs) · [社区直通 CLI 授权](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/direct.rs)
