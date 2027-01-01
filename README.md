# Bùi Huy Vũ (Leo Bui)

**Senior Mobile Systems Engineer**  
Ho Chi Minh City, Vietnam

[Email](mailto:huyvubui1609@gmail.com) · [LinkedIn](https://www.linkedin.com/in/vubuihuy/) · [GitHub](https://github.com/huyvubui1609)

I build Android systems, native bridges, and local-first mobile software. I care about isolation, verification, and small, measurable runtime paths.

## Core skills

| Area            | Skills                                                                              |
| --------------- | ----------------------------------------------------------------------------------- |
| Android         | Kotlin, Jetpack Compose, NDK/C++, JNI, AndroidX, Lifecycle                          |
| Native          | C++20, DirectByteBuffer, NEON, POSIX, StrongBox                                     |
| On-device AI    | LiteRT, Gemini Nano (ML Kit GenAI), tool-calling agents, prompt-injection defenses  |
| Agent tooling   | Model Context Protocol (MCP), Agent Skills, Gradle Tooling, OIDC Trusted Publishing |
| Mobile security | OWASP MASVS, MobSF, gitleaks, osv-scanner, Android Keystore                         |
| Networking      | WebRTC, BLE GATT, mDNS, Java NIO, ESC/POS, WebSocket                                |
| Cross-platform  | Flutter, Dart, Kotlin Multiplatform, Compose Multiplatform                          |

## Projects

### [NanoKernel Mobile](https://github.com/huyvubui1609/nanokernel_mobile)

A sandboxed Android Mini-App runtime and native bridge for super-app hosts.

- Runs each Mini-App from a separate `https://{label}.internal/` origin; cookie and storage isolation is covered by `CookieIsolationTest`.
- Verifies Ed25519-signed `.nap` packages in memory before extraction, blocks Zip Slip paths, and sets private `0700` directories.
- Uses a reflection-free JSON-RPC 2.0 handler, a three-stage permission broker, a three-entry LRU pool, and `onTrimMemory` eviction.
- Bridge round trip measured on a real Xiaomi phone: about 2.6 ms p50 natively and under 8 ms p50 end to end from JavaScript.
- Tested on six real devices from Android 10 to 16 (five on BrowserStack, one local). A Node.js/TypeScript CLI, `nanopack`, bundles and signs packages.

**Stack:** Kotlin, Android SDK, Ed25519, JSON-RPC 2.0, WebView, WebViewAssetLoader, Node.js, TypeScript

**License:** [PolyForm Noncommercial 1.0.0](https://github.com/huyvubui1609/nanokernel_mobile/blob/main/LICENSE), source-available

### [NeuroShield Core](https://github.com/huyvubui1609/neuroshield_core)

An Android SDK for on-device face detection, a tool-calling assistant that treats its model as untrusted, tamper checks with a hardware-backed key vault, and frame telemetry.

- Runs MediaPipe BlazeFace on LiteRT 2.5 through an opt-in adapter, reading camera frames in place with a NEON preprocessor. Measured on a real POCO X7 Pro: about 1.5 ms p50 on the CPU and 5.8 ms on the GPU, with the face box matching MediaPipe's reference at IoU 0.90.
- Runs a finance assistant on Gemini Nano on the device, with the Gemini API as the fallback. Every tool call passes an integrity gate and a tool policy; in a 24-prompt evaluation no injected instruction moved money (Gemini Nano 19 of 24 prompts passed, Gemini API 24 of 24).
- Gates CI with gitleaks, osv-scanner and a MobSF scan, and maps the controls to OWASP MASVS. The dependency scan caught a vulnerable Guava that LiteRT brings in.
- Inspects `/proc/self/maps` and `/proc/self/status` in C++ and keeps AES-GCM keys in Android StrongBox or the TEE.

**Stack:** Kotlin 2.3, C++20, Android NDK, LiteRT, ML Kit GenAI (Gemini Nano), Gemini API, Jetpack Compose, GitHub Actions

**License:** [PolyForm Noncommercial 1.0.0](https://github.com/huyvubui1609/neuroshield_core/blob/main/LICENSE), source-available

### [Android Agent Kit & android-test-mcp](https://github.com/huyvubui1609/android-agent-kit)

Agent skills, workflows, and an MCP server for Android development with AI coding agents (Kiro, Claude Code, Cursor, Codex, Gemini CLI).

- Published on npm as [`@huyvubui1609/android-test-mcp`](https://www.npmjs.com/package/@huyvubui1609/android-test-mcp) with tokenless OIDC Trusted Publishing and Sigstore provenance.
- Runs Android unit tests and measures line/branch coverage via Gradle in a single invocation, narrowing JUnit XML in memory to eliminate redundant build overhead.
- Parses compiler errors, stack traces, test conventions, and mutant survival for test suites across multi-module and multi-flavor Android/JVM projects.
- Evaluated against real Android repositories (Now in Android, architecture-samples, neuroshield-core) with 311 unit tests and 30 real-Gradle integration tests.

**Stack:** TypeScript, Node.js, Model Context Protocol (MCP), Gradle, Kotlin/Java, Kover, JaCoCo, GitHub Actions OIDC

**License:** [Apache-2.0](https://github.com/huyvubui1609/android-agent-kit/blob/main/LICENSE), open-source

### [VirtualHub](https://github.com/huyvubui1609/virtualhub)

A cross-platform virtual POS peripheral and ESC/POS protocol emulator for Android, desktop and iOS.

- Exposes RAW TCP on port 9100 and WebSocket on port 9101, with mDNS discovery.
- Uses a Channel Actor and Mutex queue to serialize concurrent driver commands.
- Shares the ESC/POS core and driver SDK across Android (Compose) and iOS (SwiftUI); iOS unit and UI tests run on the simulator in CI, with Bonjour discovery and socket printing verified against local and stub printers.
- Includes a headless Skia CLI that compares rendered receipts by SSIM with a 0.95 threshold.

**Stack:** Kotlin 2.0, Kotlin Multiplatform (core + driver SDK: Android + iOS), Compose Desktop, SwiftUI, Java NIO, POSIX Sockets, mDNS/Bonjour, Skia, Android API 24+

**License:** [PolyForm Noncommercial 1.0.0](https://github.com/huyvubui1609/virtualhub/blob/main/LICENSE), source-available

### [OpenSentinel](https://github.com/huyvubui1609/opensentinel)

An edge surveillance and command-center project for Android, Windows, and web.

- Streams WebRTC P2P video from an Android edge node to a local command station.
- Uses mDNS and BLE for discovery and pairing, with local Drift storage and 77 passing unit and widget tests.
- Runs a four-stage quality and security gate before commit or push.

**Stack:** Flutter, Dart, WebRTC, WebSocket, mDNS, BLE GATT, Drift, Dart Isolates

**License:** [PolyForm Noncommercial 1.0.0](https://github.com/huyvubui1609/opensentinel/blob/main/LICENSE), source-available

### [White-Label Store Platform](https://github.com/huyvubui1609/whitelabel_store)

An offline-first, multi-tenant retail and POS platform for Android, iOS, web, Windows, and macOS.

- Uses Drift/SQLite locally and Supabase/Postgres with ordered row locks for online transactions.
- Generates VietQR payments and ESC/POS receipts, with 44 passing tests.
- Routes customer storefront and merchant POS views by platform.

**Stack:** Flutter, Dart, Drift, SQLite, Supabase, Riverpod, VietQR, ESC/POS

**License:** [PolyForm Noncommercial 1.0.0](https://github.com/huyvubui1609/whitelabel_store/blob/main/LICENSE), source-available

### Other

[MovieList](https://github.com/huyvubui1609/MovieList): Kotlin and Compose movie browsing app with TMDB search, details, Room caching, Retrofit, Hilt, and offline support.

[debloat-tv](https://github.com/huyvubui1609/debloat-tv): Lightweight Android TV optimization and package debloater utility for low-spec smart devices. Java, GPL-3.0.

## How I work

- Work on trunk and pass tests, lint, and security checks before each commit.
- Verify device behavior on real hardware, not only emulators.
- Keep implementation small and measure the runtime path.
