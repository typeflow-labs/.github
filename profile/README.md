# TypeFlow Labs

On-device adaptive text input and low-latency language models for mobile and embedded operating systems.

TypeFlow Labs develops offline typing software that adapts directly on the user's device without sending keystrokes, dictionary entries, or usage telemetry to external servers.

## Repositories

| Repository | Description | License |
| :--- | :--- | :--- |
| [**typeflow**](https://github.com/typeflow-labs/typeflow) | Android keyboard client (`RU + EN`) with offline swipe decoding, live on-device adaptation, and Clipboard 2.0. | `GPL-3.0` |
| [**typeflow-sdk**](https://github.com/typeflow-labs/typeflow-sdk) | Embeddable `C99 / C++17` on-device adaptive input engine (`libneuralime_core`), platform adapters (Android NDK, HarmonyOS NEXT `N-API`, Aurora OS `Qt/Maliit`), and benchmarks. | Commercial OEM |

## Latest Android Build

- **Direct APK (`arm64-v8a`, Android 7.0+)**: [`TypeFlow_arm64.apk`](https://github.com/typeflow-labs/typeflow/releases/latest/download/TypeFlow_arm64.apk)
- **Auto-updates via Obtainium**: point Obtainium to `https://github.com/typeflow-labs/typeflow` to receive new releases automatically.

## Engineering Principles

- **Zero network egress**: no `INTERNET` permission in the keyboard app and zero network sockets in the native `C99 / C++17` core.
- **Test-time on-device learning (`Ada-LoRA-TTT`)**: fast rank-decomposed weights and motor-offset calibration adapt locally to personal vocabulary, Russian/Slavic case inflections, and thumb posture within 1–2 inputs.
- **Cross-update continuity (`NUP6`)**: learned personal weights rescale orthogonally across base model updates instead of resetting on firmware or app upgrades.
