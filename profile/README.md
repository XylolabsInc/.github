<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mark_light.png" />
    <img src="assets/mark_light.png" width="80" alt="Xylolabs" />
  </picture>
  <h1>Xylolabs Inc.</h1>
  <p><strong>On-device AI models that catch equipment faults and run robots.</strong></p>
  <p>AI models, sensors and robots for port cranes, power plants and factories.</p>
  <p>Rust · Python · TypeScript · React · PostgreSQL</p>
  <p><a href="https://xylolabs.com/en/">Website</a> · <a href="https://xylolabs.com/en/contact/?type=poc">Request a PoC</a> · <a href="https://huggingface.co/Xylolabs">Hugging Face</a></p>
  <p>The model quantizations we publish on <a href="https://huggingface.co/Xylolabs">Hugging Face</a> are a hobby, not part of our business.</p>
</div>

---

### AI Models

We build on-device anomaly models for our sensors, plus speech, sound, vision, driving, and language models for edge NPUs (Tenstorrent Tensix, DEEPX, Mobilint ARIES, Qualcomm) without cloud offload.

Our open NPU stack covers BFP4/BFP8 GPTQ and Strata quantization, custom Tensix kernels, zero-vendor-library DEEPX and Mobilint ARIES drivers, runtimes, and compilers, and reproducible on-device benchmarks: [benchmarks](https://github.com/XylolabsInc/npu-benchmarks) · [tensix-kernels](https://github.com/XylolabsInc/tensix-kernels) · [tensix-runner](https://github.com/XylolabsInc/tensix-runner) · [tt-strata](https://github.com/XylolabsInc/tt-strata) · [tensix-bfp-gptq](https://github.com/XylolabsInc/tensix-bfp-gptq) · [oTensix](https://github.com/XylolabsInc/oTensix) · [tensix-video](https://github.com/XylolabsInc/tensix-video) · [dx-open-suite](https://github.com/XylolabsInc/dx-open-suite) · [dx-openpilot](https://github.com/XylolabsInc/dx-openpilot) · [dx-open-driver](https://github.com/XylolabsInc/dx-open-driver) · [dx-open-runtime](https://github.com/XylolabsInc/dx-open-runtime) · [dx-open-compiler](https://github.com/XylolabsInc/dx-open-compiler) · [aries-open-suite](https://github.com/XylolabsInc/aries-open-suite) · [aries-open-driver](https://github.com/XylolabsInc/aries-open-driver) · [aries-open-runtime](https://github.com/XylolabsInc/aries-open-runtime) · [aries-open-compiler](https://github.com/XylolabsInc/aries-open-compiler) · [Hugging Face](https://huggingface.co/Xylolabs)

### Platforms

| Platform | What it does |
|----------|--------------|
| [**NPU & AI Model Optimization**](https://xylolabs.com/en/solutions/npu-model-optimization/) | Quantizes LLMs, VLMs and speech models to edge NPU formats and runs them on the device with our own kernels and runtime |
| [**XyloZero**](https://xylolabs.com/en/solutions/xylo-zero/) | Edge AI that reads sensor signals with PLC and drive data to catch equipment anomalies early |
| [**Battery Fire Early Detection**](https://xylolabs.com/en/solutions/battery-early-warning/) | Hears the acoustic precursors of thermal runaway in AGV, AMR and ESS batteries |
| [**Autonomy & Robotics**](https://xylolabs.com/en/solutions/robotics/) | On-device AI for robot and drone patrols, VLA manipulation learning and port crane autonomy |

### In the Field

| Sector | Deployment |
|--------|------------|
| Ports | STS crane condition monitoring at a Korean container terminal, in operation |
| Power | Conveyor monitoring pilot and gas turbine predictive maintenance PoC |
| Manufacturing | Battery fire precursor validation and shipyard equipment PoC |
| Public | 2026 on-device AI public service pilot with robots and drones |

### Core Tech

In-house multi-sensor hardware boards run Rust `no_std` firmware and stream high-resolution audio and sensor telemetry from edge devices into our data platform.

### Company

Started as signal research at Seoul National University in 2019, incorporated in December 2025. Patent pending on multimodal data acquisition for anomaly detection.

**Programs:** MYSC EMA Original 2026 · BNK 2026 CHAIN-G · CMK Impactpreneur Cohort 14 · Shinhan BLUEWAVE Cohort 12 · MYSC Marine Accelerator Program

### Repositories

<!-- REPOS_START -->

| Repository | Description | Language |
|-----------|-------------|----------|
| [**.github**](https://github.com/XylolabsInc/.github) |  |  |
| [**aries-open-compiler**](https://github.com/XylolabsInc/aries-open-compiler) | Open-source ONNX-to-MXQ compiler (mxcc) for Mobilint ARIES (MLA100) NPUs, written in Rust | `Rust` |
| [**aries-open-driver**](https://github.com/XylolabsInc/aries-open-driver) | Open-source Linux PCIe kernel driver for Mobilint ARIES (MLA100) NPUs | `C` |
| [**aries-open-runtime**](https://github.com/XylolabsInc/aries-open-runtime) | Open-source Rust runtime for Mobilint ARIES (MLA100) NPUs | `Rust` |
| [**aries-open-suite**](https://github.com/XylolabsInc/aries-open-suite) | Open-source Linux driver, Rust runtime, and ONNX-to-MXQ compiler suite for Mobilint ARIES (MLA100) NPUs | `Makefile` |
| [**dx-open-compiler**](https://github.com/XylolabsInc/dx-open-compiler) | Open-source ONNX-to-DXNN compiler for DEEPX NPUs, written in Rust | `Rust` |
| [**dx-open-driver**](https://github.com/XylolabsInc/dx-open-driver) | dxm1-open: Linux DKMS driver patches for the DEEPX DX-M1 NPU over PCIe and Thunderbolt/USB4 | `Shell` |
| [**dx-open-runtime**](https://github.com/XylolabsInc/dx-open-runtime) | Open-source Rust runtime for DEEPX NPUs: runs DXNN v9 models on DX-M1 without libdxrt | `Rust` |
| [**dx-open-suite**](https://github.com/XylolabsInc/dx-open-suite) | Open-source Linux DKMS driver, Rust runtime, and ONNX-to-DXNN compiler suite for DEEPX DX-M1 NPUs | `Makefile` |
| [**dx-openpilot**](https://github.com/XylolabsInc/dx-openpilot) | commaai/openpilot models compiled for DEEPX NPUs (DX-M1 today) | `Python` |
| [**ffmpeg**](https://github.com/XylolabsInc/ffmpeg) | FFmpeg 9.1 fork with libtensixvideo (VP9, H.264, HEVC, AV1) hardware codec support | `C` |
| [**llama.cpp**](https://github.com/XylolabsInc/llama.cpp) | llama.cpp fork with OmniEVIE-4B multi-vector embedding support on the omnievie branch |  |
| [**npu-benchmarks**](https://github.com/XylolabsInc/npu-benchmarks) | On-device AI benchmarks for Tenstorrent Blackhole, DEEPX, and Qualcomm | `Python` |
| [**omnievie-mlx**](https://github.com/XylolabsInc/omnievie-mlx) | Run Tencent's OmniEVIE-4B multi-vector retrieval model in MLX on mlx-vlm | `Python` |
| [**oTensix**](https://github.com/XylolabsInc/oTensix) | Pull, run and serve LLMs on Tenstorrent Tensix chips with Ollama- and OpenAI-style HTTP APIs | `Swift` |
| [**tensix-bfp-gptq**](https://github.com/XylolabsInc/tensix-bfp-gptq) | Quantize Hugging Face LLMs to Tenstorrent TT-NN's BFP4 and BFP8 formats with GPTQ | `Python` |
| [**tensix-kernels**](https://github.com/XylolabsInc/tensix-kernels) | Device kernels for LLM inference on Tenstorrent Tensix NPUs, launched from Python through ttnn | `C++` |
| [**tensix-runner**](https://github.com/XylolabsInc/tensix-runner) | Run Xylolabs' BFP4 and BFP8 LLM exports on Tenstorrent Tensix chips through TT-NN | `Python` |
| [**tensix-video**](https://github.com/XylolabsInc/tensix-video) | VP9, H.264, HEVC, and AV1 video decoding and encoding on Tenstorrent Tensix | `C` |
| [**tt-strata**](https://github.com/XylolabsInc/tt-strata) | Strata quantization, Blackhole kernels, and multi-chip LLM runners for Tenstorrent | `Python` |
| [**Xylolabs-Knowledge-Engine**](https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine) | Ingests Slack, Google Workspace, and Notion into a searchable knowledge base with a Slack bot | `JavaScript` |

<!-- REPOS_END -->

### Organization Stats

<!-- STATS_START -->

| Metric | Value | Metric | Value |
|--------|-------|--------|-------|
| **Estimated LOC** | 12.5M | **Active days (1y)** | 366 |
| **Total Commits** | 45.3K | **Avg / week (90d)** | 1.2K |
| **Commits (30d)** | 2.5K | **Peak weekday** | Tue |
| **Contributors** | 4 | | |

#### Languages

![Language Bar](assets/langbar.svg)

![Languages](assets/languages.svg)

#### Activity (last 52 weeks)

![Activity Heatmap](assets/heatmap.svg)

<sub>Peak day: 2026-11-04 with 791 commits.</sub>

#### Weekly Activity Pattern

![Weekly Punch Card](assets/punchcard.svg)

<sub>Peak hour: Tue 16:00 KST (578 commits).</sub>

#### Contributor Insights

![Contributors](assets/contributors.svg)

<sub>Last updated: 2026-12-15</sub>
<!-- STATS_END -->

### Trademarks

Independent community projects; not affiliated with, endorsed by, or sponsored by Tenstorrent Inc., DEEPX Co., Ltd., Mobilint, Inc., or Qualcomm Incorporated. Tenstorrent, Tensix, Blackhole, Wormhole, DEEPX, DX-M1, Mobilint, ARIES, Qualcomm, Dragonwing, and Hexagon are trademarks or registered trademarks of their respective owners.

---

<div align="center">
  <a href="https://xylolabs.com/en/">xylolabs.com</a>
</div>

Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
