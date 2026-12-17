# Motty PR #3140 / issue #2582 — v4 长命令修复验证报告

验证日期：2026-12-17（Asia/Shanghai）  
被测构建：`motty-pr3140.exe`，PR #3140 v4，commit `7a07659e8933824d4f13fd32196a2ddcd6706222`  
验证方式：真实 Windows Server 2022 RDP 会话 + Motty MCP `desktop_act` / `desktop_screenshot`  
范围与遵守事项：只做验证；未修改源码，未创建或评论 GitHub，未使用上一轮旧构建执行测试。

## 1. 结论摘要

- v4 修复生效：同一个 129 字符固定请求体，在全新 Windows PowerShell 5.1 窗口中 **3/3 成功执行**，每次均输出 ProductName / DisplayVersion / CurrentBuild / UBR；**0 次错乱**。
- 同一 129 字符固定请求体，在全新空白 Notepad 中 **2/2 成功**；用 Ctrl+A/C + `Get-Clipboard -Raw` 导出的实际文本均与期望逐字符完全一致，长度 129 字符、SHA256 均为 `D63BBF...F6089`。
- T2 回归通过：PowerShell `hostname` 输出 `WS2022RDP`；Notepad 输入 `Hello Motty 123 你好，世界！` 后导出文本与期望完全一致（22 字符，SHA256 相同）。
- 本轮未使用旧构建：旧进程 PID 948（`C:\motty-verify-v2\motty-pr3140.exe`）在启动新构建前已停止；测试期间 17890 端口由新进程 PID 17240（`C:\motty-verify-v4\motty-pr3140.exe`）监听，MCP 会话为 `w1:1`。

## 2. 被测构建与运行现场

| 项目 | 实际值 |
| --- | --- |
| 被测 exe | `C:\motty-verify-v4\motty-pr3140.exe` |
| 被测 exe SHA256 | `4DFE6D3CE22EEEC05B323C3B31736FF3BA48365E1D566EBDBDCEB183572ADCB0`（与 README 一致） |
| 被测 commit | `7a07659e8933824d4f13fd32196a2ddcd6706222` |
| 是否使用旧构建 | **否**。旧进程 PID 948，路径 `C:\motty-verify-v2\motty-pr3140.exe`，在启动新构建前已停止 |
| 新运行 Motty | PID **17240**，路径 `C:\motty-verify-v4\motty-pr3140.exe` |
| MCP 监听 | 127.0.0.1:17890，OwningProcess **17240** |
| 隔离数据目录 | `C:\motty-verify-v4\data` |
| MCP 会话 | `w1:1`，`WS2022 RDP`，`[RDP remote desktop]`，结束时 `[ready]` |
| MCP endpoint | `http://127.0.0.1:17890/mcp`（token 不披露） |
| 旧/新构建进程记录 | `raw-text/motty-process-info.txt` |

## 3. 环境版本表

| 项目 | 实际值 |
| --- | --- |
| 虚拟化 / VM | VirtualBox `WS2022-RDP`，4 vCPU / 4096 MB / 60 GB，NAT |
| 操作系统 | Windows Server 2022 Standard Evaluation，Version 21H2，**OS Build 20348.587** |
| Windows PowerShell | **5.1.20348.558**（`$PSVersionTable.PSVersion`：5 / 1 / 20348 / 558） |
| PSReadLine | **2.0.0**；`Get-Module PSReadLine -ListAvailable` 与 `Get-Module PSReadLine`（已加载）均显示 2.0.0 |
| RDP | `127.0.0.1:13389` → NAT → 3389 |
| 验证开始时的会话状态 | `w1:1` 已 ready；RDP 连接使用 `C:\motty-verify-v4\data` 中的已信任证书 |

环境截图：
- [winver：Windows Server 2022 / 21H2 / Build 20348.587](screenshots/env-winver.jpg)
- [$PSVersionTable.PSVersion](screenshots/env-psversion.jpg)
- [Get-Module PSReadLine -ListAvailable](screenshots/env-psreadline-available.jpg)
- [Get-Module PSReadLine（已加载）](screenshots/env-psreadline-loaded.jpg)

## 4. 固定请求体与校验

被测文本（无换行、无首尾空格，单引号/反斜杠/管道原样）：

```text
Get-ItemProperty 'HKLM:\SOFTWARE\Microsoft\Windows NT\CurrentVersion' | Select-Object ProductName,DisplayVersion,CurrentBuild,UBR
```

| 项目 | 实际值 |
| --- | --- |
| text 字符数 | **129** |
| text UTF-8 SHA256 | **D63BBF770B32C581BBE8663D987EC2E9D3C3C457670D9A2537C2CEE10F8F6089** |
| PowerShell 固定请求文件 | `raw-requests/desktop-act-request-powershell.json`，SHA256 `BF8B7B30E34C6D04398FECDA2A69DB40CC97D6816D42029D2510C07884A95BA1`（与参考值一致） |
| PowerShell 请求动作 | `type`（129 chars）→ `key` Enter |
| Notepad 固定请求文件 | `raw-requests/desktop-act-request-notepad.json`，SHA256 `650F4D08C0C206D98A07FFD806B75E02B984A8D5E353FA23956922D3344204F4`（与参考值一致） |
| Notepad 请求动作 | `type`（129 chars）；不补键 |
| 每次运行的请求副本 | `raw-requests/snapshots/`；每次发送前后字节相同，SHA256 与对应固定请求一致 |

