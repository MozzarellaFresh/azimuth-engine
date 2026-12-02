# azimuth-engine — Architecture

**Stage:** 1 (Research & docs). No implementation code is written in this stage.
**Status:** draft for human review; gate `STAGE 1 GATE: docs ready for human review`.
**Mission (from `AGENT.md`):** an open-source, userland Xbox One compatibility
scaffold — **loader → ISA/CPU dispatch → D3D12.x→Vulkan translation** via
vkd3d-proton patterns. This repo builds the **ENGINE** and its **test harness**.
It ships **NO game content**; running any commercial title requires the user's
**own lawfully-obtained console dump**.

This document states assumptions explicitly instead of asking questions, per
Stage 1. What is *verified* (probed on this machine in Stage 0), what is
*cited* from external sources, and what is *assumed* is marked throughout; see
also `docs/FEASIBILITY.md`.

---

## 1. Scope and non-goals

**In scope (this repo):**
- A userland compatibility *scaffold*: module boundaries, data flow, and
  interfaces for loader, probe, dispatch, translation, and test harness.
- An **F6 hardware probe** (see `AGENT.md` design directive) that reports
  machine capability honestly.
- **ISA/CPU dispatch**: runtime selection of host CPU code paths.
- **D3D12.x→Vulkan translation** scaffolding using **vkd3d-proton patterns**
  (not a re-implementation of vkd3d-proton in Stage 1).
- A **synthetic test pipeline** (no game content), targeting **lavapipe**
  (software Vulkan) first; real-GPU tier optional.
- **Design for ≤2 GB residency.**

**Explicit non-goals / hard lines:**
- **No game content** is shipped. No copyrighted assets, no shaders extracted
  from titles, no "ready-to-play" anything.
- **No commercial title runs without the user's own lawfully-obtained console
  dump**, and even then only on hardware that can meet the requirements (see
  `FEASIBILITY.md`; see also `~/azimuth-usb-feasibility`, cited not duplicated).
- **No console-security bypass, no key material, no decryption tools.** We do
  not circumvent any console/OS protection. Reading any user-supplied dump
  format, if ever added, is deferred to Stage 2+ and is subject to
  legal/ownership constraints; nothing here asserts a right to decrypt
  protected titles.
- **No kernel-module loading, no `swapon`, no block-device creation** (hard
  container constraints).
- **No required GPU.** lavapipe/llvmpipe is the guaranteed tier; real GPUs are
  probed but never required.
- This engine does **not** replace a full commercial compatibility layer; see
  honesty notes in `FEASIBILITY.md`.

**Sibling/prior work (cited, not duplicated):**
- `~/azimuth-usb-feasibility` — read-only preflight + STOP verdict for playing
  Xbox One titles on a low-RAM Chromebook; its hard rules (evidence gate, no
  firmware/rootfs/eMMC changes, no pirated files, no decryption) inform our
  posture. We cite it; we do not copy it.
- `~/cartridgedge` — **separate scope** (retro-gaming CLI on Crostini); not
  part of this engine. We cite the scope split only.
- **Prior art for translation-layer-over-software-Vulkan:** Chromium's
  **ANGLE / Dawn / SwiftShader** stack (production proof), and **vkd3d-proton**
  (D3D12→Vulkan layer; Wine/Proton), per `AGENT.md`.

---

## 2. Assumed target (Xbox One) vs. host

**Xbox One (target we model a scaffold for)** — cited from public sources
(Wikipedia "Xbox One"; corroborating hardware breakdowns), *not* probed here
(no console attached):
- CPU: x86-64, 8-core AMD "Jaguar" APU, 1.75 GHz (Xbox One / S); Xbox One X
  uses 8-core "Jaguar Evolved" 2.3 GHz. Two quad-core modules.
- Memory: 8 GB DDR3 (≈5 GB available to games) + 32 MB eSRAM (Xbox One / S);
  Xbox One X: 12 GB GDDR5 (≈9 GB to games). 3 GB reserved for OS.
- GPU: AMD Radeon GCN, 12 CUs / 768 shaders, ~1.31 TFLOPS (Xbox One / S GCN1);
  Xbox One X 40 CUs ~6 TFLOPS.
- Graphics API on console: DirectX 11.2 + **DirectX 12**; our scope is the
  **D3D12.x→Vulkan** path.

