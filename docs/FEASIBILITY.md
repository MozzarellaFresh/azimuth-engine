# azimuth-engine — Feasibility

**Stage:** 1 (Research & docs). No implementation code.
**Companion:** `docs/ARCHITECTURE.md`, `docs/PIPELINE.md`.
**Rule:** *Never fabricate hardware results — probe or omit.* Every hardware
claim below is either **verified** (probed in Stage 0 on this machine),
**cited** (external source; not probed here), or **assumed** (marked). Stage 1
states assumptions instead of asking questions.

---

## 1. Verified environment (Stage 0 probe, 2026-12-01/02, penguin/Crostini)

Probed this session; snapshot, not a guarantee — **runtime must re-probe**.

| Fact | Verified value | Source |
| --- | --- | --- |
| Architecture | x86-64 | probed |
| CPU ISA | **AVX2 + F16C** present (also AVX, SSE4.2); **do not assume** | `/proc/cpuinfo` (evidence only; F6 will use `cpu_features`) |
| CPU model | AMD 3015Ce | `/proc/cpuinfo` (evidence; not F6) |
| vCPUs | 4 | `nproc` |
| Memory total | ~2.7 GiB | `free -h` |
| Memory available | ~2.1 GiB | `free -h` |
| Swap | 0 (none); **no `swapon`** | `free -h`; constraint |
| cgroup memory limit | `memory.max = max` ⇒ **no cgroup cap** | `/sys/fs/cgroup/memory.max` |
| Memory ceiling | true ceiling = ChromeOS host RAM (elastic virtio balloon) | constraint + probe |
| **Design target** | **≤2 GB residency** | `AGENT.md` |
| Vulkan loader | **1.3.239** | `vulkaninfo --summary` |
| Vulkan device count | **1** (GPU0) | `vulkaninfo --summary` |
| Vulkan device | **llvmpipe (LLVM 15.0.6, 256 bits)**, Mesa **22.3.6** | `vulkaninfo --summary` |
| Vulkan device type | `PHYSICAL_DEVICE_TYPE_CPU` | `vulkaninfo --summary` |
| Vulkan apiVersion | **1.3.230** | `vulkaninfo --summary` |
| Conformance | 1.3.1.1 | `vulkaninfo --summary` |
| Driver | `DRIVER_ID_MESA_LLVMPIPE` | `vulkaninfo --summary` |
| Real GPU | **none**; Intel/Radeon ICDs installed but no hardware device | `vulkaninfo`; `/usr/share/vulkan/icd.d` |
| **Guaranteed tier** | **lavapipe/llvmpipe only**; real GPU optional | `AGENT.md` |
| iGPU passthrough | **none** | constraint |
| Kernel modules | **cannot load** | constraint |
| Block devices | **cannot create** | constraint |
| Toolchain | `git`, `gcc` 12.2.0, `python3` 3.11.2, `cmake` 3.25.1; `vulkaninfo`; `libvulkan.so.1` | probed |
| Toolchain gaps | **clang absent**; **pkg-config absent**; **ldconfig absent** | probed |
| Disk free | ~2.0 GiB on `/` (8.0 GiB fs, 5.4 used) | `df -h` |
| Container | Crostini "penguin" | environment |

**"No cgroup cap" vs "enough memory" — different sentences.**
`memory.max = max` means *there is no cgroup limit*; it does **not** mean
*there is enough memory*. With ~2.7 GiB total / ~2.1 GiB available, no swap,
and a host-RAM ceiling, residency must stay ≤2 GB and workloads must stream.
We must not infer "unlimited memory" from `max`. This is exactly the F6
requirement in `AGENT.md`.

---

## 2. Hard constraints (from `AGENT.md`, verified where noted)

- **CPU:** x86-64 with **AVX2 + F16C** (verified); do not assume otherwise.
- **Memory:** ~2.7 GB elastic (virtio balloon); cgroup `memory.max = max`
  (no cap; verified); true ceiling ChromeOS host RAM; **no swap**; **no
  `swapon`**; **design ≤2 GB residency**.
- **Graphics:** **llvmpipe** Mesa 22.3.6; conformant **Vulkan 1.3.230**; CPU
  device; **no iGPU passthrough**; **lavapipe only guaranteed**; probe real
  GPUs, **never require**; **no kernel-module loading**.
- **Container:** no block-device creation.
- **Mission:** userland scaffold; **no game content**; commercial title needs
  user's **own lawfully-obtained console dump**; builds engine + test harness.

---

## 3. Xbox One target facts (cited; not probed)

No console is attached; these are **cited**, not measured. Public sources
(Wikipedia "Xbox One"; corroborating hardware breakdowns). Used only to frame
feasibility; Stage 1 makes no conformance claim.

- CPU: x86-64, 8-core AMD **Jaguar** APU 1.75 GHz (Xbox One/S); 8-core
  "Jaguar Evolved" 2.3 GHz (Xbox One X).