校验输出见 `raw-requests/validation.txt`。固定请求文件在测试后重新计算 SHA256，与校验时一致；校验后未再改写文件内容。所有测试每次发送的均为对应固定请求文件的字节；`raw-requests/snapshots/` 是每次发送前自动保存的同一文件字节副本。

## 5. T1：129 字符长命令复测

### 5.1 汇总表

| Run | 构建 | 窗口 / 场景 | 结果 | 首个差异 | 输出/实际文本 |
| --- | --- | --- | --- | --- | --- |
| 1 | PR v4 | 全新 PowerShell 5.1，最大化 | **成功**，0 错乱 | 无 | 输出 ProductName / DisplayVersion / CurrentBuild / UBR |
| 2 | PR v4 | 全新 PowerShell 5.1，最大化 | **成功**，0 错乱 | 无 | 同名四项值 |
| 3 | PR v4 | 全新 PowerShell 5.1，最大化 | **成功**，0 错乱 | 无 | 同名四项值 |
| 4 | PR v4 | 全新空白 Notepad，最大化 | **成功** | 无 | 实际 129 字符，SHA256 `D63BBF...F6089`，与期望完全一致 |
| 5 | PR v4 | 全新空白 Notepad，最大化 | **成功** | 无 | 实际 129 字符，SHA256 `D63BBF...F6089`，与期望完全一致 |

**汇总：PowerShell 3/3 成功、Notepad 2/2 成功；失败/错乱 0/5。** 五次运行全部逐个列出在上表，没有只挑成功项。

### 5.2 PowerShell 三次（成功）

每次通过 Win+R 打开一个**全新 Windows PowerShell 5.1 窗口**，按 Alt+Space+X 最大化，确认出现全新提示符后发送固定请求。每次的完整窗口截图均显示正确命令和输出：

- [T1-pw-run1.jpg](screenshots/T1-pw-run1.jpg) — 输出：`Windows Server 2022 Standard Evaluation`、`21H2`、`20348`、`587`
- [T1-pw-run2.jpg](screenshots/T1-pw-run2.jpg) — 同上
- [T1-pw-run3.jpg](screenshots/T1-pw-run3.jpg) — 同上

三次均未出现错乱。PowerShell 输出文本保存在：
- `raw-text/T1-pw-run1-output.txt`
- `raw-text/T1-pw-run2-output.txt`
- `raw-text/T1-pw-run3-output.txt`

说明：这些输出文本是从完整窗口截图转录的记录（截图是原始证据）；本轮没有要求像 Notepad 那样用剪贴板导出 PowerShell 控制台文本。截图显示命令正确且输出四列值，三轮一致。

每次 MCP 文本返回均为：

```text
Ran 2 of 2 steps.
RDP remote desktop, screen 1920x879. Picture 1920x879 of the whole screen: picture pixel (px, py) is at x = px*1000/1920, y = py*1000/879 in desktop_act coordinates.
```

完整原始响应：
- `raw-mcp-json/T1-pw-run1.json`
- `raw-mcp-json/T1-pw-run2.json`
- `raw-mcp-json/T1-pw-run3.json`

### 5.3 Notepad 两次（成功）

每次先关闭上一个 Notepad（未保存点 Don't Save），再用 Win+R 开全新空白 Notepad、最大化；发送固定请求（只 type、不补键），先截图，再用远端 Ctrl+A/C，宿主 PowerShell `Get-Clipboard -Raw` 以无 BOM UTF-8 保存实际文本并逐字符比较。

**Run 1**

- 输入后截图：[T1-np-run1-before.jpg](screenshots/T1-np-run1-before.jpg)
- Ctrl+A/C 后截图：[T1-np-run1-aftercopy.jpg](screenshots/T1-np-run1-aftercopy.jpg)
- 导出实际文本：`raw-text/T1-np-run1-actual.txt` — 长度 **129**，SHA256 **D63BBF770B32C581BBE8663D987EC2E9D3C3C457670D9A2537C2CEE10F8F6089**
- 对比：与期望**完全相等**，无首个差异；diff 记录在 `raw-text/T1-np-run1-diff.json`
- 原始响应：`raw-mcp-json/T1-np-run1.json`

**Run 2**

- 输入后截图：[T1-np-run2-before.jpg](screenshots/T1-np-run2-before.jpg)
- Ctrl+A/C 后截图：[T1-np-run2-aftercopy.jpg](screenshots/T1-np-run2-aftercopy.jpg)
- 导出实际文本：`raw-text/T1-np-run2-actual.txt` — 长度 **129**，SHA256 **D63BBF770B32C581BBE8663D987EC2E9D3C3C457670D9A2537C2CEE10F8F6089**
- 对比：与期望**完全相等**，无首个差异；diff 记录在 `raw-text/T1-np-run2-diff.json`
- 原始响应：`raw-mcp-json/T1-np-run2.json`

