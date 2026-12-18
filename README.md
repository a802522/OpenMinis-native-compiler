# OpenMinis native compiler v0.4 (no SDK build)

Reproducible GitHub Actions build of the OpenMinis native compiler v0.4 source checkpoint on the exact OpenMinis baseline commit `91901db77349579890c2449d607a19e93caf5274`.

The checkpoint zip is stored in `shards/` and reassembled and SHA-256 verified in CI (`6484e18d670dc34a30354b8b920bc0c44cb25a6154a80bd1b730706efe9bcd39`). CI clones the baseline with submodules, applies the checkpoint patch with one minimal Swift syntax fix: the patch inserts `#if os(iOS)`/`#endif` inside a string-concatenation expression in `AIChatViewModel+SystemPrompt.swift`, which Swift rejects (`unary operator cannot be separated from its operand`); CI removes only those two conditional lines and keeps the prompt text, provisions the pinned native compiler toolchain with Logos, builds the upstream native dependencies in order, and builds the Minis app with `MINIS_NATIVE_COMPILER_ENABLED=YES` and `MINIS_NATIVE_LOGOS_ENABLED=YES`.

No iPhoneOS SDK is embedded. The resulting unsigned IPA can be used to test app launch and compiler status only; without an SDK it cannot actually compile on device. CI asserts the compiler frameworks and Logos/Perl resources are present, the manifest reports no SDK versions, and no `NativeCompiler/SDK` directory exists before packaging.

CI runs on the `xcode-27` runner image because the upstream baseline uses the iOS 27 SwiftUI `ToolbarItemVisibilityPriority` API, which the Xcode 26.6 / iOS 26.5 SDK on `macos-26` does not provide.
