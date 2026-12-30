# TypeFlow Labs

On-device adaptive text input, biomechanically invariant gesture decoding, and low-latency language models for mobile and embedded operating systems.

TypeFlow Labs develops offline typing software (`v1.9.0`) that learns and adapts directly on the user's device without sending keystrokes, clipboard items, dictionary entries, or usage telemetry to external servers.

## Public Repositories (`v1.9.0`)

| Repository | Role & Architecture | License |
| :--- | :--- | :--- |
| [**typeflow**](https://github.com/typeflow-labs/typeflow) | Public B2C Android keyboard client (`com.typeflow.keyboard`, `RU + EN`, One UI 9 Dark) with **Clipboard 3.0**, standalone open-source JNI build stub, signed production APK releases, and Obtainium auto-update feed. | `GPL-3.0-only` |
| [**typeflow-sdk**](https://github.com/typeflow-labs/typeflow-sdk) | Public B2B/OEM `C99` ABI contract (`libneuralime_core`, `ABI 0x00010900`), deterministic `Topo90` & `28x8` curve feature extractors, strict `CC0` commercial guard (`strict_commercial_cc0`), OS adapters (Android NDK, HarmonyOS NEXT `N-API`, Aurora OS `Qt/Maliit`), and SBOM manifest. | Commercial OEM (`0% GPL`) |

## Latest Android Release (`v1.9.0`)

- **Direct APK (`arm64-v8a`, Android 7.0+)**: [`TypeFlow_arm64.apk`](https://github.com/typeflow-labs/typeflow/releases/latest/download/TypeFlow_arm64.apk)
- **Auto-updates via [Obtainium](https://github.com/ImranR98/Obtainium)**: point Obtainium to `https://github.com/typeflow-labs/typeflow` for one-tap verified updates.

## `v1.9.0` Engineering & Benchmark Highlights

- **Zero network egress**: `0` `android.permission.INTERNET` entries in the merged Android manifest and `0` network sockets in the native `C99 / C++17` core.
- **Topological continuous-time swipe (`Topo90 + SwipeCurveTopoAE`)**: 90-channel biomechanical swipe representation paired with a `140 KB` Stage-2 curve topology autoencoder (`SwipeCurveTopoAE`) and continuous-time `Liquid CfC` decoding.
- **Live on-device continual learning (`Ada-LoRA-TTT` + `Motor-TTT` + `NUP6`)**: rank-decomposed fast weights and per-finger spatial offsets adapt locally within 1–2 commits (`~20 ms`, instant `Backspace` rollback, `11/11` `SSS-Bench` continual-learning suites passed) and preserve user memory across model upgrades via orthogonal `NUP6` capsules.
- **Clipboard 3.0**: `<0.5s` `MediaStore` screenshot chips, RAM-only masked sensitive clips (`EXTRA_IS_SENSITIVE`), auto-expiring 2FA/OTP codes, semantic action chips, and 1-tap offline tracking-parameter sanitization (`utm_*`, `fbclid`, `gclid`, `yclid`, `igshid`).
- **Verified `v1.9.0` evaluation suites**:
  - **Paired Google Gboard 15.1 suite (`369` cases)**: **`314 / 369`** (`85.10%`) exact commit accuracy with **`0.0%` false-positive corruption** (`FPR`) on valid dictionary and conversational/IT slang terms.
  - **External multi-corpus stress suite (`4,080` cases)**: **`3,338 / 4,080`** (`81.81%`) combined real-world tap (`2,030 / 2,580`) and physical human swipe — **`1,308 / 1,500` (`87.20%`) Swipe Top-1** and **`1,386 / 1,500` (`92.40%`) Swipe Top-3** across `NeuroSwipe` (`RU`) and `FUTO` (`EN`).