- Memory: **8 GB DDR3 (~5 GB to games) + 32 MB eSRAM** (Xbox One/S); Xbox One
  X **12 GB GDDR5 (~9 GB to games)**; ~3 GB reserved OS.
- GPU: AMD Radeon **GCN**, 12 CU/768 shaders ~1.31 TFLOPS (Xbox One/S GCN1);
  Xbox One X 40 CU ~6 TFLOPS.
- Graphics API: DirectX 11.2 + **DirectX 12**; our scope **D3D12.x→Vulkan**.

**Assumption:** exact Xbox One console **D3D12** subset vs. desktop D3D12 is
verified in Stage 2 (vkd3d-proton integration study), not asserted here.

---

## 4. Related prior work (cited; not duplicated)

- **`~/azimuth-usb-feasibility`** — read-only preflight + **STOP** verdict for
  playing Xbox One titles on a low-RAM Chromebook. Key carried-over findings
  (cited, not copied):
  - Real Xbox One compatibility (e.g., the referenced "Azimuth" layer) is
    stated to need **~16 GB RAM**, CPU **F16C + AVX**, and **Steam Deck-class
    graphics**; **this 2 GB container cannot meet that**. (Cited from that
    repo's `DECISION.md`/`README.md`; its verdict concerns a different device;
    we do not re-derive it.)
  - **No pirated game files; no decryption tools; no console-security
    bypass;** no firmware/rootfs/eMMC changes; no claim USB can add RAM/GPU;
    no claim ChromeOS can host swap; evidence gate; failed threshold = stop.
  - We are **not** duplicating its preflight; our Stage 0 is lighter.
- **`~/cartridgedge`** — **separate scope** (retro CLI); cited for pipeline
  style only; not reused.
- **vkd3d-proton** — D3D12→Vulkan patterns; reference, not vendored in
  Stage 1. **Chromium ANGLE/Dawn/SwiftShader** — production software-Vulkan
  translation prior art.

---

## 5. Per-module feasibility vs. constraints

Legend: **FEASIBLE** / **PARTIAL** / **NOT FEASIBLE** for *this* 2 GB
llvmpipe container; and whether module blocks Stage 2. Stage 1 builds **no
code**; this assesses design feasibility, not measured performance.

### 5.1 `loader`
- **Build & unit-test scaffold:** **FEASIBLE.** Synthetic binaries; no game
  content; offline.
- **Synthetic pipeline inputs:** **FEASIBLE.**
- **Commercial lawful dump parsing:** **PARTIAL / deferred.** No game content
  shipped; no decryption; no security bypass; format support deferred to
  Stage 2+; **and** running a title is **NOT FEASIBLE on this 2 GB llvmpipe
  host** (see §6). Loader *interface* is feasible; full title loading is not
  claimed.
- **Memory:** streams; no whole-title slurp; ≤2 GB.

### 5.2 `probe` (F6)
- **FEASIBLE.** Read-only userland. `cpu_features` for ISA (not raw cpuinfo);
  Vulkan query for device list + type; memory `free`-equivalent **and** cgroup
  read; **no-cgroup-cap vs enough-memory** distinction; machine-readable
  output; **omit/fail closed** unknowns; re-probe at runtime; never require
  GPU; no kernel modules. Stage 2 implementation. Nothing blocks Stage 1.
- **Note:** `pkg-config`/`ldconfig` absent; verify `cpu_features` vendoring
  offline in Stage 2. `clang` absent; `gcc` available.

### 5.3 `dispatch`
- **FEASIBLE.** Host x86-64 baseline + optional AVX2/F16C; scalar fallback;
  probe-driven; never assume features. **This host has AVX2+F16C**, but we
  still probe. Dispatch allocates ~nothing persistent. Guest-ISA emulation
  **not** in Stage 1 scope (assumption). Nothing blocks Stage 1.

### 5.4 `translation` (D3D12.x→Vulkan)
- **Scaffold + integration study:** **FEASIBLE.** Boundary + vkd3d-proton
  patterns; Vulkan through loader→ICD; **lavapipe first**; optional real-GPU
  tier; DXBC→SPIR-V pattern; feature-tier mapping; never require GPU.
- **Full D3D12 conformance / commercial title rendering on this host:**
  **NOT FEASIBLE** (software Vulkan CPU renderer; ≤2 GB; no real GPU; huge
  shader/feature surface; performance not guaranteed). We do **not** claim it.
- **Xbox One console D3D12 subset:** **PARTIAL; verify Stage 2**; not asserted.
- **Stage 2:** vkd3d-proton integration study; scaffold only; no game content.

### 5.5 `test harness`
- **FEASIBLE.** Synthetic; no game content; **lavapipe-first**; optional
  real-GPU tier; golden-image; deterministic; offline; JSONL output; honest
  failures; never fabricate hardware. Targets small scenes within memory.
  Nothing blocks Stage 1. **Synthetic pipeline** is Stage 2.
