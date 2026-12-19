<h1 align="center">MIND: Automated Optimization Modeling via a Localizable Error-Driven Perspective</h1>

<p align="center">
  <a href="https://openreview.net/forum?id=u5zgxuaTtH"><img src="https://img.shields.io/badge/OpenReview-ICLR%202027-4054a1.svg" alt="OpenReview"></a>
  <a href="https://arxiv.org/abs/2602.11164"><img src="https://img.shields.io/badge/arXiv-2602.11164-b31b1b.svg" alt="arXiv"></a>
  <a href="https://huggingface.co/Elliote99/MIND-Qwen3-8B"><img src="https://img.shields.io/badge/Model-Hugging%20Face-f5b700.svg" alt="Model"></a>
  <a href="https://huggingface.co/datasets/Elliote99/MIND-training-datasets"><img src="https://img.shields.io/badge/Dataset-Hugging%20Face-f5b700.svg" alt="Dataset"></a>
</p>

<p align="center">
  <a href="https://www.fudan.edu.cn/"><img src="docs/assets/affiliations/fudan.png" width="96" alt="Fudan University" title="Fudan University" align="middle"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.noahlab.com.hk/"><img src="docs/assets/affiliations/noahs-ark-lab.png" width="105" alt="Huawei Noah’s Ark Lab" title="Huawei Noah’s Ark Lab" align="middle"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.ustc.edu.cn/"><img src="docs/assets/affiliations/ustc.png" width="96" alt="University of Science and Technology of China" title="University of Science and Technology of China" align="middle"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.jihualab.ac.cn/"><img src="docs/assets/affiliations/jihua.png" width="209" alt="Ji Hua Laboratory" title="Ji Hua Laboratory" align="middle"></a>
</p>

## Timeline

- [2026/12/19] 🎉 **We announced that MIND was accepted at [ICLR 2027](https://openreview.net/forum?id=u5zgxuaTtH)!**
- [2026/01/17] 📄 **We submitted the [MIND preprint](https://arxiv.org/abs/2602.11164) to arXiv.**

## Overview

MIND is an error-driven framework for training language models to translate natural-language optimization problems into mathematical models. It uses localized modeling errors to guide training-data synthesis and post-training.
<p align="center">
  <a href="docs/assets/dfpo-overview.png"><img src="docs/assets/dfpo-overview.png" width="900" alt="DFPO post-training workflow with reinforcement learning and a dynamic supervised fine-tuning branch"></a>
</p>
<p align="center"><em>Figure 4 from the paper. DFPO activates supervised refinement when every rollout in a group is incorrect.</em></p>


## Benchmark results

**Table 1.** Performance comparison on six benchmarks (Pass@1 ↑). [OpenReview](https://openreview.net/forum?id=u5zgxuaTtH)

| Category | Methods | NL4Opt | IndustryOR | EasyLP | ComplexLP | OptMATH | OptiBench | Macro AVG |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Proprietary** | GPT-5.5 | 96.7% | 61.0% | 94.4% | 91.6% | 53.0% | 68.9% | 77.6% |
| | Claude-Opus-4.7 | 85.3% | 60.0% | 83.8% | 77.3% | 54.2% | 59.1% | 70.0% |
| **Open-Source** | Deepseek-V3\* | 95.9% | 37.0% | 88.3% | 50.2% | 44.0% | 71.6% | 64.5% |
| | Deepseek-R1\* | 82.4% | 45.0% | 87.2% | 67.9% | 40.4% | 66.4% | 61.9% |
| | Qwen2.5-7B-Instruct | 89.0% | 27.0% | 89.4% | 31.5% | 3.0% | 53.2% | 48.9% |
| | Qwen3-8B | 72.2% | 17.0% | 76.8% | 17.2% | 7.2% | 36.5% | 37.8% |
| **TTS-based** | Autoformulator\* | 92.6% | 48.0% | - | 62.3% | - | - | - |
| | Chain-of-Experts\* | 64.2% | - | - | 40.2% | - | - | - |
| | OptiMUS\* | 78.8% | 31.0% | 77.0% | 43.6% | 20.2% | 45.8% | 49.4% |
| **Fine-Tuning** | ORLM-Llama3-8B\* | 85.7% | 24.0% | 82.3% | 37.4% | 2.6% | 51.1% | 47.2% |
| | Step-Opt-Llama3-8B\* | 84.5% | 36.4% | 85.3% | 61.6% | - | - | - |
| | LLMOPT-Qwen2.5-14B\* | 80.3% | 29.0% | 89.5% | 44.1% | 12.5% | 53.8% | 51.1% |
| | OptMATH-Qwen2.5-7B\* | 94.7% | 20.0% | 86.5% | 51.2% | 24.4% | 57.9% | 55.8% |
| | OptMATH-Qwen2.5-32B\* | 95.9% | 31.0% | 89.9% | 54.1% | 34.7% | 66.1% | 62.0% |
| **RLVR** | SIRL-Qwen2.5-7B\* | 96.3% | 38.0% | 91.7% | 51.7% | 30.5% | 58.0% | 61.0% |
| | SIRL-Qwen2.5-32B\* | 98.0% | 48.0% | 94.6% | 61.1% | 45.8% | 67.4% | 69.2% |
| | StepORLM-Qwen3-8B | 89.8% | 40.0% | 89.9% | 52.2% | 14.5% | 56.5% | 57.2% |
| **Ours** | **MIND-Qwen2.5-7B** | 96.7% | 38.0% | 92.2% | 60.1% | 36.7% | 56.7% | 63.4% |
| | **MIND-Qwen3-8B** | 95.1% | 52.0% | 92.7% | 76.8% | 41.0% | 62.1% | 70.0% |

\* marks results taken from the original or reproduced papers. A dash indicates an unreported result.

**Note.** StepORLM-Qwen3-8B is re-evaluated using the paper’s 10⁻⁶ criterion instead of its default 0.05 absolute error tolerance.

## Citation

```bibtex
@inproceedings{liu2027mind,
  title   = {Automated Optimization Modeling via a Localizable Error-Driven Perspective},
  author  = {Liu, Weiting and Wu, Han and Kuang, Yufei and Han, Xiongwei and Zhong, Tao and Feng, Jianfeng and Lu, Wenlian},
  booktitle = {International Conference on Learning Representations},
  year    = {2027},
  url     = {https://openreview.net/forum?id=u5zgxuaTtH}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=weiting24/MIND&type=date&legend=top-left)](https://www.star-history.com/#weiting24/MIND&type=date&legend=top-left)
