# mjai

[English](README.md) · 简体中文 · [繁體中文](README.zh-Hant.md)

mjai 是雀魂 AI 辅助工具，HUD 也提供可选的代打功能。Chrome 扩展程序读取支持的牌局消息，本地 Rust 桥接程序维护牌局状态，Mortal v4 ONNX 模型提供建议。

此文件夹为源码套件，不含模型、ONNX Runtime、Python、已编译桥接程序、Chrome 个人资料或已保存的扩展程序 ID。普通用户请参阅另行提供的 portable 套件。macOS 启动器源码及[套件指南](docs/macos.zh-Hans.md)也包含在内。

## 账号及游戏规则风险

**代打及实时 AI 辅助可能违反所使用的雀魂服务器规则或服务条款，账号可能受到限制、停权甚至永久封禁。** 安装或使用 mjai 前，请先查阅所属服务器及比赛的最新规则，并自行评估风险。练习模式也不一定豁免账号规则。[日本服务器服务条款](https://mahjongsoul.com/terms_of_service)只适用于日本服务器；其他服务器规则可能不同。mjai 是独立项目，并非雀魂官方产品。

**Chrome 权限：**扩展程序在安装时便要求必需的 `debugger` 调试权限，代打未勾选时也一样。这是可连接及控制浏览器标签页、访问其数据的高权限。目前程序在尝试绿框点击备用操作时会连接游戏标签页；Chrome 可能显示调试提示。请参阅 [Chrome 权限说明](https://developer.chrome.com/docs/extensions/reference/permissions-list)，只安装你信任的扩展程序。取消勾选代打不会撤销此权限；请在 Chrome 停用或移除扩展程序以撤销其访问权限。

## 下载并使用

发行版发布后，从 GitHub Releases 下载 macOS 或 Windows portable 套件并完整解压。macOS 双击 `Start-mjai.command`，Windows 双击 `Start-mjai.bat`。选择 **1**，选择模型或将 ONNX 模型拖入终端导入，再按提示设置 Chrome 扩展程序。下方 Rust 命令供开发者从源码构建。

GitHub 源码 ZIP 不含随附模型、桥接程序或运行环境。

## 功能

- 切牌、操作按钮及可识别的原生多选吃牌绿框。
- 可选代打，包含 1–3 秒延迟、立直切牌及尝试绿框备用操作并检查牌局事件。
- 根据立直、副露和后盘舍牌显示红色及橙色风险提示，可独立切换。
- 黑绿、白色、浅粉蓝主题，以及可保存的位置、大小和收起状态。
- Default Mortal、CallManiac、SuperTurtle 人格及强度调节。
- 支持四人牌局状态追踪及指定消息的重连恢复。
- HUD 可切换繁体中文、简体中文和 English。

CallManiac 的役种路线判断较保守，无法保证和牌。筋牌是风险估计；高亮位置可能需要调整。

## 代打、模型导入与疑难排解

代打**默认关闭**。勾选 HUD 的「启用代打」后，扩展程序可以按 AI 建议发送游戏操作，通常先随机等待 1–3 秒；剩余时间不足时可能提前操作。取消勾选会阻断之后的自动操作，但已发送的游戏操作无法撤回。手动操作或可恢复的错误不一定会取消勾选。请保持游戏标签页及启动器打开，电脑保持唤醒。

程序会尝试根据游戏提供的操作选择立直切牌与吃牌组合，并区分赤五。切牌或和牌未确认时，可能尝试点击当前绿框并观察牌局事件；备用操作可能失败或被跳过。游戏更新、局面数据不全、网络延迟、绿框位置偏移及输入失败均可能导致错误或遗漏操作。只有能识别的多选项目才显示绿框；不要假设所有选项或结果均已确认。若状态显示未确认，请自行接手并检查牌局。

使用 portable 套件时，在启动器选 **1** 选模型，或选 **A** 并把自包含的 Mortal v4 ONNX 模型拖进终端。程序检查兼容性后把副本保存到 `model/imported/`，不覆盖已有模型。模型接口为 `obs [1,1012,34]`、`mask [1,46]` → `q [1,46]`。

若 HUD 不显示，确认启动器仍在运行、正确扩展程序在同一 Chrome 个人资料启用，然后刷新游戏。牌局数据不完整时，刷新以请求恢复，或等待新一局。若端口 `23410` 被占用，先关闭另一个 mjai bridge。更新扩展程序文件后需重新加载扩展程序并刷新游戏。详细步骤见 [macOS 指南](docs/macos.zh-Hans.md)及 [Windows 指南](docs/windows.zh-Hans.md)。

## 开发者：macOS 构建和测试

源码曾在 Apple Silicon macOS、Rust/Cargo 1.99 和 Python 3.8 开发库上测试。构建需要 Rust、Python 头文件和 Cargo 依赖。实际推理需要模型与 ONNX Runtime。

1. 安装 Rust 和兼容的 Python 3.8 开发环境。
2. 在项目文件夹执行：

```sh
export PYO3_PYTHON=/path/to/python3.8
cargo test --locked --manifest-path bridge/Cargo.toml
cargo build --locked --manifest-path bridge/Cargo.toml
node --test extension/tests/*.test.cjs
```

3. 准备有权使用的 Mortal v4 ONNX 模型与兼容 ONNX Runtime 动态库。模型须接受 `obs` 和 `mask`，并输出包含 46 个动作的 `q`。
4. 在 Chrome 扩展程序页面开启开发者模式，加载 `extension/` 并复制其 ID。
5. 替换以下路径和 ID 后启动桥接程序：

```sh
export ORT_DYLIB_PATH=/path/to/libonnxruntime.dylib
bridge/target/debug/majsoul-bridge-server \
  --model /path/to/model.onnx \
  --allow-origin chrome-extension://YOUR_EXTENSION_ID
```

6. 保持桥接程序运行，刷新游戏页面并开始四人牌局。在 HUD 选择人格与强度，按 Control–C 结束桥接程序。

## Windows

Windows 启动器源码位于 `windows/`，另行组装的套件操作见 [Windows 指南](docs/windows.zh-Hans.md)。Windows 可执行文件已交叉编译，尚未实机测试。

在 Windows x64 安装 Rust、Visual Studio C++ 构建工具和附开发库的 64 位 Python 3.8，于 PowerShell 执行：

```powershell
$env:PYO3_PYTHON = (Get-Command python).Source
cargo test --locked --manifest-path bridge/Cargo.toml
cargo build --release --locked --manifest-path bridge/Cargo.toml
```

实际推理还需兼容 ONNX Runtime DLL、Python DLL 和 Mortal v4 ONNX 模型，并设置 `ORT_DYLIB_PATH`。启动桥接程序时设置 `--allow-origin chrome-extension://YOUR_EXTENSION_ID`。

## 隐私和许可

桥接程序默认只监听本机，并限制已设置的扩展程序来源。扩展程序传送建议所需的牌局消息，不转发登录凭证；当前牌局历史只保留在内存。源码套件排除本地设置、浏览器资料、模型、运行环境及构建产物。

项目原创代码采用 **AGPL-3.0-or-later**，详见 [LICENSE](LICENSE)。随附 Mortal 代码也采用 AGPL-3.0-or-later。其他第三方材料及声明见 [THIRD_PARTY.md](THIRD_PARTY.md)。此源码仓库不包含 ONNX 模型，模型来源及再分发权需另行确认。
