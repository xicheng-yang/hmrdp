# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

HMRDP — an open-source RDP client for HarmonyOS / OpenHarmony (bundle `com.d2ssoft.hmrdp`), targeting phone, tablet and 2in1 (PC). ArkTS/ArkUI front end, a C++ NAPI module (`libhmrdp.so`) wrapping a statically linked FreeRDP 3.x core. Code comments, commit messages, UI strings and docs are in Chinese; commits follow `type(scope): 描述` (e.g. `fix(session): ...`, `feat(input): ...`).

## Build

There is no test suite and no lint command. Verification means building the HAP and running on a real device (arm64-v8a only; no emulator/x86 ABI).

All builds go through the toolchain bundled with DevEco Studio (node, JBR, hvigor, OHOS SDK). The shell scripts hardcode the macOS install path `/Applications/DevEco-Studio.app/Contents`; the `.bat` scripts use `DEVECO_HOME` (default `C:\Program Files\Huawei\DevEco Studio`). On a machine without DevEco Studio (e.g. plain Linux) the HAP cannot be built.

```bash
scripts/build_hap.sh [debug|release]   # unsigned HAP -> entry/build/default/outputs/default/
scripts\build_hap.bat [debug|release]  # Windows equivalent
scripts\install_and_log.bat [nolog]    # hdc install signed HAP + tail filtered hilog (Windows)
scripts/build_release_app.sh           # signed release .app for AppGallery; needs signing.local.json5
```

Device logs: `hdc shell "hilog | grep HMRDP"` — both ArkTS and native (`hm_log.h`, FreeRDP WLog) log under the tag `HMRDP`.

Signing: `build-profile.json5` is committed with `"signingConfigs": []`. `build_release_app.sh` temporarily injects `signing.local.json5` (gitignored; see `signing.local.json5.example`) and restores the file on exit. Never commit signing material or a populated `signingConfigs`.

### Third-party libs (OpenSSL + FreeRDP)

```bash
cd third_party && ./build_all.sh       # needs cmake + ninja; OHOS_NATIVE_SDK overrides the SDK path
```

- Versions are pinned in `third_party/env.sh`. Sources are downloaded to `third_party/src/`, built in `third_party/build/` (both gitignored), installed to `third_party/prebuilt/arm64-v8a/`.
- `prebuilt/arm64-v8a/include/` and `lib/*.a` **are committed** so the app builds on machines that can't run the cross-compile (Windows). If you change anything that affects the FreeRDP build (patches, `h264_ohos.c`, CMake flags, versions), the prebuilt `.a`/headers must be rebuilt and committed too. A `.freerdp-<ver>.done` stamp in the prebuilt dir skips rebuilds — delete it to force one.
- `third_party/freerdp_ohos/h264_ohos.c` is the H.264 hardware-decode subsystem (OH_VideoDecoder / AVCodec). It is not compiled in this repo's CMake: `build_freerdp.sh` copies it into the FreeRDP tree and `patches/freerdp/*.patch` register it (`WITH_OHOS_CODEC`). Its AVCodec symbols are resolved when `libhmrdp.so` is linked, which is why `entry/src/main/cpp/CMakeLists.txt` links `libnative_media_*.so`. Static lib link order there is significant.

## Architecture

### Layers

```
ArkTS pages (entry/src/main/ets)
   │  import hmrdp from 'libhmrdp.so'   — API contract: cpp/types/libhmrdp/Index.d.ts
   ▼
napi_init.cpp     NAPI exports, XComponent surface/touch/mouse/key callbacks, key interceptor,
                  threadsafe functions back to JS
   ├─ input_mapper.cpp   TouchMapper gesture state machine (direct-touch vs trackpad mode),
   │                     OHOS keycode → PS/2 scancode
   └─ rdp_session.cpp    RdpSession: FreeRDP instance + event-loop thread, frame present to
                         OHNativeWindow, cursor overlay, clipboard, disp resize, auto-reconnect
```

