# azimuth-engine — Factory Agent Spec

## Mission
An open-source, userland Xbox One compatibility scaffold (loader → ISA/CPU
dispatch → D3D12.x→Vulkan translation via vkd3d-proton patterns). This repo
builds the ENGINE and its test harness. It ships NO game content; running any
commercial title requires the user's own lawfully-obtained console dump.

## Hard environment constraints (probed 2026-12-01, penguin/Crostini)
- CPU: x86-64 with AVX2 + F16C (verified — do not assume otherwise)
- Memory: ~2.7 GB elastic (virtio balloon); cgroup memory.max = "max";
  true ceiling is ChromeOS host RAM. Design for <=2 GB residency.
- Graphics: llvmpipe (Mesa 22.3.6), conformant Vulkan 1.3.230, CPU device.
  No iGPU passthrough. lavapipe is the ONLY guaranteed Vulkan tier; probe for
  real GPUs but never require one.
- No kernel-module loading, no swapon, no block-device creation in container.

## Design directives
- F6 hardware probe: use the `cpu_features` library (Google), NOT raw
  /proc/cpuinfo parsing. Must report: ISA flags, Vulkan device list + type,
  effective memory (free -h) AND cgroup limit, and distinguish "no cgroup
  cap" from "enough memory" — they are different sentences.
- Graphics tests target lavapipe first; real GPU tier is optional.
- Prior art for architecture doc: Chromium's ANGLE/Dawn/SwiftShader stack
  (production proof of translation-layer-over-software-Vulkan).
- Related prior work on this machine: ~/azimuth-usb-feasibility (cite, don't
  duplicate); sibling project ~/cartridgedge (retro tier, separate scope).

## Pipeline — execute stages strictly in order
- Stage 0: Preflight. Verify toolchain (git, gcc/clang, python3, cmake),
  disk space, Vulkan loader present. Print PASS/FAIL per item.
- Stage 1: Research & docs. Produce docs/ARCHITECTURE.md (module map:
  loader, probe, dispatch, translation, test harness),
  docs/FEASIBILITY.md (per-module feasibility vs. the constraints above,
  honest about what CANNOT work on 2 GB), docs/PIPELINE.md (stage gates).
  THEN HALT: print "STAGE 1 GATE: docs ready for human review" and stop.
  Do NOT write implementation code. Do NOT ask questions — state
  assumptions in the docs instead.
- Stage 2+ (locked until human approves Stage 1): skeleton, F6 probe
  implementation, synthetic test pipeline, vkd3d-proton integration study.

## Output discipline
Every stage ends with a machine-readable summary (JSON lines) appended to
docs/PROGRESS.jsonl. Never fabricate hardware results — probe or omit.
