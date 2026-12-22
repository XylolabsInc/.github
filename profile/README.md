<!-- 자일로랩스 -->

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mark_light.png" />
    <img src="assets/mark_light.png" width="80" alt="Xylolabs" />
  </picture>
  <h1>Xylolabs Inc. (자일로랩스)</h1>
  <p>On-device AI for industrial equipment</p>
</div>

We build on-device AI, sensor boards, and robots for industrial equipment. Try the open NPU stack with Qwen3-4B after [installing tensix-runner and downloading the export](https://github.com/XylolabsInc/tensix-runner#quickstart-for-agents).

```sh
tensix-runner run exports/Qwen3-4B-Tenstorrent-Tensix/bfp4-mlp-packed "What is a container crane?"
```

Qwen3-4B decoded [44.9 tokens/s](https://github.com/XylolabsInc/npu-benchmarks/blob/main/docs/tenstorrent-blackhole.md#exact-mode-single-chip-and-two-chip-llm-and-vlm-catalog) on one Blackhole chip with BFP4 MLP weights, batch 1 and MTP off.

[Model Zoo](https://modelzoo.xylolabs.com) · [Hugging Face](https://huggingface.co/Xylolabs) · [Recent frontier collection](https://huggingface.co/collections/Xylolabs/recent-frontier-releases-6b0445748de2afad46cab424) · [Xylolabs](https://xylolabs.com)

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

20 public GitHub repositories, over 1,000 public quantized and NPU model repositories (907+ under `Xylolabs/`, 3M+ downloads), 24 `tt-model-manager` bundles, and 23 Hugging Face Kernel Hub packages, indexed at [modelzoo.xylolabs.com](https://modelzoo.xylolabs.com).

- Tenstorrent: [tensix-kernels](https://github.com/XylolabsInc/tensix-kernels), [tensix-runner](https://github.com/XylolabsInc/tensix-runner), [tt-strata](https://github.com/XylolabsInc/tt-strata), [tensix-bfp-gptq](https://github.com/XylolabsInc/tensix-bfp-gptq), [oTensix](https://github.com/XylolabsInc/oTensix), [tensix-video](https://github.com/XylolabsInc/tensix-video), [ffmpeg](https://github.com/XylolabsInc/ffmpeg)
- DEEPX: [dx-open-suite](https://github.com/XylolabsInc/dx-open-suite), [dx-open-driver](https://github.com/XylolabsInc/dx-open-driver), [dx-open-runtime](https://github.com/XylolabsInc/dx-open-runtime), [dx-open-compiler](https://github.com/XylolabsInc/dx-open-compiler), [dx-openpilot](https://github.com/XylolabsInc/dx-openpilot)
- Mobilint ARIES: [aries-open-suite](https://github.com/XylolabsInc/aries-open-suite), [aries-open-driver](https://github.com/XylolabsInc/aries-open-driver), [aries-open-runtime](https://github.com/XylolabsInc/aries-open-runtime), [aries-open-compiler](https://github.com/XylolabsInc/aries-open-compiler)
- Benchmarks & retrieval: [npu-benchmarks](https://github.com/XylolabsInc/npu-benchmarks), [omnievie-mlx](https://github.com/XylolabsInc/omnievie-mlx), [llama.cpp](https://github.com/XylolabsInc/llama.cpp)

### Hugging Face Kernel Hub

Loadable through `kernels.get_kernel` (23 packages across Tenstorrent, DEEPX, and Mobilint ARIES):

- Tenstorrent Tensix (13): [dense-reader-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/dense-reader-Tenstorrent-Tensix), [fast-linear-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/fast-linear-Tenstorrent-Tensix), [fast-rmsnorm-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/fast-rmsnorm-Tenstorrent-Tensix), [gated-group-rmsnorm-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/gated-group-rmsnorm-Tenstorrent-Tensix), [lm-head-topk-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/lm-head-topk-Tenstorrent-Tensix), [moe-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/moe-Tenstorrent-Tensix), [gated-delta-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/gated-delta-Tenstorrent-Tensix), [attention-prep-grouped-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/attention-prep-grouped-Tenstorrent-Tensix), [mhc-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/mhc-Tenstorrent-Tensix), [ple-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/ple-Tenstorrent-Tensix), [strata-moe-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/strata-moe-Tenstorrent-Tensix), [sinkhorn-mhc-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/sinkhorn-mhc-Tenstorrent-Tensix), [gdn-gates-sfpu-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/gdn-gates-sfpu-Tenstorrent-Tensix)
- DEEPX DX-M1 (5): [packed-linear-DEEPX](https://huggingface.co/kernels/Xylolabs/packed-linear-DEEPX), [fused-ffn-DEEPX](https://huggingface.co/kernels/Xylolabs/fused-ffn-DEEPX), [shortconv-DEEPX](https://huggingface.co/kernels/Xylolabs/shortconv-DEEPX), [cnn-fused-DEEPX](https://huggingface.co/kernels/Xylolabs/cnn-fused-DEEPX), [host-simd-DEEPX](https://huggingface.co/kernels/Xylolabs/host-simd-DEEPX)
- Mobilint ARIES (5): [gemm-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/gemm-Mobilint-ARIES), [fused-mlp-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/fused-mlp-Mobilint-ARIES), [hadamard-quant-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/hadamard-quant-Mobilint-ARIES), [onnx-pack-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/onnx-pack-Mobilint-ARIES), [host-simd-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/host-simd-Mobilint-ARIES)

### Organization Stats

<!-- STATS_START -->

| Metric | Value | Metric | Value |
|--------|-------|--------|-------|
| **Estimated LOC** | 12.9M | **Active days (1y)** | 366 |
| **Total Commits** | 48.5K | **Avg / week (90d)** | 1.4K |
| **Commits (30d)** | 5.3K | **Peak weekday** | Tue |
| **Contributors** | 4 | | |

#### Languages

![Language Bar](assets/langbar.svg)

![Languages](assets/languages.svg)

#### Activity (last 52 weeks)

![Activity Heatmap](assets/heatmap.svg)

<sub>Peak day: 2026-12-21 with 1025 commits.</sub>

#### Weekly Activity Pattern

![Weekly Punch Card](assets/punchcard.svg)

<sub>Peak hour: Tue 16:00 KST (589 commits).</sub>

#### Contributor Insights

![Contributors](assets/contributors.svg)

<sub>Last updated: 2026-12-22</sub>
<!-- STATS_END -->

### Trademarks

Independent community projects; not affiliated with, endorsed by, or sponsored by Tenstorrent Inc., DEEPX Co., Ltd., Mobilint, Inc., or Qualcomm Incorporated. Tenstorrent, Tensix, Blackhole, Wormhole, DEEPX, DX-M1, Mobilint, ARIES, Qualcomm, Dragonwing, and Hexagon are trademarks or registered trademarks of their respective owners.

Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