**Assumption:** we are *not* building cycle-accurate guest-CPU emulation in
Stage 1. "ISA/CPU dispatch" means **host** x86-64 runtime dispatch for our own
engine hot paths (scalar vs. AVX2/F16C fast paths), plus a clean boundary so a
guest-ISA layer could be added later. The guest Xbox One CPU is itself x86-64
Jaguar; we note the similarity but do not claim Jaguar-accurate emulation.

**Host (this machine, verified Stage 0, penguin/Crostini, 2026-12-01/02):**
- CPU: x86-64, **AVX2 + F16C** present (also AVX, SSE4.2); 4 vCPUs; model
  "AMD 3015Ce" (read for evidence; F6 itself will use `cpu_features`, not raw
  `/proc/cpuinfo`).
- Memory: ~2.7 GiB total, ~2.1 GiB available; **no swap**; elastic virtio
  balloon; **cgroup `memory.max` = `max`** ⇒ **no cgroup cap** (distinct from
  "enough memory"); true ceiling is ChromeOS host RAM. **Design for ≤2 GB
  residency.**
- Vulkan: loader **1.3.239**; single device **llvmpipe (Mesa 22.3.6, LLVM
  15.0.6, 256 bits)**, `PHYSICAL_DEVICE_TYPE_CPU`, apiVersion **1.3.230**,
  conformance 1.3.1.1; `DRIVER_ID_MESA_LLVMPIPE`. Intel/Radeon ICDs are
  installed but **no hardware device** appears. **lavapipe/llvmpipe is the
  only guaranteed tier.**
- No kernel-module loading; no `swapon`; no block-device creation. No iGPU
  passthrough.
- Toolchain (Stage 0 PASS): `git`, `gcc` (12.2.0), `python3` (3.11.2),
  `cmake` (3.25.1); `vulkaninfo`; `libvulkan.so.1`. **clang absent**;
  **pkg-config absent**; **ldconfig absent**. Disk: ~2.0 GiB free on `/`.
- We **probe or omit** hardware facts; nothing here is fabricated. Runtime
  must **re-probe**; Stage 0 evidence is a snapshot, not a guarantee.

---

## 3. Module map

Five modules. Boundaries chosen so each can be built and tested in isolation,
and so the probe can feed both dispatch and translation. "Interface" names are
conceptual (Stage 1); concrete C++ types are Stage 2+.

```
                    ┌──────────────────────────────────────────────┐
                    │                  F6 PROBE                     │
                    │  cpu_features (ISA) + Vulkan query + memory   │
                    │  (free) + cgroup limit  →  CapabilityReport   │
                    └───────┬───────────────────────┬──────────────┘
                            │ informs               │ informs
                            ▼                       ▼
   ┌────────────┐   image   ┌──────────────┐  cmds  ┌──────────────────────┐
   │   LOADER   │ ────────▶ │   DISPATCH   │ ─────▶ │     TRANSLATION      │
   │ (user dump │   Loaded  │ (host x86-64 │  D3D12 │  D3D12.x → Vulkan    │
   │  /synthetic│   Image   │  ISA/CPU     │  calls │  (vkd3d-proton patt.)│
   │   binary)  │           │  dispatch)   │        │  → Vulkan loader     │
   └────────────┘           └──────────────┘        └──────────┬───────────┘
                                                                │ Vulkan
                                                                ▼
                                                     ┌──────────────────────┐
                                                     │ Vulkan ICD           │
                                                     │ lavapipe (guaranteed)│
                                                     │ real GPU (optional)  │
                                                     └──────────────────────┘

   ┌──────────────────────────────────────────────────────────────────────┐
   │ TEST HARNESS  (synthetic; no game content; lavapipe-first; optional    │
   │ real-GPU tier; golden-image; F6-probe test; JSONL progress output)     │
   │   drives LOADER + DISPATCH + TRANSLATION against synthetic inputs      │
   └──────────────────────────────────────────────────────────────────────┘
```

### 3.1 `loader`
- **Responsibility:** ingest a **user-supplied** artifact and produce an
  in-memory `LoadedImage` (code segments, data segments, entry metadata,
  resource tables). Sources: **synthetic test binaries** (Stage 2) and, for
  commercial titles, a **user's own lawfully-obtained console dump** (format
  support deferred to Stage 2+; **no game content shipped**; **no decryption /
  security bypass**).