When adding or changing a native export, update three places together: the `Init` property table in `napi_init.cpp`, `types/libhmrdp/Index.d.ts`, and the ArkTS caller.

### One native session per process

`napi_init.cpp` holds a single global `g_session` (plus global window, TSFNs and input state). Multiple simultaneous sessions are achieved by process isolation, not by multiple native sessions:

- **Phone/tablet**: `Index` pushes `SessionPage` onto its `NavPathStack` — the session runs inside `EntryAbility`.
- **PC/2in1** (`isPcDevice()` in `model/DeviceKit.ets`): `Index` starts `SessionAbility` with connection params in `want.parameters`. It is `launchType: specified` + `isolationProcess: true`; `stage/AppStage.ets` returns a `session_<host>_<port>` key from `onAcceptWant`/`onNewProcessRequest`, so each remote PC gets exactly one window in its own process, and re-opening the same PC just raises the existing window. `SessionAbility` puts `SessionParams` in `LocalStorage`; `pages/SessionHost.ets` hosts the same `SessionPage`.
- Because session processes are invisible to `getRunningProcessInformation()`, the main window discovers live sessions via a common-event probe/reply (`model/SessionProbe.ets`), used to confirm before closing the main window.

`SessionPage.ets` (~2000 lines) therefore must work in both hosting modes; `SessionParams.standalone` distinguishes them (disconnect = close window when standalone).

### Threading in the native layer

- The RDP thread (`RdpSession::ThreadMain` / `RunEventLoop`) owns the FreeRDP instance. Input from any thread is queued (`PushInput`) and drained on the RDP thread; resize, clipboard advertise and display-update requests are likewise set as pending flags and applied there.
- With GFX enabled, drdynvc runs async: `EndPaint` (`MarkDirty`) and `DesktopResize` (`ResizeGdi`) fire on the drdynvc thread, not the RDP thread. `ResizeGdi` and `PresentFrame` are mutually exclusive via `windowMutex_` (freed `primary_buffer` otherwise).
- Callbacks into ArkTS (state, cert, clipboard, hotkey, view-pan) go through `napi_threadsafe_function`s. The cert callback blocks the RDP thread until `respondCert()` (120 s timeout = reject).
- Session state values shared with ArkTS: 0 connecting, 1 connected, 2 disconnected, 3 reconnecting (`SessionState` in `rdp_session.h`).

### Input quirks worth knowing

- Once the XComponent has native rendering attached, ArkUI `onTouch` receives nothing — all touch handling lives in native `TouchMapper`. ArkTS polls `getTouchHold()` (every 40 ms) to draw the long-press ring; that same poll drives `TouchMapper::Tick`, which flushes the deferred tap in trackpad mode, so the polling must keep running during a session.
- In trackpad mode the remote cursor isn't part of the framebuffer; `RdpSession` composites the pointer shape locally in `PresentFrame` (`SetCursorOverlay`).
- On PC, physical keyboard capture uses `OH_Input_AddKeyEventInterceptor`, which needs the restricted permission `ohos.permission.INTERCEPT_INPUT_EVENT`; without it `setKeyInterception` returns false and the app degrades gracefully. The interceptor swallows system shortcuts, hence the locally consumed "return to desktop" hotkey (`setDesktopHotkey`).
- Do not log individual keystrokes to hilog.

### Persistence (ArkTS `model/`)

`PCStore`, `AccountStore`, `SettingsStore`, `CertStore` use `@kit.ArkData` preferences; passwords live only in Asset Store Kit (`asset`), keyed by account id. Preferences are cached in memory per process — relevant because PC sessions run in separate processes (`scripts/reset_guide.bat` force-stops the app before deleting the prefs file for this reason).

## Docs

- `docs/GETTING_STARTED.md` — build, signing/install, Windows host setup, gesture reference, troubleshooting.
- `docs/APPGALLERY_CHECKLIST.md`, `docs/PRIVACY_POLICY.md` — store submission materials.
