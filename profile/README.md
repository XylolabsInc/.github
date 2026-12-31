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

[Model Zoo](https://modelzoo.xylolabs.com) · [Hugging Face](https://huggingface.co/Xylolabs) · [Website](https://xylolabs.com/en/)

### NPU stack

[xyloNPU](https://github.com/XylolabsInc/xyloNPU) runs language models on the DX-M1, the MLA100, Tenstorrent cards and the Apple Neural Engine.

| Chip | Start with |
|---|---|
| DEEPX DX-M1 | [dx-open-suite](https://github.com/XylolabsInc/dx-open-suite): driver, runtime and compiler |
| Mobilint ARIES (MLA100) | [mblt-open-suite](https://github.com/XylolabsInc/mblt-open-suite): driver, runtime and compiler |
| Mobilint REGULUS (MLD-R1) | [regulus-open-driver](https://github.com/XylolabsInc/regulus-open-driver): Linux USB driver, in development |
| Tenstorrent Tensix | [oTensix](https://github.com/XylolabsInc/oTensix) (model server), [tensix-runner](https://github.com/XylolabsInc/tensix-runner) (CLI), [tt-strata](https://github.com/XylolabsInc/tt-strata) (large MoE models) |
| QCS6490 DragonWing | [QC models](https://huggingface.co/collections/Xylolabs/qc-npu-6b20b3ad5ccd0c43fe27dd87), each with a run script |
| Apple Neural Engine | [Core ML models](https://huggingface.co/collections/Xylolabs/core-ml-6b2de88f42edd3aa7ca91c85), each with a run script |

Also here: [npu-benchmarks](https://github.com/XylolabsInc/npu-benchmarks), [tinygrad-xyloNPU](https://github.com/XylolabsInc/tinygrad-xyloNPU), [dx-openpilot](https://github.com/XylolabsInc/dx-openpilot), [tensix-video](https://github.com/XylolabsInc/tensix-video), [pcie-usb-open-driver](https://github.com/XylolabsInc/pcie-usb-open-driver), [omnievie-mlx](https://github.com/XylolabsInc/omnievie-mlx) and [Xylolabs-Knowledge-Engine](https://github.com/XylolabsInc/Xylolabs-Knowledge-Engine).

### Products

[XyloZero](https://xylolabs.com/en/solutions/xylo-zero/) (equipment fault detection), [Battery Early Warning](https://xylolabs.com/en/solutions/battery-early-warning/), [Autonomy & Robotics](https://xylolabs.com/en/solutions/robotics/) and [NPU Model Optimization](https://xylolabs.com/en/solutions/npu-model-optimization/).

<details>
<summary>Organization stats</summary>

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

</details>

### Trademarks

Independent community projects; not affiliated with, endorsed by, or sponsored by Tenstorrent Inc., DEEPX Co., Ltd., Mobilint, Inc., or Qualcomm Incorporated. Tenstorrent, Tensix, Blackhole, Wormhole, DEEPX, DX-M1, Mobilint, ARIES, REGULUS, Qualcomm, Dragonwing, and Hexagon are trademarks or registered trademarks of their respective owners.
Apple and Core ML are trademarks of Apple Inc.

Copyright (c) 2026 Jiyong Youn (hletrd), Xylolabs Inc.
