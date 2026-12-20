<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mark_light.png" />
    <img src="assets/mark_light.png" width="80" alt="Xylolabs" />
  </picture>
  <h1>Xylolabs Inc.</h1>
  <p>On-device AI for industrial equipment</p>
</div>

We build on-device AI, sensor boards, and robots for industrial equipment. Try the open NPU stack with Qwen3-4B after [installing tensix-runner and downloading the export](https://github.com/XylolabsInc/tensix-runner#quick-start).

```sh
tensix-runner run exports/Qwen3-4B-Tenstorrent-Tensix/bfp4-mlp-packed "What is a container crane?"
```

Qwen3-4B decoded [44.9 tokens/s](https://github.com/XylolabsInc/npu-benchmarks/blob/main/docs/tenstorrent-blackhole.md#exact-mode-single-chip-and-two-chip-llm-and-vlm-catalog) on one Blackhole chip with BFP4 MLP weights, batch 1 and MTP off.

[Hugging Face collection](https://huggingface.co/collections/Xylolabs/recent-frontier-releases-6b0445748de2afad46cab424) · [Xylolabs](https://xylolabs.com)

---

### What we build

Started from signal research at Seoul National University in 2019; incorporated in December 2025. Our boards run Rust `no_std` firmware and pair acoustic and vibration sensors with PLC and drive telemetry on-device.

| Product | Focus |
|---|---|
| [XyloZero](https://xylolabs.com/en/solutions/xylo-zero/) | Equipment anomaly detection on container-terminal STS cranes, conveyors, and gas turbines |
| [Battery Early Warning](https://xylolabs.com/en/solutions/battery-early-warning/) | Acoustic detection of thermal-runaway precursors in AGV, AMR, and ESS packs |
| [Autonomy & Robotics](https://xylolabs.com/en/solutions/robotics/) | On-device AI for patrol robots, drones, VLA manipulation, and crane automation |
| [NPU Model Optimization](https://xylolabs.com/en/solutions/npu-model-optimization/) | Quantization, kernels, drivers, runtimes, and compilers for edge NPUs |

### Open NPU stack

- Tenstorrent: [tensix-kernels](https://github.com/XylolabsInc/tensix-kernels), [tensix-runner](https://github.com/XylolabsInc/tensix-runner), [tt-strata](https://github.com/XylolabsInc/tt-strata), [tensix-bfp-gptq](https://github.com/XylolabsInc/tensix-bfp-gptq), [oTensix](https://github.com/XylolabsInc/oTensix), [tensix-video](https://github.com/XylolabsInc/tensix-video)
- DEEPX: [dx-open-suite](https://github.com/XylolabsInc/dx-open-suite), [dx-open-driver](https://github.com/XylolabsInc/dx-open-driver), [dx-open-runtime](https://github.com/XylolabsInc/dx-open-runtime), [dx-open-compiler](https://github.com/XylolabsInc/dx-open-compiler), [dx-openpilot](https://github.com/XylolabsInc/dx-openpilot)
- Mobilint ARIES: [aries-open-suite](https://github.com/XylolabsInc/aries-open-suite), [aries-open-driver](https://github.com/XylolabsInc/aries-open-driver), [aries-open-runtime](https://github.com/XylolabsInc/aries-open-runtime), [aries-open-compiler](https://github.com/XylolabsInc/aries-open-compiler)
- Benchmarks: [npu-benchmarks](https://github.com/XylolabsInc/npu-benchmarks)

### Organization Stats

<!-- STATS_START -->

| Metric | Value | Metric | Value |
|--------|-------|--------|-------|
| **Estimated LOC** | 12.8M | **Active days (1y)** | 366 |
| **Total Commits** | 46.7K | **Avg / week (90d)** | 1.2K |
| **Commits (30d)** | 3.5K | **Peak weekday** | Tue |
| **Contributors** | 4 | | |

#### Languages

![Language Bar](assets/langbar.svg)

![Languages](assets/languages.svg)

#### Activity (last 52 weeks)

![Activity Heatmap](assets/heatmap.svg)

<sub>Peak day: 2026-11-04 with 791 commits.</sub>

#### Weekly Activity Pattern

![Weekly Punch Card](assets/punchcard.svg)

<sub>Peak hour: Tue 16:00 KST (575 commits).</sub>

#### Contributor Insights

![Contributors](assets/contributors.svg)

<sub>Last updated: 2026-12-20</sub>
<!-- STATS_END -->

### Trademarks

Independent community projects; not affiliated with, endorsed by, or sponsored by Tenstorrent Inc., DEEPX Co., Ltd., Mobilint, Inc., or Qualcomm Incorporated. Tenstorrent, Tensix, Blackhole, Wormhole, DEEPX, DX-M1, Mobilint, ARIES, Qualcomm, Dragonwing, and Hexagon are trademarks or registered trademarks of their respective owners.

Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
