<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mark_dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/mark_light.png" />
    <img src="assets/mark_light.png" width="80" alt="Xylolabs" />
  </picture>
  <h1>Xylolabs Inc.</h1>
  <p><strong>On-device AI models that catch equipment faults and run robots.</strong></p>
  <p>AI models, sensors and robots for port cranes, power plants and factories.</p>
  <img src="https://img.shields.io/badge/Rust-dea584?style=flat-square&logo=rust&logoColor=white" alt="Rust" />
  <img src="https://img.shields.io/badge/Python-3572a5?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178c6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-61dafb?style=flat-square&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <br/><br/>
  <a href="https://xylolabs.com/en/"><img src="https://img.shields.io/badge/xylolabs.com-website-0d1117?style=flat-square&logo=safari&logoColor=white" alt="Website" /></a>
  <a href="https://xylolabs.com/en/contact/?type=poc"><img src="https://img.shields.io/badge/Request_a-PoC-0d1117?style=flat-square" alt="Request a PoC" /></a>
  <a href="https://huggingface.co/Xylolabs"><img src="https://img.shields.io/badge/Hugging_Face-models-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <p>The model quantizations we publish on <a href="https://huggingface.co/Xylolabs">Hugging Face</a> are a hobby, not part of our business.</p>
</div>

---

### AI Models

- **On-device AI models**: anomaly models on our sensors, and speech, sound, vision and language models on the Tensix NPU in our robot development kits, not in the cloud
- **NPU and AI model optimization**: open LLMs quantized to block floating-point (BFP4/BFP8) with GPTQ, run with our own NPU kernels and an on-device runner. Open: [quantizer](https://github.com/XylolabsInc/tensix-bfp-gptq) · [kernels](https://github.com/XylolabsInc/tensix-kernels) · [runner](https://github.com/XylolabsInc/tensix-runner)

### Platforms

| Platform | What it does |
|----------|--------------|
| [**NPU & AI Model Optimization**](https://xylolabs.com/en/solutions/npu-model-optimization/) | Quantizes LLMs, VLMs and speech models to edge NPU formats and runs them on the device with our own kernels and runtime |
| [**XyloZero**](https://xylolabs.com/en/solutions/xylo-zero/) | Edge AI that reads sensor signals with PLC and drive data to catch equipment anomalies early |
| [**Battery Fire Early Detection**](https://xylolabs.com/en/solutions/battery-early-warning/) | Hears the acoustic precursors of thermal runaway in AGV, AMR and ESS batteries |
| [**Autonomy & Robotics**](https://xylolabs.com/en/solutions/robotics/) | On-device AI for robot and drone patrols, VLA manipulation learning and port crane autonomy |

### In the Field

- **Ports**: STS crane condition monitoring at a Korean container terminal, in operation
- **Power**: conveyor monitoring pilot and gas turbine predictive maintenance PoC
- **Manufacturing**: battery fire precursor validation and shipyard equipment PoC
- **Public**: 2026 on-device AI public service pilot with robots and drones

### Core Tech

- **Sensor hardware**: in-house multi-sensor boards with Rust `no_std` firmware
- **Data platform**: streams high-resolution audio and sensor data from edge devices

### Company

Started as signal research at Seoul National University in 2019, incorporated in December 2025. Patent pending on multimodal data acquisition for anomaly detection.

**Programs:** MYSC EMA Original 2026 · BNK 2026 CHAIN-G · CMK Impactpreneur Cohort 14 · Shinhan BLUEWAVE Cohort 12 · MYSC Marine Accelerator Program

### Repositories

<!-- REPOS_START -->

| Repository | Description | Language |
|-----------|-------------|----------|
| [**.github**](https://github.com/XylolabsInc/.github) |  |  |
| [**ffmpeg**](https://github.com/XylolabsInc/ffmpeg) | FFmpeg 9.1 fork with libtensixvideo (VP9, H.264, HEVC, AV1) hardware codec support | `C` |
| [**llama.cpp**](https://github.com/XylolabsInc/llama.cpp) | llama.cpp fork with OmniEVIE-4B multi-vector embedding support on the omnievie branch |  |
| [**omnievie-mlx**](https://github.com/XylolabsInc/omnievie-mlx) | Run Tencent's OmniEVIE-4B multi-vector retrieval model in MLX on mlx-vlm | `Python` |
| [**oTensix**](https://github.com/XylolabsInc/oTensix) | Pull, run and serve LLMs on Tenstorrent Tensix chips with Ollama- and OpenAI-style HTTP APIs | `Swift` |
| [**tensix-bfp-gptq**](https://github.com/XylolabsInc/tensix-bfp-gptq) | Quantize Hugging Face LLMs to Tenstorrent TT-NN's BFP4 and BFP8 formats with GPTQ | `Python` |
| [**tensix-kernels**](https://github.com/XylolabsInc/tensix-kernels) | Device kernels for LLM inference on Tenstorrent Tensix NPUs, launched from Python through ttnn | `Python` |
| [**tensix-runner**](https://github.com/XylolabsInc/tensix-runner) | Run Xylolabs' BFP4 and BFP8 LLM exports on Tenstorrent Tensix chips through TT-NN | `Python` |
| [**tensix-video**](https://github.com/XylolabsInc/tensix-video) | VP9, H.264, HEVC, and AV1 video decoding and encoding on Tenstorrent Tensix | `C++` |
| [**Xylolabs-Knowledge-Engine**](https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine) | Unified knowledge base engine: continuously ingests Slack, Google Workspace and Notion into a searchable AI knowledge base with a Slack bot interface | `JavaScript` |

<!-- REPOS_END -->

### Organization Stats

<!-- STATS_START -->

| Metric | Value | Metric | Value |
|--------|-------|--------|-------|
| **Estimated LOC** | 11.9M | **Active days (1y)** | 366 |
| **Total Commits** | 43.4K | **Avg / week (90d)** | 2.5K |
| **Commits (30d)** | 16.5K | **Peak weekday** | Tue |
| **Contributors** | 4 | | |

#### Languages

![Language Bar](assets/langbar.svg)

![Languages](assets/languages.svg)

#### Activity (last 52 weeks)

![Activity Heatmap](assets/heatmap.svg)

<sub>Peak day: 2026-11-10 with 1633 commits.</sub>

#### Weekly Activity Pattern

![Weekly Punch Card](assets/punchcard.svg)

<sub>Peak hour: Tue 16:00 KST (705 commits).</sub>

#### Contributor Insights

![Contributors](assets/contributors.svg)

<sub>Last updated: 2026-12-08</sub>
<!-- STATS_END -->

---

<div align="center">
  <a href="https://xylolabs.com/en/">xylolabs.com</a>
</div>
