# azimuth-engine — Pipeline & Stage Gates

**Stage:** 1 output. No implementation code is written in Stage 1.
**Source of truth:** `AGENT.md`. Execute stages **strictly in order**.
Stage 2+ is **locked until human approves Stage 1**.

---

## 0. Global rules

- **Order:** stages run strictly in order; a stage is not complete until its
  gate passes; never skip ahead; Stage 2+ locked until human approves Stage 1.
- **No questions in Stage 1:** state assumptions in docs instead. (Stage 0 is
  automated probe; it does not ask.)
- **No implementation code in Stage 1.** Stage 1 produces docs only. Stage 0
  preflight prints results; it is not engine code.
- **No game content.** Commercial title requires user's **own
  lawfully-obtained console dump**. **No decryption / no console-security
  bypass / no key material.**
- **Never fabricate hardware results — probe or omit.** Evidence over claims.
- **Hard constraints** (`AGENT.md`, verified): x86-64 **AVX2+F16C** (do not
  assume); ~2.7 GB elastic; cgroup `memory.max=max` (**no cgroup cap** ≠
  enough memory); **no swap**; **design ≤2 GB residency**; **llvmpipe** Mesa
  22.3.6; conformant **Vulkan 1.3.230**; CPU device; **no iGPU passthrough**;
  **lavapipe only guaranteed**; probe real GPUs, **never require**; **no
  kernel-module loading**; **no `swapon`**; **no block-device creation**.
- **F6 probe:** `cpu_features` (Google), **not** raw `/proc/cpuinfo`; report
  ISA flags; Vulkan device list + type; effective memory (`free -h`) **and**
  cgroup limit; **distinguish no-cgroup-cap from enough-memory**.
- **Prior art:** Chromium **ANGLE/Dawn/SwiftShader**; **vkd3d-proton**.
- **Cite, don't duplicate:** `~/azimuth-usb-feasibility`; **separate scope:**
  `~/cartridgedge`.

---

## 1. Output discipline (every stage)

- Every stage ends with a **machine-readable summary (JSON lines)** appended
  to **`docs/PROGRESS.jsonl`**. One JSON object per line. No trailing prose
  inside the JSON line.
- Recommended schema (stable keys; extra keys allowed):

```json
{"ts":"<UTC ISO-8601>","stage":<int>,"name":"<stage name>","status":"<PASS|FAIL|HALT>","gate":"<gate string>","artifacts":["<path>",...],"checks":{},"notes":"<short>","assumptions":["<...>"]}
```

- **Stage 0** appends one line; **Stage 1** appends one line; later stages
  append one line each on completion. **Never fabricate** results in JSONL.
- Human-readable `PASS/FAIL` per item is printed in addition (Stage 0).

---

## 2. Stage 0 — Preflight (always first; not locked)

**Goal:** verify environment before any work.

**Actions:** verify toolchain; verify disk; verify Vulkan loader; probe or
omit; print **PASS/FAIL per item**.

**Checks (each prints `PASS <name>` or `FAIL <name>`):**

1. `git` present → `command -v git`.
2. **gcc or clang** present → `command -v gcc || command -v clang`. (On this
   host **gcc**; **clang absent** — still PASS.)
3. `python3` present → `command -v python3`.
4. `cmake` present → `command -v cmake`.
5. **disk space** sufficient → `df`; require ≥ ~1 GiB free on workspace
   (this host ~2.0 GiB free; PASS). (No swap; no block-device creation.)
6. **Vulkan loader present** → `libvulkan.so.1` (e.g.
   `/usr/lib/x86_64-linux-gnu/libvulkan.so.1`) **and** `vulkaninfo` can query
   an instance. **lavapipe/llvmpipe guaranteed**; real GPU optional; never
   require. (On this host loader 1.3.239; device llvmpipe; PASS.)

**Gate (Stage 0):** all required items PASS. **clang absent** is not a
failure if gcc present; **pkg-config/ldconfig absent** noted (not required at
Stage 0); no fabricated results.

**Append to `docs/PROGRESS.jsonl`.** This stage's JSON line (example shape;
values probed this session):

```json
{"ts":"<utc>","stage":0,"name":"preflight","status":"PASS","gate":"toolchain+disk+vulkan-loader","checks":{"git":true,"gcc_or_clang":true,"python3":true,"cmake":true,"disk_space":true,"vulkan_loader":true},"probed":{"arch":"x86-64","avx2":true,"f16c":true,"vcpus":4,"mem_total_gib":2.7,"mem_available_gib":2.1,"swap":false,"cgroup_memory_max":"max","cgroup_cap":false,"vulkan_loader":"1.3.239","vulkan_api":"1.3.230","vulkan_device":"llvmpipe","vulkan_device_type":"PHYSICAL_DEVICE_TYPE_CPU","mesa":"22.3.6","guaranteed_tier":"lavapipe"},"notes":"snapshot; runtime re-probes; no fabrication"}
```

*(This PIPELINE.md shows shape; actual appended line uses probed values.)*

---

## 3. Stage 1 — Research & docs (current; then HALT)

**Goal:** produce architecture + feasibility + pipeline docs. **No
implementation code. Do not ask questions — state assumptions.**

