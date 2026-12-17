# OpenMinis native compiler v0.3 (no SDK build)

Reproducible GitHub Actions build of the OpenMinis native compiler v0.3 source checkpoint on the exact OpenMinis baseline commit `91901db77349579890c2449d607a19e93caf5274`.

The checkpoint zip is stored in `shards/` and reassembled and SHA-256 verified in CI (`9ac187ee39dbfa1872a27bc52edfad0a92a82a6cfa90692b9bdf88315edbd650`). CI clones the baseline with submodules, applies the checkpoint patch unchanged, provisions the pinned native compiler toolchain with Logos, builds the upstream native dependencies in order, and builds the Minis app with `MINIS_NATIVE_COMPILER_ENABLED=YES` and `MINIS_NATIVE_LOGOS_ENABLED=YES`.

No iPhoneOS SDK is embedded. The resulting unsigned IPA can be used to test app launch and compiler status only; without an SDK it cannot actually compile on device. CI asserts the compiler frameworks and Logos/Perl resources are present, the manifest reports no SDK versions, and no `NativeCompiler/SDK` directory exists before packaging.
