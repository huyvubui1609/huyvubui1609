# Bùi Huy Vũ (Leo Bui)

<p align="left">
  <strong>Senior / Staff Mobile Platform & Systems Engineer</strong><br/>
  <em>On-Device AI Runtimes • Android Platform & Native NDK/C++ • High-Concurrency & Offline-First Architectures</em>
</p>

<p align="left">
  📍 Ho Chi Minh City, Vietnam &nbsp;•&nbsp; 
  ✉️ <a href="mailto:huyvubui1609@gmail.com">huyvubui1609@gmail.com</a> &nbsp;•&nbsp; 
  💼 <a href="https://www.linkedin.com/in/vubuihuy/">LinkedIn</a>
</p>

---

### ⚡ Architectural Philosophy & Core Competencies

Specializing in engineering high-throughput, resource-constrained mobile software, bridging native systems programming with modern application architectures.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Core Engineering Domains                           │
├──────────────────────────┬──────────────────────────┬───────────────────────┤
│ Systems & Native NDK     │ On-Device AI & Media     │ Offline-First & Infra │
├──────────────────────────┼──────────────────────────┼───────────────────────┤
│ • Modern C++20 / NDK     │ • Heterogeneous Silicon  │ • Drift SQLite Engine │
│ • DirectByteBuffer       │   (CPU NEON / GPU / NPU) │ • Deadlock-Free ACID  │
│ • StrongBox / Keystore   │ • LiteRT & ONNX Runtime  │ • Local Mutation Queue│
│ • Kernel /proc Tamper    │ • WebRTC Video Relay     │ • ESC/POS / BLE GATT  │
│ • JankStats Telemetry    │ • CameraX / ExoPlayer    │ • Hermetic CI Quality │
└──────────────────────────┴──────────────────────────┴───────────────────────┘
```

---

### 🛡️ Flagship Architecture Systems

#### 1. [NeuroShield Core](https://github.com/huyvubui1609/neuroshield_core)
> **Production-Grade Native Android Infrastructure SDK: Heterogeneous On-Device AI (LiteRT/ONNX), Hardware-Rooted Security & Zero-Overhead Telemetry**
- **Domain:** On-Device AI Systems & Mobile Platform Core (Tailored for Qualcomm, Axon, Zalo, MoMo).
- **Core Stack:** Android NDK (C++20), Kotlin 2.0 (K2), Google LiteRT / ONNX Runtime, Android Keystore, Jetpack Compose.
- **Architectural Highlights:**
  - **Zero-Copy Memory Bus:** Direct off-heap transfer via `DirectByteBuffer` between camera acquisition and neural inference providers.
  - **Hardware-Rooted Security:** Hardware Security Module (StrongBox / TEE) backed encryption + kernel memory map inspection (`/proc/self/maps`) detecting dynamic hooks (Frida, Xposed).
  - **Non-Intrusive Telemetry:** Sub-16ms jank tracking using AndroidX `JankStats` without reflection or lock contention.

#### 2. [OpenSentinel](https://github.com/huyvubui1609/opensentinel)
> **Open-Source Edge Surveillance & Mission Control Platform (Android, Windows Desktop & Web)**
- **Domain:** Edge Surveillance & Hardware Interoperability (Tailored for Motorola Solutions, Axon, ANDPAD).
- **Core Stack:** Flutter (Dart), WebRTC, Bluetooth Low Energy (BLE), Background Isolates, Hive.
- **Architectural Highlights:**
  - Sub-second latency live video ingestion and bi-directional telemetry transmission.
  - Cross-platform shared architecture running identical business logic across Android, Windows Desktop, and Web.

#### 3. [White-Label Store Platform](https://github.com/huyvubui1609/whitelabel_store)
> **Enterprise-Grade Offline-First Multi-Tenant POS Retail Engine: Drift SQLite, Supabase Realtime, Deadlock-Free Atomic Concurrency & VietQR**
- **Domain:** Enterprise Retail & High-Concurrency Transaction Engines (Tailored for EPOS, HCLTech, Qualgo).
- **Core Stack:** Flutter, Drift (SQLite), Supabase Postgres, Atomic Transaction Engine.
- **Architectural Highlights:**
  - Deadlock-free local state machine handling burst traffic and simulated flash-sale race conditions.
  - Multi-tenant architecture with dynamic white-label theme token resolution and smart POS hardware driver abstraction.

---

### 🛠️ Production Standards & Engineering Bar
- **Trunk-Based Development:** Every commit passes a mandatory 4-step quality gate: Static Analysis $\rightarrow$ 100% Test Pass $\rightarrow$ Security Audit (Zero Secret Leaks) $\rightarrow$ Performance Review.
- **Measurable Observability:** Systems prioritize deterministic behavior, minimal allocations on the hot path, and zero unhandled edge states.
- **Pragmatic Simplicity:** Strict adherence to clean architecture and YAGNI—every line of code serves a verified production invariant.
