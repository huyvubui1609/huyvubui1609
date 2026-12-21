# Bùi Huy Vũ (Leo Bui)

<p align="left">
  <strong>Senior / Staff Mobile Platform & Systems Engineer</strong><br/>
  <em>On-Device AI Runtimes • Android NDK/C++ Platform • Hardware Protocols & Emulation • Offline-First Resilient Systems</em>
</p>

<p align="left">
  📍 Ho Chi Minh City, Vietnam &nbsp;•&nbsp; 
  ✉️ <a href="mailto:huyvubui1609@gmail.com">huyvubui1609@gmail.com</a> &nbsp;•&nbsp; 
  💼 <a href="https://linkedin.com">LinkedIn</a>
</p>

---

### ⚡ Architectural Philosophy & Core Competencies

Specializing in high-throughput, resource-constrained mobile and edge software—bridging low-level systems programming (NDK/C++, Java NIO, Hardware Protocols) with modern reactive UI and robust offline-first distributed architectures.

```
┌─────────────────────────────────────────────────────────────────────────────────────────────┐
│                                  Core Engineering Domains                                   │
├──────────────────────────┬──────────────────────────┬───────────────────────────────────────┤
│ Systems & Native NDK     │ Edge AI & Hardware Media │ Hardware Protocols & POS Infra        │
├──────────────────────────┼──────────────────────────┼───────────────────────────────────────┤
│ • Modern C++20 / NDK     │ • Heterogeneous Silicon  │ • Epson ESC/POS Byte-Level Standard   │
│ • DirectByteBuffer Bus   │   (CPU NEON / GPU / NPU) │ • Non-blocking Java NIO Socket Engine │
│ • StrongBox TEE Keystore │ • LiteRT & ONNX Runtime  │ • Compose Multiplatform 2D Roll Canvas│
│ • Kernel /proc Anti-Hook │ • WebRTC Video Streaming │ • Drift SQLite Concurrency & Deadlock │
│ • JankStats Telemetry    │ • CameraX & BLE GATT     │ • Automated SSIM Pixel CI Gate        │
└──────────────────────────┴──────────────────────────┴───────────────────────────────────────┘
```

---

### 🛡️ Flagship Open-Source Architecture Systems

#### 1. [NeuroShield Core](https://github.com/huyvubui1609/neuroshield_core)
> **Production-Grade Native Android Infrastructure SDK: Heterogeneous On-Device AI (LiteRT/ONNX), Hardware-Rooted Security & Zero-Overhead Telemetry**
- **Target Domains:** On-Device AI Runtimes, Mobile Platform Core, Security & Telemetry *(Qualcomm, Axon, Zalo, MoMo)*.
- **Core Tech Stack:** Android NDK (C++20), Kotlin 2.0 (K2), Google LiteRT / ONNX Runtime, Android Keystore StrongBox, Jetpack Compose.
- **Architectural Invariants:**
  - **Zero-Copy Pipeline:** Direct off-heap frame transfer via `DirectByteBuffer` between camera acquisition and inference providers.
  - **Kernel-Level Anti-Tamper:** Kernel memory map inspector (`/proc/self/maps`) detecting dynamic instrumentation frameworks (Frida, Xposed, Substrate).
  - **Non-Intrusive Telemetry:** Sub-16ms frame drop watchdog using AndroidX `JankStats` with zero UI-thread reflection overhead.

#### 2. [VirtualHub](https://github.com/huyvubui1609/virtualhub)
> **Open-Source, Cross-Platform Virtual Hardware Peripheral, POS Protocol Mocking Engine & Universal Driver SDK**
- **Target Domains:** Peripheral Hardware Interop, Protocol Emulation, CI/CD Visual Gates, POS SaaS *(Motorola Solutions, EPOS, ANDPAD, Zalo)*.
- **Core Tech Stack:** Kotlin 2.0, Compose Multiplatform (Desktop & Web), Java NIO TCP (`:9100`), WebSocket (`:9101`), mDNS, Skia 2D, Pure Kotlin Driver SDK.
- **Architectural Invariants:**
  - **Zero-Cloud Hardware Mocking:** Full Epson ESC/POS raster bit-image protocol emulation with mechanical audio synthesis and 1-click fault injection (Paper Out, Cover Open via `DLE EOT`).
  - **Atomic Coroutine Driver SDK:** Channel Actor + Mutex queue serialization preventing interleaved wire corruption across concurrent coroutines.
  - **Headless Visual CI Gate:** Headless Skia receipt rendering CLI enforcing Structural Similarity Index Measure (SSIM) pixel gates in cloud CI/CD pipelines.

#### 3. [OpenSentinel](https://github.com/huyvubui1609/opensentinel)
> **Open-Source Edge Surveillance & Mission Control Platform (Android, Windows Desktop & Web)**
- **Target Domains:** Edge Surveillance, Mission Control, Video Ingestion & Telemetry *(Motorola Solutions, Axon, ANDPAD)*.
- **Core Tech Stack:** Flutter (Dart), WebRTC, Bluetooth Low Energy (BLE GATT), Background Isolates, Hive.
- **Architectural Invariants:**
  - Sub-second latency live video relay directly coupled with edge camera feeds and bi-directional telemetry.
  - Cross-platform shared architecture executing identical domain logic across Mobile, Windows Desktop, and Web.

#### 4. [White-Label Store Platform](https://github.com/huyvubui1609/whitelabel_store)
> **Enterprise-Grade Offline-First Multi-Tenant POS Retail Engine: Drift SQLite, Supabase Realtime, Deadlock-Free Atomic Concurrency & VietQR**
- **Target Domains:** Enterprise Retail, Smart POS, High-Concurrency Transaction Engines *(EPOS, HCLTech, Qualgo)*.
- **Core Tech Stack:** Flutter, Drift (SQLite), Supabase Postgres, Atomic Transaction State Machine.
- **Architectural Invariants:**
  - Deadlock-free local state machine handling burst traffic and simulated flash-sale race conditions.
  - Offline mutation queue with bidirectional sync, automatic conflict resolution, and dynamic white-label theme token resolution.

---

### 🛠️ Production Standards & Engineering Bar
- **Trunk-Based Development:** Every commit passes a mandatory 4-step quality gate: Static Analysis $\rightarrow$ 100% Test Pass $\rightarrow$ Security Audit (Zero Secret Leaks) $\rightarrow$ Performance Review.
- **Measurable Observability:** Systems prioritize deterministic behavior, minimal allocations on the hot path, and zero unhandled edge states.
- **Pragmatic Simplicity:** Strict adherence to clean architecture and YAGNI—every line of code serves a verified production invariant.