- **Boundary:** emits `LoadedImage`; never reaches into dispatch/translation
  internals. No network. No writes to user data. Fail closed on malformed
  input. **Assumption:** container/dump parsing specifics are undecided in
  Stage 1; we fix the *interface*, not the format.
- **Residency:** streams/maps rather than slurping whole titles; respects ≤2
  GB residency; no reliance on swap.

### 3.2 `probe` (F6 hardware probe) — **mandated implementation**
- **Responsibility:** report machine capability honestly. Per `AGENT.md`:
  - **Use the `cpu_features` library (Google), NOT raw `/proc/cpuinfo`
    parsing.**
  - **ISA flags** (x86-64 baseline; AVX2; F16C; others as available).
  - **Vulkan device list + type** (`PHYSICAL_DEVICE_TYPE_*`; CPU vs GPU;
    `DRIVER_ID_MESA_LLVMPIPE` etc.); never assume a real GPU.
  - **Effective memory:** `free -h`-equivalent total/available **AND** cgroup
    limit (`/sys/fs/cgroup/memory.max` on v2; v1 fallback path).
  - **Distinguish "no cgroup cap" from "enough memory" — they are different
    sentences.** `memory.max = max` means *no cgroup cap*; it does **not**
    mean *enough memory*. The real ceiling is host RAM / the elastic balloon.
  - Emit a machine-readable `CapabilityReport`.
- **Boundary:** read-only; no mutation; no kernel modules; runs in userland.
  Feeds `dispatch` (CPU path) and `translation` (Vulkan tier). **Never
  hardcodes** this machine's Stage 0 values; re-probes at runtime. **Omit**
  facts it cannot verify rather than fabricate.
- **Stage:** F6 probe implementation is **Stage 2**, not done in Stage 1.

### 3.3 `dispatch` (ISA/CPU dispatch)
- **Responsibility:** choose host code paths at runtime from `CapabilityReport`.
  Baseline **x86-64 scalar**; optional **AVX2**; optional **F16C**; safe
  fallback; dispatch table; CPU feature checks via `cpu_features` (not raw
  cpuinfo). On this host AVX2+F16C are present, but we **do not assume** them;
  probe and fall back.
- **Assumption:** initial dispatch covers **our engine's** hot paths (e.g.,
  CPU-side shader/format conversion, memcpy-class work, probe math), not
  guest instruction-set emulation. A guest-ISA boundary is left open.
- **Residency:** dispatch itself allocates ~nothing persistent.

### 3.4 `translation` (D3D12.x → Vulkan, vkd3d-proton patterns)
- **Responsibility:** translate D3D12.x commands/resources/shaders to Vulkan.
  **Patterns borrowed from vkd3d-proton** (cited; not vendored in Stage 1):
  - D3D12 **command lists → Vulkan command buffers**; queues/fences →
    Vulkan queues/timeline semaphores; barriers → Vulkan barriers.
  - **Resource heaps / descriptors → Vulkan memory + descriptor sets**;
    root signatures → pipeline layouts; render targets → framebuffers.
  - **Shader translation DXBC → SPIR-V** (vkd3d-proton pattern); shader cache.
  - **Feature tiers:** map D3D12 feature levels (12_0/12_1/…) to available
    Vulkan device features; degrade gracefully; **never require a real GPU**.
  - **Tier selection** driven by `CapabilityReport`; **lavapipe first**;
    real-GPU tier optional. **Prior art:** Chromium **ANGLE/Dawn/SwiftShader**.
- **Boundary:** emits Vulkan API calls through the **Vulkan loader** to an
  **ICD**; does not talk to hardware directly. **No game content.**
- **Stage:** scaffolding in Stage 1; **vkd3d-proton integration study** is
  Stage 2. We do not claim full D3D12 conformance in Stage 1.
- **Xbox One note:** console D3D12 targets differ from desktop D3D12; exact
  Xbox One D3D12 variant coverage is an **assumption to verify in Stage 2**,
  not a Stage 1 claim. (See `FEASIBILITY.md`.)

### 3.5 `test harness`
- **Responsibility:** verify the engine with **synthetic** inputs; no game
  content. **lavapipe-first** graphics tests; optional real-GPU tier;
  golden-image/reference comparison; unit + integration; F6-probe test;
  honest failure reporting; **JSON Lines** progress/summary output.
- **Boundary:** consumes public module interfaces; does not reach internals;
  never fabricates hardware results; runs offline; deterministic seeds.