**Artifacts (exactly):**

- `docs/ARCHITECTURE.md` — **module map**: `loader`, `probe` (F6),
  `dispatch`, `translation`, `test harness`; boundaries; data flow;
  verified vs cited vs assumed; no-game-content + lawfully-obtained-dump;
  no-decryption/no-security-bypass; ≤2 GB; lavapipe-first; vkd3d-proton
  patterns; ANGLE/Dawn/SwiftShader prior art; cite `~/azimuth-usb-feasibility`
  (don't duplicate); `~/cartridgedge` separate scope.
- `docs/FEASIBILITY.md` — **per-module feasibility vs. constraints**; honest
  **what CANNOT work on 2 GB**; no-cgroup-cap vs enough-memory; verified vs
  cited vs assumed; **no fabricated hardware**; Xbox One cited facts; prior
  art cited.
- `docs/PIPELINE.md` — **stage gates** (this file); order; output discipline
  (JSONL `docs/PROGRESS.jsonl`); Stage 0 details; Stage 1 halt; Stage 2+
  locked; hard rules; gate criteria.

**Gate (Stage 1):** all three docs exist and are complete; no implementation
code written; no questions asked; assumptions stated; no fabricated hardware;
then **HALT**.

**On completion, print exactly:**

```
STAGE 1 GATE: docs ready for human review
```

**and stop.** Do not proceed to Stage 2.

**Append to `docs/PROGRESS.jsonl`.** Example shape:

```json
{"ts":"<utc>","stage":1,"name":"research-docs","status":"HALT","gate":"STAGE 1 GATE: docs ready for human review","artifacts":["docs/ARCHITECTURE.md","docs/FEASIBILITY.md","docs/PIPELINE.md"],"checks":{"no_implementation_code":true,"no_questions":true,"assumptions_stated":true,"no_fabricated_hardware":true},"notes":"halting for human review"}
```

---

## 4. Stage 2+ — LOCKED until human approves Stage 1

**Not started.** Requires explicit human approval of Stage 1 docs. Order
after approval (per `AGENT.md`):

1. **Stage 2: skeleton** — project skeleton, C++/CMake scaffold, module
   stubs, ≤2 GB design; no game content; builds with gcc; offline-verify
   `cpu_features` availability. *(No code in Stage 1.)*
2. **Stage 3: F6 probe implementation** — `cpu_features` ISA; Vulkan device
   list + type; effective memory (`free -h`) **and** cgroup limit; **no-cap
   vs enough-memory**; machine-readable `CapabilityReport`; runtime re-probe;
   never require GPU; no kernel modules; **no fabricated results**.
3. **Stage 4: synthetic test pipeline** — synthetic binaries; **no game
   content**; **lavapipe-first**; optional real-GPU tier; golden-image;
   JSONL; deterministic; honest failures; small scenes on llvmpipe.
4. **Stage 5: vkd3d-proton integration study** — D3D12.x→Vulkan patterns;
   shader DXBC→SPIR-V; feature-tier mapping; Xbox One D3D12 subset
   verification; **not** full conformance; **no game content**; lavapipe
   first; honest feasibility update. (Names/order may be refined by the human
   at approval; `AGENT.md` lists these four as Stage 2+, order shown.)

**Every Stage 2+ stage** also obeys Global rules + Output discipline and
appends JSONL. **No Stage 2+ work begins before human approval.**

---

## 5. Gate summary table

| Stage | Name | Gate | On pass | Locked? |
| --- | --- | --- | --- | --- |
| 0 | Preflight | git + (gcc\|clang) + python3 + cmake + disk + Vulkan loader; PASS/FAIL each; no fabrication | append JSONL; continue | no |
| 1 | Research & docs | `docs/ARCHITECTURE.md` + `docs/FEASIBILITY.md` + `docs/PIPELINE.md`; no code; no questions; assumptions stated; no fabricated hardware | print `STAGE 1 GATE: docs ready for human review`; append JSONL; **HALT** | no |
| 2+ | (locked) | human approval of Stage 1 + per-stage gates | append JSONL | **yes** |

---

## 6. Evidence & provenance rules

- **Probe or omit.** Never fabricate hardware results, versions, or numbers.
- **Verified / cited / assumed** labeling in docs and JSONL.
- **No claim without running** a command and seeing output (cartridgedge-style
  discipline, applied here; separate scope, not duplicated).
- **No game content;** no pirated files; no decryption; no console-security
  bypass; no firmware/rootfs/eMMC/kernel changes; **no swapon**; **no
  kernel-module loading**; **no block-device creation**; no required network
  at runtime; no required GPU.
- **Cite, don't duplicate:** `~/azimuth-usb-feasibility`;
  **separate scope:** `~/cartridgedge`.
- **Honesty about 2 GB:** see `docs/FEASIBILITY.md`; no claim to run
  commercial titles on this host.

---

## 7. Output discipline recap

- Append **JSON lines** to `docs/PROGRESS.jsonl` at end of every stage.
- Print **PASS/FAIL per item** (Stage 0) and **stage status** (Stage 1+).
- On Stage 1 completion print exactly: `STAGE 1 GATE: docs ready for human
  review` and stop.
