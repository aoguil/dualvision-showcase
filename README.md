# DualVision — Dual-Camera NIR 3D Head Modeling & Eye-Safe Aiming on RV1126B

Metric, personalized 3D head modeling and 6-DoF head/neck tracking on a Rockchip **RV1126B** edge SoC, built for **eye-safe aiming** in light-based treatment devices.

> The implementation is public at **[aoguil/dualvisionmodel](https://github.com/aoguil/dualvisionmodel)**. This repository keeps a concise overview of the architecture and measured results.

## What it does

- Captures synchronized 10-bit raw NIR stereo from two heterogeneous sensors on the RV1126B: **SC530AI 2880×1616** and **GC2093 1920×1080**, paired by timestamps within one frame period.
- Builds a **metric, personalized 468-landmark head model** in millimeters and exports dense `.ply` meshes.
- Tracks head and neck in **6-DoF in real time**, drives a gimbal aim, and returns an **eye-safety verdict**: `OK ≥ 30 mm`, `WARN 10–30 mm`, `STOP < 10 mm`.
- Runs **on-device**: C99 runtime plus dual RKNN NPU at **30 FPS**.

## Architecture

```mermaid
flowchart LR
  A["RV1126B edge board<br/>SC530AI 2880×1616 + GC2093 1920×1080<br/>10-bit raw, timestamp-paired"] -->|USB ADB / Wi-Fi SSH| B["Host pipeline<br/>ChArUco calibration · 468 landmarks<br/>robust stereo triangulation"]
  B --> C["Personalized metric head model<br/>468×3 mm template · dense PLY mesh"]
  B --> D["Tracking bundle<br/>C99 runtime · dual RKNN NPU"]
  D -->|deploy| A
  D --> E["6-DoF head/neck tracking<br/>gimbal aim · eye-safety verdict"]
```

The design splits work between an **edge capture** stage (raw dual-stream capture with safe runtime PM of `rkipc`/VPSS) and a **host modeling** stage (calibration, landmarks, triangulation, head model, export). The resulting tracking bundle is deployed back to the board.

## Measured results

| Evidence | Result |
|---|---|
| Heterogeneous stereo calibration (14 ChArUco poses) | stereo RMS **0.0683 px**, epipolar median 0.0348 px |
| Synthetic 94 mm head, deterministic export | 468 valid triangulations, median 3D error **0.170 mm**, P95 0.501 mm |
| Recovered outer-eye span | **94.067 mm** vs 94 mm ground truth |
| Exported PLY mesh | 2,266 vertices / 4,528 faces, watertight and manifold (Open3D) |
| Live dual-stream sync | **5.242 ms** mean timestamp delta (limit 16.7 ms) |
| On-device inference | **18.33 ms** combined dual-NPU, C99 runtime at 30 FPS |
| Offline test suite | **115 passed**, 0 failed |

## Pipeline

1. **Capture** — 12–20 ChArUco target poses for calibration, then stationary subject bursts with both cameras in their final mounting position.
2. **Calibrate** — native-resolution heterogeneous stereo calibration and common virtual rectification.
3. **Model** — dual-view 468-point face landmarker, robust metric triangulation, SGBM-supported surface, and a scaled posterior head prior; exports a millimeter template, pose, and PLY mesh.
4. **Track & aim** — 6-DoF head/neck tracking with gimbal targeting and a distance-based eye-safety verdict.
5. **Deploy** — RKNN models and the C99 runtime staged and verified on the board.

## Stack

Python 3.11 (`uv`), OpenCV, MediaPipe Tasks, Open3D, NumPy/SciPy · C99 · Rockchip RKNN · RV1126B.

## Status

Active development (2026). Source code: [aoguil/dualvisionmodel](https://github.com/aoguil/dualvisionmodel).

## License

All rights reserved. This repository is provided for evaluation only; the implementation is proprietary.