- **Stage:** scaffold in Stage 1; **synthetic test pipeline** is Stage 2.
- **Related pattern (cited, not duplicated):**
  `~/azimuth-usb-feasibility/preflight.sh` evidence style; **not** its scope.
  Sibling `~/cartridgedge` testing is separate scope.

---

## 4. Data flow

1. **Stage 0 / runtime:** `probe` builds `CapabilityReport`.
2. **Load:** `loader` produces `LoadedImage` from synthetic binary or
   user-provided lawfully-obtained dump (no content shipped; no decryption).
3. **Dispatch:** `dispatch` selects host CPU paths from `CapabilityReport`.
4. **Translate:** `translation` converts D3D12.x commands to Vulkan calls,
   choosing Vulkan tier from `CapabilityReport`.
5. **Render/test:** Vulkan loader → ICD (**lavapipe** guaranteed; real GPU
   optional). `test harness` asserts on results; emits JSONL; reports failures
   honestly.
6. **Residency:** all stages respect **≤2 GB** resident; stream; no swap; no
   kernel modules; no block devices.

---

## 5. Environment constraints (verified) and consequences

From `AGENT.md` + Stage 0 probes (see `FEASIBILITY.md` for per-module impact):

- **CPU:** x86-64 **AVX2 + F16C** (verified). Do not assume beyond; probe.
- **Memory:** ~2.7 GB elastic; **no swap**; cgroup `memory.max=max` (no cap);
  true ceiling host RAM; **design ≤2 GB residency**; no `swapon`.
- **Graphics:** **llvmpipe** Mesa 22.3.6; conformant Vulkan **1.3.230**; CPU
  device; **no iGPU passthrough**; **lavapipe only guaranteed**; probe real
  GPUs, never require. No kernel-module loading.
- **Container:** Crostini "penguin"; no block-device creation; `clang`,
  `pkg-config`, `ldconfig` absent; `gcc`, `cmake`, `python3`, `git` present.
- **No kernel-module loading, no swapon, no block-device creation.**

---

## 6. Assumptions (Stage 1 states these instead of asking)

1. Language/build for Stage 2 is **C++ + CMake** targeting x86-64; `gcc` is
   the available compiler; **clang absent**. (Stage 1 writes no code.)
2. `cpu_features` will be vendored/fetched at Stage 2; **no pkg-config** on
   this host; offline availability to verify in Stage 2.
3. "D3D12.x" means D3D12 feature-level variants; exact Xbox One console D3D12
   subset is verified in the Stage 2 vkd3d-proton integration study.
4. Xbox One hardware facts in §2 are **cited**, not probed; no console here.
5. Commercial-title support requires user-supplied lawful dump **and** hardware
   meeting requirements; this 2 GB container cannot run such titles (see
   `FEASIBILITY.md`); we do not claim otherwise.
6. Synthetic test binaries stand in for real titles in Stage 2 tests.
7. No network is required at runtime for the engine's core; Stage 2 dependency
   fetching is a build-time concern to verify.

---

## 7. References (cited; not duplicated)

- `AGENT.md` (this repo): mission, hard constraints, design directives,
  pipeline, output discipline.
- `~/azimuth-usb-feasibility`: `README.md`, `PREFLIGHT.md`, `DECISION.md`,
  `IF_HARDWARE_CHANGED.md`, `preflight.sh` — Xbox One feasibility on low-RAM
  Chromebook; STOP verdict; evidence gate; no firmware/rootfs/eMMC changes; no
  pirated files; no decryption. **Cite, don't duplicate.**
- `~/cartridgedge`: sibling retro-tier project; **separate scope**.
- **vkd3d-proton** (D3D12→Vulkan layer for Wine/Proton): translation patterns;
  reference, not vendored in Stage 1.
- **Chromium ANGLE / Dawn / SwiftShader**: production translation layer over
  software Vulkan; prior art.
- **Google `cpu_features`**: ISA detection library mandated for F6.
- **Vulkan**: loader + ICD model; `vulkaninfo`; lavapipe/llvmpipe (Mesa).
- Public Xbox One hardware references (Wikipedia "Xbox One"; corroborating
  hardware breakdowns): cited facts in §2; not probed.

See `docs/PIPELINE.md` for stage gates and `docs/FEASIBILITY.md` for honest
per-module feasibility vs. these constraints, including **what CANNOT work on
2 GB**.
