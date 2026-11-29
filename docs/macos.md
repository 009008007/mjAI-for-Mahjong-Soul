> This guide describes the separate portable package, not the source repository.

# mjai — macOS setup

English · [简体中文](macos.zh-Hans.md) · [繁體中文](macos.zh-Hant.md)

mjai displays AI suggestions on Mahjong Soul's web page and offers opt-in autoplay, off by default. Requires **Apple Silicon Mac (M1 or later), macOS 14 or later and Google Chrome**. Intel Macs, Windows and Linux are not supported. The package includes the model, Python, ONNX Runtime, bridge and Chrome extension; normal use does not require Rust. Keep the whole folder together.

## Account and game-rule risks

**Autoplay and real-time AI assistance may violate the rules or terms of your Mahjong Soul server and may lead to restrictions, suspension, or a permanent account ban.** Check the current rules for your server and any tournament before installing or using mjai, and decide whether to accept that risk. Practice mode does not necessarily exempt an account from those rules. The [Japanese server's terms](https://mahjongsoul.com/terms_of_service) apply to Japan; other servers can have different terms. mjai is an independent project, not an official Mahjong Soul product.

**Chrome permission:** the extension declares `debugger` as a required permission at installation, even when autoplay is off. This is a powerful browser permission that can attach to and control tabs and access their data. The current implementation attaches to the game tab when trying the highlight-click fallback; Chrome may display a debugging banner. Review [Chrome's permissions documentation](https://developer.chrome.com/docs/extensions/reference/permissions-list) and install only an extension you trust. Unchecking autoplay does not revoke the extension permission; disable or remove the extension in Chrome to revoke its access.

## First-time setup

1. Copy the entire `mjAI_portable` folder to its intended location and double-click `Start-mjai.command`.
2. The launcher checks the environment and model. Choose **1**, then select a model or press Enter to use the last selection.
3. Follow the prompt to Chrome's extensions page, enable **Developer mode**, choose **Load unpacked**, and select this package's `extension` folder. Review the `debugger` permission described above.
4. Return to the launcher and press Enter. It tries to detect and save the extension ID; if detection fails, copy the ID from the extension card and paste it. Use the same Chrome profile for the game.
5. Leave the launcher running, open or refresh Mahjong Soul and start a four-player game. If the HUD is missing, see troubleshooting below.

Disable an older Mahjong Soul AI HUD extension to avoid duplicate overlays. Keep the obsolete `Majsoul Intercept v6` Tampermonkey script disabled: it redirects the game to an old server.

## Daily use, updates and stopping

Open the launcher and choose **1**. Choose **2** to update the extension ID or **3** to rerun environment checks. After moving the package or changing Chrome profiles, reload `extension` and update the ID if needed. After updating extension files, reload the extension in Chrome and refresh the game page. Press **Control–C** in the launcher to stop the bridge.

The ID and chosen model are saved locally in `.mjai-settings.json`. If port `23410` is already in use, close the other bridge first; the launcher will not stop it automatically. Finding the ID does not prove the game is connected: a suggestion requires live game-state data.

## Temporary autoplay and highlight fallback

Autoplay is **off by default**. Checking **Enable autoplay** in the HUD allows the extension to attempt game operations based on AI recommendations, normally after a random **1–3 second** delay; it can act sooner if time is short. Unchecking blocks later automated submissions, but an operation already sent cannot be recalled. Manual actions or recoverable errors do not necessarily clear the checkbox; uncheck it yourself to stop and watch the screen.

The extension tries to match riichi discards and multiple chi choices to currently available operations, including red fives. If a discard or win is unconfirmed, it may use Chrome `debugger` to click the current visible green outline and await a game event; it may click a tile a second time to confirm. Neither the highlight nor fallback is **guaranteed**: game updates, latency, missing state, misalignment or input failure can cause a wrong or missed operation or a timeout. A decision may be skipped if its state cannot be verified. If the HUD reports an unconfirmed action, take over and check the game state; do not rely on autoplay unattended. Keep the game tab and launcher open and the computer awake. Consider testing only where the server rules permit; practice mode does not guarantee freedom from account risk.

## HUD, suggestions and risk markers

A green outline can mark the recommended discard, action button or an identifiable native multi-choice chi option; an unidentifiable choice may not get a highlight. Positions are estimated; check the text and tiles too. If misaligned, choose **Adjust highlight**, align the yellow previews to the first hand tile and the rightmost action button, and finish adjustment.

Recommendation and danger displays have independent switches. Danger markers are off by default: red means estimated high risk and orange medium risk, based on opponents' riichi, open melds, discards and visible tiles. A dangerous recommendation keeps a green outline with a colored warning. Unmarked tiles, genbutsu and suji do not guarantee safety.

Drag the HUD title to move, use − / + to resize and ▾ to collapse; tile markers remain visible while collapsed. Reset position and size in the HUD. Use **語言 / 语言 / Language** for Traditional Chinese, Simplified Chinese or English, and select black-green, white or pastel pink-blue themes. Chrome saves these preferences.

## AI styles and intensity

- **Default** uses the original Mortal decision.
- **CallManiac** favors calls and isolated terminals/honors, checks plausible yaku routes and shanten, checks scoring waits near tenpai and takes a win first. Its conservative early-hand guard can miss valid yaku and cannot guarantee a future win.
- **SuperTurtle** favors safer-looking discards and discourages riichi and calls after opposing riichi or in late game.

Intensity ranges from 0 to 2, default 1. At 0 all styles use the original Mortal decision. Changes apply at the next decision. These are heuristic preferences and do not guarantee speed or safety.

## Choose or import a model

Choose launcher option **1**, select a model by number or press Enter for the last selection. Choose **A** to import: drag a self-contained ONNX file into the terminal and press Enter; **Q** returns. The launcher validates it and saves a copy under `model/imported/`, retaining existing models and remembering the choice. Only compatible self-contained Mortal v4 ONNX models are supported: `obs [1,1012,34]`, `mask [1,46]` → `q [1,46]`. If import fails, check the format, compatibility and file permissions.

## Troubleshooting

- **No HUD or suggestion:** keep the launcher running, enable this package's extension in the same Chrome profile and refresh the game. Use menu **2** if the ID changed.
- **Missing game state:** refresh to request reconnect history; if the game does not provide complete history or the state is unsupported, wait for a new round.
- **Misaligned highlight / autoplay does nothing:** uncheck autoplay and take over first. Calibrate as above and check the game tab, launcher and permissions. The fallback may still fail; do not assume a discard or win was sent.
- **Port in use:** stop the other mjai bridge before choosing **1** again; do not stop unrelated applications.
- **Game will not load:** check network access and disable obsolete intercept scripts; existing proxy settings can remain enabled.
- **Missing files / unsupported system:** extract the whole package again and inspect the launcher's checks. If macOS blocks a download, follow the system prompt for that file.

## Local data, technical details and licenses

The bridge listens on `127.0.0.1:23410` by default and restricts connections to the configured Chrome extension origin. The extension forwards game actions and recovery messages needed for suggestions, not login tokens; current-round history is held in memory for recovery. Consider this local data handling as well as the `debugger` permission above.

Developers can find Rust sources and `Cargo.lock` under `bridge/` and `Mortal/`. The original build used Rust/Cargo 1.99.0; rebuilding also needs Python development libraries and Cargo dependencies. The macOS package includes ONNX Runtime 1.22.0. The supplied model's provenance and redistribution rights have not been established; verify your rights before use or redistribution. Third-party notices accompany their components.