- **Rendering-heavy tests on llvmpipe:** **PARTIAL** — keep scenes small;
  CPU rendering is slow; correctness targeted first, performance not asserted.

### 5.6 Environment / cross-cutting
- **Build on this host:** **FEASIBLE** (gcc+cmake+python3+git; ~2 GB disk;
  no clang/pkg-config/ldconfig). No kernel modules; no swap; no block devices;
  no GPU required.
- **Run commercial Xbox One titles here:** **NOT FEASIBLE.** See §6.

---

## 6. What CANNOT work on 2 GB (honest)

On this container (≤2 GB residency; ~2.1 GiB available; no swap; cgroup
`max` = no cap but host-RAM ceiling; **llvmpipe CPU Vulkan**; no real GPU):

**Cannot work:**
- **Running commercial Xbox One titles at target fidelity.** Real Xbox One
  games assume ~5 GB+ for games (cited 5/9 GB) plus OS; high-res textures,
  shader caches, large render targets, streaming. Cited prior art
  (`~/azimuth-usb-feasibility`) says full Xbox One compatibility needs
  **~16 GB RAM + Steam Deck-class GPU**; **not met**. We make **no** claim
  otherwise.
- **No game content** is shipped; and **no commercial title** runs without
  the user's **own lawfully-obtained console dump**; and even then **not on
  this host**.
- **No decryption / no console-security bypass / no key material.**
- **Holding an entire title + assets + shader cache + render targets resident
  in ≤2 GB.** Must stream/page; full-resident is impossible.
- **Real-time high-resolution rendering on llvmpipe (CPU Vulkan).**
  Software rasterization is slow; performance parity with console GPU is not
  possible. Correctness targets first.
- **Requiring a real GPU / iGPU passthrough.** None here; lavapipe is floor.
- **No kernel-module loading; no `swapon`; no block-device creation.** Cannot
  add swap or GPU; cannot escape container limits.
- **Full D3D12 conformance** on llvmpipe in Stage 1; **no** claim.
- **Cycle-accurate Jaguar guest-CPU emulation** in Stage 1; not claimed.
- **Anything needing network at runtime** for core operation; offline design.
- **clang/pkg-config/ldconfig assumptions**; they are absent here.

**Can work within 2 GB:**
- Build the **engine + test harness**; run **synthetic** tests; **F6 probe**;
  **ISA/CPU dispatch**; **D3D12→Vulkan scaffolding + integration study**;
  small-scene **software Vulkan** rendering on **lavapipe**; **streaming /
  asset-paging design**; **≤2 GB resident** engine; **real-GPU optional**
  tier designed but not required; offline; no game content.

---

## 7. Memory / residency design (for Stage 2, not Stage 1 code)

- Target **≤2 GB resident**; budget explicitly; no swap.
- **Stream** assets; **page** shaders/textures; bounded caches; evict.
- Distinguish **no cgroup cap** from **enough memory**; read
  `memory.max`; handle `max`; handle v1 fallback; **no `swapon`**.
- Honor host-RAM ceiling; **probe or omit**; fail closed.
- Keep test scenes small on llvmpipe; correctness first.

---

## 8. Honesty & provenance

- **Verified** = probed this session (Stage 0; `vulkaninfo`, `free`, cgroup,
  `df`, `nproc`, `/proc/cpuinfo` evidence, tool presence). Snapshot; re-probe.
- **Cited** = external (Xbox One facts; vkd3d-proton; ANGLE/Dawn/SwiftShader;
  `~/azimuth-usb-feasibility`; `~/cartridgedge`). Not independently measured.
- **Assumed** = marked; Stage 1 states assumptions instead of asking;
  verify Stage 2.
- **No fabricated hardware results.** No console probed; no real GPU; no
  performance numbers invented. `cpu_features` mandated for F6; we did **not**
  implement F6 in Stage 1; manual `/proc/cpuinfo` reads were *evidence*, not
  the F6 probe.

---

## 9. Bottom line

- **Stage 1 docs feasible; no implementation.**
- **Engine + synthetic harness on 2 GB llvmpipe: FEASIBLE.**
- **F6 probe (cpu_features + Vulkan + memory + cgroup, no-cap vs enough):
  FEASIBLE (Stage 2).**
- **D3D12.x→Vulkan scaffold + vkd3d-proton study on lavapipe: FEASIBLE
  (Stage 2); not full conformance.**
- **Commercial Xbox One titles on this 2 GB host: NOT FEASIBLE; no game
  content; user's own lawfully-obtained dump required; cited ~16 GB +
  Steam-Deck-class requirement not met; no decryption; no security bypass.**
- **Cannot add RAM/GPU; no kernel modules; no swap; no block devices; no
  iGPU passthrough; lavapipe guaranteed only.**

See `docs/PIPELINE.md` for stage gates; `docs/ARCHITECTURE.md` for module
map. Prior work `~/azimuth-usb-feasibility` cited, not duplicated; sibling
`~/cartridgedge` separate scope.
