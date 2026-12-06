# 插件清单与打包

单文件 `.rgp.luau` 把 TOML 清单和 Luau 脚本放在一起。ZIP 格式 `.rgp` 把两者分开，可附带设备图和 EQ 预设。离线命令按大小写敏感的扩展名识别这两种格式。已有插件原位替换时可保留旧文件名，安装目录扫描会优先识别包头。

## 单文件头与 ZIP 目录

单文件从第一个字节开始写 `--[[rigpanel`，后面接 LF 或 CRLF。用 UTF-8 无 BOM 文件，开头须紧贴包头。TOML 写在包头下一行，结束行必须恰好为 `]]`，正文紧跟在其后。加载器先剥离清单块再把正文交给 Luau。单文件须省略资源声明。 [完整单文件示例](Quickstart-First-Plugin)

ZIP 根目录要直接放 UTF-8 的 `manifest.toml` 和 `plugin.luau`。示例归档的条目如下。图片和预设目录按需添加，目录条目可以省略。

```text
manifest.toml
plugin.luau
assets/front.png
presets/demo.json
```

## TOML 字段

清单、`[match]`、`[hid]`、能力项及专属设置均拒绝未知字段。两种包格式均支持清单 v1、v2 和 v3。v1 须省略 `version`、`device_image`、`eq_presets` 和 `settings`。v2 增加分发版本与 ZIP 资源声明，v3 在此基础上增加 `[[settings]]`。

| 顶层键 | 要求与取值 |
| --- | --- |
| `schema_version` | 必填整数，`1`、`2` 或 `3`。 |
| `grant_version` | 必填整数，`1–65535`，参与授权校验。能力范围扩大时递增。 |
| `version` | v2 和 v3 必填字符串，前后无空白，最多 128 个 UTF-8 字节且无控制字符，至少有一个非空白字符。可用 `1.0.0` 之类的版本文字。 |
| `plugin_id` | 必填，1–80 字节，只允许 `a`–`z`、`0`–`9`、`.`、`_`、`-`。首尾不能是点，首个点前不能为 `con`、`prn`、`aux`、`nul`、`com0`–`com9` 或 `lpt0`–`lpt9`。随附插件 ID 保留，安装目录内同 ID 的多个外部包会一并被拒绝。 |
| `device`、`short_name` | 必填字符串，分别为设备名和短名。各最多 128 个 UTF-8 字节，至少有一个非空白字符且无控制字符。 |
| `category` | 必填，`dac_amp`、`audio_box`、`mouse`、`keyboard`。 |
| `power_source` | 必填，`wired_only` 或 `battery`。声明 `power.battery` 时须为 `battery`。 |
| `match` | 必填表，写作 `[match]`。`vid` 为 `1–65535`，`pid` 为 `0–65535`。`connection` 只接受 `usb`、`usb_type_c`、`usb_type_c_audio_box`。 |
| `hid` | 必填表，写作 `[hid]`。`interface`、`input_report_id`、`output_report_id` 为 `0–255`。`usage_page`、`usage` 为 `1–65535`。`input_bytes`、`output_bytes` 为 `1–4096`，声明报告总长度，报告的第一字节为 ID。 |
| `eq_sample_rate_hz` | 可选整数 `1–4294967295`，单位 Hz。声明预设库时必须填写并与库内采样率相等。 |
| `device_image`、`eq_presets` | v2 和 v3 ZIP 中可选的字符串，值为下文规定的归档内路径。省略时分别无插件设备图、无插件附带预设。 |
| `capabilities` | 标准能力，最多 9 项，ID 不可重复。可写 `[[capabilities]]` 数组表或顶层 `capabilities = [...]`。v1 和 v2 至少声明一项。 |
| `settings` | v3 插件专属设置，最多 8 项。v3 的 `capabilities` 和 `settings` 各自可省略，合计至少声明一项。v1 和 v2 拒绝 `settings`，包括空数组。 |

每项能力必填 `id`、`type`、`access`、`readback`。`type = "integer"` 须再填 `unit`、`min`、`max`、`step`。整数需满足 `min <= max`、`step > 0`，实际值在闭区间内且 `(值 - min) % step == 0`。`type = "choice"` 须再填 `values`，提供 1–5 个互不重复的标准值，可选其中一部分。其余类型只填四个必填键。通用单位还定义了 `count` 和 `permille`，外部整数能力按下表使用各自的标准单位。

