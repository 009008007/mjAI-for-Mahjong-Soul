# mjai

English · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md)

mjai is a Mahjong Soul assistant. A Chrome extension observes supported game messages, a local Rust bridge maintains game state, and a Mortal v4 ONNX model provides suggestions. The HUD also offers opt-in autoplay.

This folder is a **source package**. It does not contain a model, ONNX Runtime,
Python, a built bridge, Chrome profile data or saved extension IDs. A separate
portable package is intended for end users; see its setup guide.
The macOS launcher source and [macOS package guide](docs/macos.md) are included;
the launcher needs the separately supplied model and runtime files.

## Account and game-rule risks

**Autoplay and real-time AI assistance may violate the rules or terms of your Mahjong Soul server and may lead to restrictions, suspension, or a permanent account ban.** Check the current rules for your server and any tournament before installing or using mjai, and decide whether to accept that risk. Practice mode does not necessarily exempt an account from those rules. The [Japanese server's terms](https://mahjongsoul.com/terms_of_service) apply to Japan; other servers can have different terms. mjai is an independent project, not an official Mahjong Soul product.

**Chrome permission:** the extension declares `debugger` as a required permission at installation, even when autoplay is off. This is a powerful browser permission that can attach to and control tabs and access their data. The current implementation attaches to the game tab when trying the highlight-click fallback; Chrome may display a debugging banner. Review [Chrome's permissions documentation](https://developer.chrome.com/docs/extensions/reference/permissions-list) and install only an extension you trust. Unchecking autoplay does not revoke the extension permission; disable or remove the extension in Chrome to revoke its access.

## Download and play

Download the macOS or Windows portable package from the repository Releases page after a release is published. Extract the entire folder, then double-click `Start-mjai.command` on macOS or `Start-mjai.bat` on Windows. Choose **1** and select a model or import an ONNX file by dragging it into the terminal. Follow the Chrome extension prompts. Rust commands below are for developers building from source.

The source-code ZIP does not contain the bundled model, bridge or runtime.

## Features

- Suggestions and green highlights, including exact native chi selections when identifiable.
- Opt-in autoplay with a 1–3 second delay, riichi discard selection and an attempted highlight fallback with game-event checks.
- Optional red and orange warnings for high- and medium-risk tiles based on riichi, open melds and late-round discards, independently configurable from the recommendation highlight.
- Black-green, white, and pastel pink-blue HUD themes, with saved position, scale and collapse state.
- Default Mortal, CallManiac and SuperTurtle styles, with adjustable intensity.
- Switch the HUD between Traditional Chinese, Simplified Chinese and English.
- Four-player game state tracking and reconnect recovery for supported messages.

CallManiac checks for plausible open-hand yaku routes; its early-hand guard is
conservative and cannot guarantee a future win. Suji is a risk estimate, not a
guarantee of safety. Highlight positions are estimated and may need adjustment.

## Autoplay, model import and troubleshooting

Autoplay is **off by default**. When checked in the HUD, the extension can send game operations based on the AI recommendation, normally after a random 1–3 second delay. If time is short, it may act sooner. Uncheck it to block later automated submissions; a game operation already sent cannot be recalled. Manual play or recoverable errors do not necessarily clear the checkbox. Keep the game tab and launcher open and the computer awake.

The extension attempts to match riichi discards and chi choices, including red fives, to available game operations. When a discard or win is unconfirmed, it may attempt a click on the visible highlight and observe game events; this fallback can fail or be skipped. Game updates, incomplete state, latency, incorrectly aligned highlights and input failures can cause incorrect or missed actions. Multiple-choice highlights are shown only when a choice can be identified; do not assume every choice or result is confirmed. If you see an unconfirmed action, take over manually and check the game state.

For portable packages choose launcher option **1**, select a model or choose **A** and drag a self-contained Mortal v4 ONNX file into the terminal. It is validated and copied to `model/imported/`; existing models are retained. The model interface is `obs [1,1012,34]`, `mask [1,46]` → `q [1,46]`.

If the HUD is missing, check that the launcher is running, that the correct extension is enabled in the same Chrome profile, and reload the game. If the game state is incomplete, reload to request recovery or wait for a new round. If port `23410` is occupied, stop the other mjai bridge. Reload the extension and game page after updating extension files. For complete instructions, see the [macOS guide](docs/macos.md) and [Windows guide](docs/windows.en.md).

## Developer build and test on macOS

The source was tested on Apple Silicon macOS with Rust/Cargo 1.99 and Python
3.8 development libraries. A Rust toolchain, Python headers and Cargo
dependencies are needed. The model and ONNX Runtime are needed for actual
inference; their absence does not prevent source-only tests.

1. Install Rust and a compatible Python 3.8 development installation.
2. From the project folder, build and run the tests:

   ```sh
   export PYO3_PYTHON=/path/to/python3.8
   cargo test --locked --manifest-path bridge/Cargo.toml
   cargo build --locked --manifest-path bridge/Cargo.toml
   node --test extension/tests/*.test.cjs
   ```

3. Supply a compatible Mortal v4 ONNX model and a compatible ONNX Runtime
   dynamic library. The model must accept `obs` and `mask` and produce `q`
   with 46 actions. Only use files you are entitled to use.
4. Load `extension/` through Chrome's **Extensions → Developer mode → Load
   unpacked**, and copy its extension ID.
5. Start the bridge, replacing the paths and ID below:

   ```sh
   export ORT_DYLIB_PATH=/path/to/libonnxruntime.dylib
   bridge/target/debug/majsoul-bridge-server \
     --model /path/to/model.onnx \
     --allow-origin chrome-extension://YOUR_EXTENSION_ID
   ```

6. Leave the bridge running, reload a supported game page and start a
   four-player game. Select a style and intensity in the HUD. Press Control-C
   in the bridge terminal to stop it.

## Windows

The Windows launcher source is in `windows/`; the [Windows package guide](docs/windows.md)
describes the separately assembled end-user bundle. The Windows binary was
cross-compiled but has not yet been tested on Windows.

To build from source on Windows x64, install Rust, Visual Studio C++ build
tools, and 64-bit Python 3.8 with its development libraries. From PowerShell:

```powershell
$env:PYO3_PYTHON = (Get-Command python).Source
cargo test --locked --manifest-path bridge/Cargo.toml
cargo build --release --locked --manifest-path bridge/Cargo.toml
```

Actual inference also requires the compatible ONNX Runtime DLL, the Python DLL,
and a Mortal v4 ONNX model. Supply these separately and configure
`ORT_DYLIB_PATH`; set `--allow-origin chrome-extension://YOUR_EXTENSION_ID`
when starting the bridge. A macOS executable cannot run on Windows.

## Privacy and local files

The bridge listens on loopback by default and restricts browser connections to
the configured extension origin. The extension forwards game-state traffic
needed for recommendations; it does not forward login tokens. Current-round
history is retained in memory for recovery. Local settings, browser profiles,
model weights, runtimes and build outputs are excluded from the source package.

## License and attribution

The project's original source code is licensed under **AGPL-3.0-or-later**;
see [LICENSE](LICENSE). The included Mortal code also uses AGPL-3.0-or-later.
See [THIRD_PARTY.md](THIRD_PARTY.md) for third-party materials and their notices.
The ONNX model is not included in this source repository; verify its origin and
redistribution rights separately.