两次 MCP 文本返回：

```text
Ran 1 of 1 steps.
RDP remote desktop, screen 1920x879. Picture 1920x879 of the whole screen: picture pixel (px, py) is at x = px*1000/1920, y = py*1000/879 in desktop_act coordinates.
```

## 6. T2：短文本与中文回归

### 6.1 PowerShell 短文本 `hostname`

在全新 PowerShell 5.1 窗口中发送 `type "hostname"` + Enter，截图显示输入和执行结果：

```text
PS C:\Users\Administrator> hostname
WS2022RDP
```

- 截图：[T2-hostname.jpg](screenshots/T2-hostname.jpg)
- 输出记录：`raw-text/T2-hostname-output.txt`
- 原始响应：`raw-mcp-json/T2-hostname.json`
- 请求：`raw-requests/t2-hostname-request.json`（snapshot：`raw-requests/snapshots/v4-T2-hostname-request.json`）
- 结果：**成功**，与 #2582 的原始短输入场景一致。

### 6.2 Notepad 中文和 ASCII 混合文本

在全新空白 Notepad 中发送：

```text
Hello Motty 123 你好，世界！
```

- 截图：[T2-chinese-before.jpg](screenshots/T2-chinese-before.jpg)
- Ctrl+A/C 后截图：[T2-chinese-aftercopy.jpg](screenshots/T2-chinese-aftercopy.jpg)
- 期望文本：`raw-text/t2-chinese-expected.txt` — 22 字符，SHA256 **80FC0F185B8BD0FE5B3804530B4A58264FEACC359BD28445E288389D3E0F25B2**
- 实际导出文本：`raw-text/T2-chinese-actual.txt` — 22 字符，SHA256 **80FC0F185B8BD0FE5B3804530B4A58264FEACC359BD28445E288389D3E0F25B2**
- 对比：**完全一致**；diff 记录在 `raw-text/T2-chinese-diff.json`
- 原始响应：`raw-mcp-json/T2-chinese-notepad.json`
- 请求：`raw-requests/t2-chinese-notepad-request.json`（snapshot：`raw-requests/snapshots/v4-T2-chinese-notepad-request.json`）
- 结果：**成功**；中文走 Unicode 路径未回归。

### 6.3 可选 T2.3

本轮未重复 Caps Lock / 非 US 布局测试，因为它们在上轮已完成，且本轮任务已明确为可选、不影响结论。本轮未改动语言列表或 Caps Lock（开始时为上一轮恢复后的状态），因此不需要恢复。测试结束时的截图显示任务栏语言为 ENG。

## 7. 异常、限制与清理

- 所有必测项（T1 五次、T2 两次）均通过；没有错乱、没有第一个差异、没有失败运行。
- PowerShell 的输出文本是从完整窗口截图转录到 `raw-text/T1-pw-run*-output.txt` / `T2-hostname-output.txt` 的；原始截图在 `screenshots/`。Notepad 的实际文本是经剪贴板精确导出的。
- 结束时 Notepad 测试窗口已关闭（未保存内容点 Don't Save）；T2 中文 Notepad 的关闭后截图见 `screenshots/T2-chinese-close.jpg`。
- 未修改语言列表、Caps Lock，未做源码修改，未创建/评论 GitHub。
- 结束时 Motty 仍为 PID 17240（`C:\motty-verify-v4\motty-pr3140.exe`），17890 由该进程监听，MCP 会话 `w1:1` 为 `[ready]`；VM 保持运行。

## 8. 证据文件索引

| 内容 | 路径 |
| --- | --- |
| 完整固定请求（PowerShell） | `raw-requests/desktop-act-request-powershell.json` |
| 完整固定请求（Notepad） | `raw-requests/desktop-act-request-notepad.json` |
| 请求校验 | `raw-requests/validation.txt` |
| 每次运行请求副本 | `raw-requests/snapshots/` |
| T1/T2 逐次摘要（请求 SHA、响应、截图、结果） | `raw-requests/run-manifest.json` |
| T2 hostname / 中文请求 | `raw-requests/t2-hostname-request.json`、`t2-chinese-notepad-request.json` |
| 原始 MCP 响应（含 base64 截图） | `raw-mcp-json/T1-*.json`、`raw-mcp-json/T2-*.json`、`raw-mcp-json/env-*.json`、`screenshots/` |
| 预期文本 129 字符 | `raw-text/expected-text.txt` |
| Notepad 实际导出文本与 diff | `raw-text/T1-np-run*-actual.txt`、`raw-text/T1-np-run*-diff.json` |
| T2 中文期望/实际/diff | `raw-text/t2-chinese-expected.txt`、`T2-chinese-actual.txt`、`T2-chinese-diff.json` |
| PowerShell 输出文本 | `raw-text/T1-pw-run*-output.txt`、`raw-text/T2-hostname-output.txt` |
| 环境/进程记录 | `raw-text/motty-process-info.txt` |
| 完整窗口截图 | `screenshots/` |

所有证据文件、固定请求、预期文本、原始响应与截图的 SHA256 见 `SHA256SUMS.txt`。
