<!-- 자일로랩스 -->

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mark_light.png" />
    <img src="assets/mark_light.png" width="80" alt="Xylolabs (자일로랩스)" />
  </picture>
  <h1>Xylolabs Inc.</h1>
  <p>On-device AI for industrial equipment</p>
</div>

We build on-device AI, sensor boards, and robots for industrial equipment, and an open software stack for NPUs.

[Model Zoo](https://modelzoo.xylolabs.com) · [Hugging Face](https://huggingface.co/Xylolabs) · [Recent frontier collection](https://huggingface.co/collections/Xylolabs/recent-frontier-releases-6b0445748de2afad46cab424) · [Xylolabs](https://xylolabs.com)

---

### NPU stack

[xyloNPU](https://github.com/XylolabsInc/xyloNPU) is one text-generation runtime with backends for DEEPX DX-M1, Mobilint ARIES, Tenstorrent Tensix, QCS6490 DragonWing and the Apple Neural Engine. Its `ane` backend runs compatible `-CoreML` language model exports on macOS 15 or later. It has a Rust scheduler, a CLI, a Python API and a local chat completions server, and it picks the backend from the suffix of the Hugging Face repo name.

It runs whole models on the MLA100, the DX-M1, Tenstorrent cards and the Apple Neural Engine, one device at a time; QCS6490 is mock only. We have run Qwen3-1.7B on the MLA100, Qwen3-0.6B on the DX-M1 and a Tenstorrent card, and both on a Mac mini M4; for other models, start with the repo in the table.

| Chip | Start with | Parts |
|---|---|---|
| DEEPX DX-M1 | [dx-open-suite](https://github.com/XylolabsInc/dx-open-suite), which installs the driver, runtime and compiler together | [dx-open-driver](https://github.com/XylolabsInc/dx-open-driver), [dx-open-runtime](https://github.com/XylolabsInc/dx-open-runtime), [dx-open-compiler](https://github.com/XylolabsInc/dx-open-compiler) |
| Mobilint ARIES (MLA100) | [mblt-open-suite](https://github.com/XylolabsInc/mblt-open-suite), which installs the driver, runtime and compiler together | [aries-open-driver](https://github.com/XylolabsInc/aries-open-driver), [mblt-open-runtime](https://github.com/XylolabsInc/mblt-open-runtime), [mblt-open-compiler](https://github.com/XylolabsInc/mblt-open-compiler) |
| Mobilint REGULUS (MLD-R1 USB stick) | [regulus-open-driver](https://github.com/XylolabsInc/regulus-open-driver), a Linux USB driver. In development, simulation only | [mblt-open-runtime](https://github.com/XylolabsInc/mblt-open-runtime#regulus), [mblt-open-compiler](https://github.com/XylolabsInc/mblt-open-compiler#regulus) |
| Tenstorrent Tensix | [oTensix](https://github.com/XylolabsInc/oTensix), a model server with Ollama- and OpenAI-style APIs | [tensix-runner](https://github.com/XylolabsInc/tensix-runner) (CLI, and the worker xyloNPU uses), [tensix-kernels](https://github.com/XylolabsInc/tensix-kernels), [tensix-bfp-gptq](https://github.com/XylolabsInc/tensix-bfp-gptq) (quantizer), [tt-strata](https://github.com/XylolabsInc/tt-strata) (mostly 100B+ MoE models on a TT-QuietBox 2) |
| QCS6490 DragonWing | A [QC model repo](https://huggingface.co/collections/Xylolabs/qc-npu-6b20b3ad5ccd0c43fe27dd87); each one includes its run script | QNN context binaries for the Qualcomm Hexagon NPU |
| Apple Neural Engine | [Core ML collection](https://huggingface.co/collections/Xylolabs/core-ml-6b2de88f42edd3aa7ca91c85) | Core ML packages with a run script in each model repo |

Try xyloNPU without a card or a model download. You need Python 3.14, Rust 1.100 or newer, and uv:

```sh
git clone --branch v0.4.0 --depth 1 https://github.com/XylolabsInc/xyloNPU.git && cd xyloNPU
uv venv --python 3.14 && . .venv/bin/activate
uv pip install .
xylo-npu run fixture/tiny-DEEPX "Hello" --mock   # prints: mock dx-m1
```

- [tinygrad-xyloNPU](https://github.com/XylolabsInc/tinygrad-xyloNPU) adds DX-M1, Tensix and QCS6490 DragonWing backends to tinygrad 0.15.0. A supported matmul, Linear or Conv2d runs on the NPU, and tinygrad's CPU kernels run the rest.
- [npu-benchmarks](https://github.com/XylolabsInc/npu-benchmarks) has our speed, power and accuracy measurements for these chips.
- [dx-openpilot](https://github.com/XylolabsInc/dx-openpilot) builds openpilot's driving and driver-monitoring models for the DX-M1.
- [tensix-video](https://github.com/XylolabsInc/tensix-video) decodes and encodes VP9, H.264, HEVC and AV1 on Tensix.
- [pcie-usb-open-driver](https://github.com/XylolabsInc/pcie-usb-open-driver) lets a program on Linux or macOS use a PCIe card in an ASM2464PD dock over USB 3.
- Also here: [Xylolabs-Knowledge-Engine](https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine) (search and answers over Slack, Discord, Google Workspace and Notion), [omnievie-mlx](https://github.com/XylolabsInc/omnievie-mlx) (OmniEVIE-4B retrieval on Apple Silicon), and our forks of [llama.cpp](https://github.com/XylolabsInc/llama.cpp) (OmniEVIE-4B, Ling-3.3-flash, GLM-5.4 and LingDT, each on its own branch), [exllamav3](https://github.com/XylolabsInc/exllamav3) (GLM-5.4 and Ling-3.3-flash, also on branches) and [ffmpeg](https://github.com/XylolabsInc/ffmpeg) (Tensix video codecs).

Our own repos are Apache-2.0, except the drivers (GPL-2.0) and the compiler, runtime and suite for Mobilint (Xylolabs Proprietary License 1.0). The forks keep their upstream licenses. About 1,200 quantized and NPU model repos are on [Hugging Face](https://huggingface.co/Xylolabs).

<details>
<summary><strong>Hugging Face Kernel Hub packages</strong></summary>

Loadable through `kernels.get_kernel` (23 packages across Tenstorrent, DEEPX, and Mobilint ARIES):

- Tenstorrent Tensix (13): [dense-reader-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/dense-reader-Tenstorrent-Tensix), [fast-linear-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/fast-linear-Tenstorrent-Tensix), [fast-rmsnorm-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/fast-rmsnorm-Tenstorrent-Tensix), [gated-group-rmsnorm-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/gated-group-rmsnorm-Tenstorrent-Tensix), [lm-head-topk-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/lm-head-topk-Tenstorrent-Tensix), [moe-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/moe-Tenstorrent-Tensix), [gated-delta-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/gated-delta-Tenstorrent-Tensix), [attention-prep-grouped-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/attention-prep-grouped-Tenstorrent-Tensix), [mhc-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/mhc-Tenstorrent-Tensix), [ple-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/ple-Tenstorrent-Tensix), [strata-moe-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/strata-moe-Tenstorrent-Tensix), [sinkhorn-mhc-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/sinkhorn-mhc-Tenstorrent-Tensix), [gdn-gates-sfpu-Tenstorrent-Tensix](https://huggingface.co/kernels/Xylolabs/gdn-gates-sfpu-Tenstorrent-Tensix)
- DEEPX DX-M1 (5): [packed-linear-DEEPX](https://huggingface.co/kernels/Xylolabs/packed-linear-DEEPX), [fused-ffn-DEEPX](https://huggingface.co/kernels/Xylolabs/fused-ffn-DEEPX), [shortconv-DEEPX](https://huggingface.co/kernels/Xylolabs/shortconv-DEEPX), [cnn-fused-DEEPX](https://huggingface.co/kernels/Xylolabs/cnn-fused-DEEPX), [host-simd-DEEPX](https://huggingface.co/kernels/Xylolabs/host-simd-DEEPX)
- Mobilint ARIES (5): [gemm-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/gemm-Mobilint-ARIES), [fused-mlp-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/fused-mlp-Mobilint-ARIES), [hadamard-quant-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/hadamard-quant-Mobilint-ARIES), [onnx-pack-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/onnx-pack-Mobilint-ARIES), [host-simd-Mobilint-ARIES](https://huggingface.co/kernels/Xylolabs/host-simd-Mobilint-ARIES)

</details>

### What we build

Started from signal research at Seoul National University in 2019; incorporated in December 2025. Our boards run Rust `no_std` firmware and pair acoustic and vibration sensors with PLC and drive telemetry on-device.

| Product | Focus |
|---|---|
| [XyloZero](https://xylolabs.com/en/solutions/xylo-zero/) | Equipment anomaly detection on container-terminal STS cranes, conveyors, and gas turbines |
| [Battery Early Warning](https://xylolabs.com/en/solutions/battery-early-warning/) | Acoustic detection of thermal-runaway precursors in AGV, AMR, and ESS packs |
| [Autonomy & Robotics](https://xylolabs.com/en/solutions/robotics/) | On-device AI for patrol robots, drones, VLA manipulation, and crane automation |
| [NPU Model Optimization](https://xylolabs.com/en/solutions/npu-model-optimization/) | Quantization, kernels, drivers, runtimes, and compilers for edge NPUs |

### Organization Stats

<!-- STATS_START -->

| Metric | Value | Metric | Value |
|--------|-------|--------|-------|
| **Estimated LOC** | 17.5M | **Active days (1y)** | 366 |
| **Total Commits** | 61.3K | **Avg / week (90d)** | 2.3K |
| **Commits (30d)** | 17.2K | **Peak weekday** | Tue |
| **Contributors** | 4 | | |

#### Languages

![Language Bar](assets/langbar.svg)

![Languages](assets/languages.svg)

#### Activity (last 52 weeks)

![Activity Heatmap](assets/heatmap.svg)

<sub>Peak day: 2026-12-22 with 2872 commits.</sub>

#### Weekly Activity Pattern

![Weekly Punch Card](assets/punchcard.svg)

<sub>Peak hour: Tue 12:00 KST (777 commits).</sub>

#### Contributor Insights

![Contributors](assets/contributors.svg)

<sub>Last updated: 2026-12-31</sub>
<!-- STATS_END -->

### Trademarks

Independent community projects; not affiliated with, endorsed by, or sponsored by Tenstorrent Inc., DEEPX Co., Ltd., Mobilint, Inc., or Qualcomm Incorporated. Tenstorrent, Tensix, Blackhole, Wormhole, DEEPX, DX-M1, Mobilint, ARIES, REGULUS, Qualcomm, Dragonwing, and Hexagon are trademarks or registered trademarks of their respective owners.
Apple and Core ML are trademarks of Apple Inc.

Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