| `id` | `type` | 标准约束 |
| --- | --- | --- |
| `device.firmware_version` | `firmware_version` | 只读。回调值为点分 ASCII 数字字段，各段非空，最多 32 字节，例如 `0.10`。 |
| `power.battery` | `battery_status` | 只读且 `readback = "exact"`。固定字段为整数 `percent`（`0–100`）和布尔 `charging`。 |
| `audio.device.mute` | `bool` | 布尔值。 |
| `audio.device.volume` | `integer` | `percent`，`0–100`，可收窄。 |
| `audio.mic.gain` | `integer` | `decibel`，`-12–12`，可收窄。 |
| `audio.channel_balance` | `integer` | `percent`，`-50–50`，可收窄。 |
| `audio.output.gain` | `choice` | `low`、`medium`、`high`。 |
| `audio.amplifier.mode` | `choice` | `class_h`、`class_ab`。 |
| `audio.digital_filter` | `choice` | `fast_ll`、`fast_pc`、`slow_ll`、`slow_pc`、`non_oversampling`。 |
| `audio.eq.peq` | `peq` | 十段峰值滤波器和一个全局增益，字段与下文的 `curve` 相同。 |

`access = "read"` 表示 `Read + Inspect`，也可写作 `["read"]`。`"adjust"` 和 `"onboard"` 在读取之外分别声明 `Write + Adjust` 和 `Write + Onboard`，也可写作 `["read", "adjust"]` 和 `["read", "onboard"]`，两元素顺序任意。`readback` 必填，接受 `exact` 或 `unavailable`，可写能力必须用 `exact`。外部清单支持的操作只有读取和写入。

外部清单若包含 `scope`、`atomic_unit` 或 `evidence`，会因未知字段而被拒绝。宿主固定以物理设备作为能力的作用域和原子单元。请把型号级协议证据放在插件开发记录中。设备操作还须满足对应路径的准入、授权和物理绑定要求。[实机信任路径](Luau-API-and-Sandbox#离线和在线范围)

## 清单 v3 与插件专属设置

使用 `schema_version = 3` 可发布仅含专属设置的包，也可在同一包中声明标准能力与专属设置。每包最多 8 项专属设置和 4 个分组，相同 `group` 归入同组。分组按首次出现的顺序排列，组内沿用声明顺序。桌面在对应设备页的「插件专属设置」中按类型生成开关、整数输入或档位控件。

| `[[settings]]` 字段 | 要求与取值 |
| --- | --- |
| `id` | 插件内唯一，1–32 个 ASCII 字节，首字符为 `a`–`z`，其余字符可为小写字母、数字、下划线和连字符。 |
| `label`、`group` | 必填，分别为显示名称和分组。都须是非空单行文本，前后无空白，各最多 128 个 UTF-8 字节。禁止控制字符、Unicode 行和段分隔符及双向文本控制符。 |
| `type = "bool"` | 值必须为布尔值。省略 `unit`、`min`、`max`、`step` 和 `values`。 |
| `type = "integer"` | 必填 `min`、`max`、`step`，均为有符号 32 位整数，要求 `min <= max` 且 `step > 0`。合法值从 `min` 起按步长排列且不超过 `max`。`unit` 可省略，默认 `count`，也可填 `percent`、`permille` 或 `decibel`。首版禁用 `half_decibel`，省略 `values`。 |
| `type = "choice"` | 必填 `values`，包含 1–8 个 `{ id, label }` 档位，省略 `unit`、`min`、`max`、`step`。档位 ID 在该设置内唯一，ID 和标签沿用上面的字符与长度要求。可用 `values = [{ id = "music", label = "音乐" }]`。回调与读回比较均使用档位 ID。 |
| `access` | 必填字符串，三选一。`"read"` 为只读，`"adjust"` 可读且声明调节写入，`"onboard"` 可读且声明板载写入。可写项仍须有相应的实机授权。 |
| `readback` | 必填，所有专属设置均须填 `"exact"`。 |

PureAural v3 混合示例声明了标准 PEQ 和以下只读整数。Luau 以 `setting.peq_preset_index` 读取设备回报的编号，桌面显示该值。[第一个插件](Quickstart-First-Plugin)

```toml
[[settings]]
id = "peq_preset_index"
label = "设备回报的 PEQ 预设编号"
group = "均衡器"
type = "integer"
min = 0
max = 255
step = 1
access = "read"
readback = "exact"
```

v3 包只有在任一标准能力或专属设置可写时才必须导出 `encode`。v1 和 v2 包沿用原有导出校验，仍须提供 `encode`。[Luau 模块导出](Luau-API-and-Sandbox#模块导出)

## 只读枚举 HID 集合

```powershell
cargo run --locked -p rigpanel-cli -- hid list
cargo run --locked -p rigpanel-cli -- hid list --toml
```

Windows 上，`hid list` 使用零访问权限的描述符句柄读取 HID 顶级集合元数据。普通输出按型号和集合字段合并计数，显示 VID/PID、接口号、UsagePage/Usage、报告长度和已证实的报告 ID。缺少证据的字段显示未知，多 ID 的方向列出已证实的 ID。

`--toml` 只为证据完整且符合清单约束的集合生成片段，在 stdout 输出可独立复制的 `[match]` 和 `[hid]`。生成片段需要证实 USB 父链、VID/PID、接口号、UsagePage/Usage，以及输入和输出方向各自的报告长度和唯一报告 ID。证实 USB 父链时填写 `connection = "usb"`。报告长度包含报告 ID 所在字节。证据不全的条目及原因走 stderr。

每组片段对应一组清单候选字段，复制前仍需核对集合用途和实际协议。枚举完成时退出 `0`（含没有集合或可复制片段的情况）。枚举整体失败、平台不支持或参数无效时退出 `1`。

## 设备图和预设库

`device_image` 指向 `assets/` 中的 `.png` 或 `.webp`，`eq_presets` 指向 `presets/` 中的 `.json`。可用子目录，声明须逐字符匹配一个实际文件条目。声明路径违反规则或指向缺失条目时，静态加载会拒绝整个包。合法路径上的字节随包保留，桌面按插件 ID 和指纹复查后读取。

`plugin check` 在创建 Luau VM 前预检包内显式声明的 `device_image` 和 `eq_presets`。图像预检完整解码单帧像素流并核对尺寸，RGBA8 像素缓冲区限 8 MiB，核验结束即释放。预设库按下述格式和约束校验。图像或预设无效时，命令输出失败原因并退出 `1`。[测试与排错](Testing-and-Troubleshooting)

设备图接受单帧 PNG 和 WebP，建议用透明背景。宽、高各为 `1–2048` 像素，面积至多 `2,097,152` 像素。预检拒绝 APNG 和动画 WebP，读 PNG 时移去 `iCCP`、`iTXt`、`tEXt` 和 `zTXt` 块。发现和导入沿用包结构与声明路径校验。设备页加载图片失败时，卡片回退到内置图（如有）或设备类别线稿，桌面尺寸检查允许宽高对调。

v1 ZIP 可以保留符合路径规则的资源文件并纳入指纹。旧查找接口依次查找 `assets/device.webp`、`assets/device.png`，桌面读取 v2 和 v3 显式声明的图片和预设。v1 设备卡显示设备类别线稿。

预设 JSON 最多 128 KiB。根对象必须有 `version: 1`、`sample_rate_hz` 和 `presets` 三个键，`presets` 含 1–64 项。每项必填 `name` 和 `curve`，可选 `description` 默认是空字符串。名称非空且最多 48 个 Unicode 标量值，说明最多 240 个，两者都须无首尾空白及控制字符。名称按 Unicode 小写判重。根对象、预设项、曲线和频段均拒绝未知键。

`curve` 必须含长度恰好为 10 的 `bands` 和整数 `preamp_db`（`-12–8` dB）。每段用整数 `frequency_hz`（`20–20000` Hz）、`gain_cdb`（`-1200–1200`，单位 `0.01 dB`）、`q_centi`（`20–1200`，除以 100 得到 Q）。包必须声明 `audio.eq.peq`，库内采样率要与 `eq_sample_rate_hz` 相同。每段的 `frequency_hz` 须严格小于奈奎斯特频率，也就是采样率的一半。预设校验接受重复或乱序的中心频率。

桌面「插件附带」分组可离线预览曲线。选择预设只更新预览，应用到设备须另点按钮，并有板载写入权限及可提交的设备会话。频响叠加十段峰值滤波和全局增益，按声明采样率计算，绘图区间上限取 `20000 Hz` 和奈奎斯特频率中的较小值。通用频响预览的备用采样率为 `48000 Hz`。预设库校验失败时，设置页显示「未能读取插件附带的预设」。

将下列完整的合成预设存为 `demo-presets.json`（UTF-8 无 BOM），打包时放入 `presets/demo.json`。它声明 `48000 Hz`，在 `1000 Hz` 设置 `1.50 dB` 增益及 `Q = 1.00`。

```json
{
  "version": 1,
  "sample_rate_hz": 48000,
  "presets": [
    {
      "name": "示例曲线",
      "curve": {
        "bands": [
          { "frequency_hz": 31, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 62, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 125, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 250, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 500, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 1000, "gain_cdb": 150, "q_centi": 100 },
          { "frequency_hz": 2000, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 4000, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 8000, "gain_cdb": 0, "q_centi": 100 },
          { "frequency_hz": 16000, "gain_cdb": 0, "q_centi": 100 }
        ],
        "preamp_db": 0
      }
    }
  ]
}
```

## 将快速入门示例打成 v2 ZIP

在仓库根目录备好快速入门路径 B 的 `demo.rgp.luau`、`demo.fixture.json` 以及上面的 `demo-presets.json`。将可选的设备图放在同一目录，命名为 `demo-device.png`。在 PowerShell 中用 Python 3 运行下段命令，生成 `demo.rgp` 和 `demo-package.fixture.json`。脚本把原 Luau 正文移入 `plugin.luau`，增加只在合成夹具中使用的 PEQ 读值及用例，并将 `manifest.toml` 升到 v2。它声明预设路径、采样率和只读 PEQ，发现设备图时将其打包为 `assets/front.png` 并声明 `device_image`。 [快速入门](Quickstart-First-Plugin)

```powershell
@'
import json
from pathlib import Path
from zipfile import ZIP_DEFLATED, ZipFile

demo = Path('demo.rgp.luau').read_text(encoding='utf-8')
header, _, rest = demo.partition('\n')
manifest, closer, source = rest.partition('\n]]\n')
if header != '--[[rigpanel' or not closer:
    raise SystemExit('Use the original Quickstart demo.rgp.luau')

preset_bytes = Path('demo-presets.json').read_bytes()
library = json.loads(preset_bytes)
curve = library['presets'][0]['curve']
rate = library['sample_rate_hz']
image_path = Path('demo-device.png')
image_bytes = image_path.read_bytes() if image_path.is_file() else None
manifest = manifest.replace('schema_version = 1', 'schema_version = 2', 1)
manifest = manifest.replace('grant_version = 1', 'grant_version = 2', 1)
resource_fields = (
    f'version = "1.0.0"\neq_sample_rate_hz = {rate}\n'
    'eq_presets = "presets/demo.json"\n'
)
if image_bytes is not None:
    resource_fields += 'device_image = "assets/front.png"\n'
manifest = resource_fields + manifest
manifest = manifest.replace(
    'capabilities = [',
    'capabilities = [\n'
    '  { id = "audio.eq.peq", type = "peq", access = "read", readback = "exact" },',
    1,
)

body, module_return, tail = source.rpartition('return plugin')
if not module_return or tail.strip():
    raise SystemExit('Expected the Quickstart module to end with return plugin')
bands = '\n'.join(
    '                {{ frequency_hz = {frequency_hz}, '
    'gain_cdb = {gain_cdb}, q_centi = {q_centi} }},'.format(**band)
    for band in curve['bands']
)
source = body + f'''local original_read = plugin.read
plugin.read = function(hid, capability)
    if capability == "audio.eq.peq" then
        return {{
            bands = {{
{bands}
            }},
            preamp_db = {curve["preamp_db"]},
        }}
    end
    return original_read(hid, capability)
end
return plugin
'''

fixture = json.loads(Path('demo.fixture.json').read_text(encoding='utf-8'))
fixture['cases'].append({
    'capability': 'audio.eq.peq',
    'before': {'peq': curve},
    'exchanges': [],
})
archive_path = Path('demo.rgp')
fixture_path = Path('demo-package.fixture.json')
if archive_path.exists() or fixture_path.exists():
    raise SystemExit('Outputs already exist, move them aside before packing again')
with ZipFile(archive_path, 'x', compression=ZIP_DEFLATED, allowZip64=False) as archive:
    archive.writestr('manifest.toml', manifest + '\n')
    archive.writestr('plugin.luau', source)
    archive.writestr('presets/demo.json', preset_bytes)
    if image_bytes is not None:
        archive.writestr('assets/front.png', image_bytes)
with fixture_path.open('x', encoding='utf-8') as output:
    json.dump(fixture, output, indent=2)
    output.write('\n')
'@ | python -
```

`plugin check` 验证包结构、声明资源及 Luau 模块导出，成功后打印插件 ID、指纹和两项声明能力。`plugin test` 用假 HID 夹具核对原有固件用例和新增的合成 PEQ 读值。导入这个 ZIP 后，可在「我的设备」点设备卡进入「插件附带」预览，无需连接设备。

```powershell
cargo run --locked -p rigpanel-cli -- plugin check .\demo.rgp
cargo run --locked -p rigpanel-cli -- plugin test .\demo.rgp --fixture .\demo-package.fixture.json
```

## ZIP 安全检查与容量

- 单文件和 ZIP 的原始分发文件上限均为 4 MiB，清单上限 64 KiB。ZIP 最多 128 个条目，计入目录条目，全部条目的实际解压总量最多 4 MiB。解压前核对声明大小，读取时限制字节数并核对实际大小。
- 使用单卷 ZIP32，压缩方法限 Store（`0`）和 Deflate（`8`）。通用标志位只准置位 `1`、`2`（Deflate 参数）、`3`（数据描述符）、`11`（UTF-8）。拒绝加密、ZIP64 和 AES 扩展记录，截断或超长扩展记录也会被拒绝。
- 第一个本地文件头必须从偏移 `0` 开始。中央目录紧接结束记录，归档注释至多 `65535` 字节。每个条目的本地头与中央目录名字须逐字节相等，压缩方法和标志要一致，数据范围须在中央目录前且互不重叠。检查中央目录中的真实条目数并拒绝重复路径。
- 路径按 UTF-8、大小写敏感匹配，使用 `/`。除两个根文件，只接受 `assets/` 的小写 `png`、`webp`，`presets/` 的小写 `json`，以及这两棵目录下以 `/` 结尾的空目录。文件路径去掉资源根目录和最后的扩展名后，剩余部分至多 192 个 UTF-8 字节。每段不能为空，首尾不能有空白或点，拒绝连续两个点、控制字符和 `\ : * ? " < > |`。每段首个点前不能是 `CON`、`PRN`、`AUX`、`NUL`、`COM0`–`COM9`、`LPT0`–`LPT9`，检查忽略 ASCII 大小写。路径可含汉字和段内空格。
- 条目需为普通文件或零字节目录，拒绝符号链接、重解析点、特殊文件类型及与路径冲突的目录属性。加载器在内存中读取条目。磁盘上的插件文件和扫描目录也须是普通文件和普通目录。扫描只看目录的直接子级，最多 64 个候选包，解析成功的包累计保留的源码和附属字节至多 32 MiB。

## 内容指纹与 v1 兼容

当前 `content_sha256` 对下列序列计算 SHA-256，输出 64 个小写十六进制字符。`F(x)` 表示先写 `x` 的字节数（小端 `u64`），再写 `x` 的字节。清单内容只做 CRLF 到 LF 转换，脚本和最后的分发字节原样计算。

```text
ASCII "RigPanel package fingerprint v1" + 0x00
F("manifest.toml") + F(清单)
F("plugin.luau") + F(脚本)
附属文件数（小端 u64）
按路径排序的每个附属文件：F(路径) + F(文件字节)
格式字节（单文件 0x01，ZIP 0x02）
F(完整分发文件字节)
```

`schema_version` 与指纹前缀里的 `v1` 各有用途。三个清单版本均使用上述算法。v1 和 v2 原包继续按原规则加载，宿主升级保留其 `content_sha256`，两种旧版均有冻结指纹的兼容回归测试。清单、脚本、资源或 ZIP 的分发字节发生变化时，须核对新指纹并重新授权。对文件直接算 SHA-256 得到的是原始文件摘要，授权比对使用 `plugin check` 输出的 `content_sha256`。

## 源码参考

- 清单和设置约束见 [外部清单](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/manifest.rs)、[专属设置](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/custom.rs)、[能力值校验](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/schema.rs) 和 [设置与 PEQ](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-api/src/settings.rs)。
- 单文件和 ZIP 的解析、路径限制与指纹见 [包加载器](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/loader.rs) 和 [加载器回归测试](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/tests/loader.rs)。
- 设备图与预设校验见 [资源格式](https://github.com/IZRINO/RigPanel/blob/main/crates/plugin-luau/src/resources.rs) 和 [平台资源加载](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/package_resources.rs)。
- 授权与离线校验见 [外部包授权](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/external.rs) 和 [离线开发命令](https://github.com/IZRINO/RigPanel/blob/main/crates/platform/src/plugin_management/offline.rs)。
- HID 枚举实现和复验步骤见 [CLI 集合枚举](https://github.com/IZRINO/RigPanel/blob/main/crates/cli/src/hid.rs) 和 [测试指南](https://github.com/IZRINO/RigPanel/blob/main/docs/testing.md)。
- 清单 v3 的混合示例见 [PureAural PEQ 直通示例清单](https://github.com/IZRINO/RigPanel/blob/main/plugins/examples/pureaural-peq-direct/manifest.toml)。
