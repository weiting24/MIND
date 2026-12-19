<h1 align="center">MIND: Automated Optimization Modeling via a Localizable Error-Driven Perspective</h1>

<p align="center"><strong>ICLR 2027</strong></p>

<p align="center">
  <a href="https://openreview.net/forum?id=u5zgxuaTtH"><img src="https://img.shields.io/badge/OpenReview-ICLR%202027-4054a1.svg" alt="OpenReview"></a>
  <a href="https://arxiv.org/abs/2602.11164"><img src="https://img.shields.io/badge/arXiv-2602.11164-b31b1b.svg" alt="arXiv"></a>
  <a href="https://huggingface.co/Elliote99/MIND-Qwen3-8B"><img src="https://img.shields.io/badge/Model-Hugging%20Face-f5b700.svg" alt="Model"></a>
  <a href="https://huggingface.co/datasets/Elliote99/MIND-training-datasets"><img src="https://img.shields.io/badge/Dataset-Hugging%20Face-f5b700.svg" alt="Dataset"></a>
</p>

<p align="center">Weiting Liu, Han Wu, Yufei Kuang, Xiongwei Han, Tao Zhong, Jianfeng Feng, and Wenlian Lu</p>

## Timeline

- **ICLR 2027** — MIND was accepted at ICLR 2027. [OpenReview](https://openreview.net/forum?id=u5zgxuaTtH)
- **2026-01-17** — The MIND preprint was first submitted to arXiv. [arXiv](https://arxiv.org/abs/2602.11164)

## Overview

MIND is an error-driven framework for training language models to translate natural-language optimization problems into mathematical models. It uses localized modeling errors to guide training-data synthesis and post-training.

## Model and training data

- [MIND-Qwen3-8B](https://huggingface.co/Elliote99/MIND-Qwen3-8B)
- [MIND training dataset](https://huggingface.co/datasets/Elliote99/MIND-training-datasets)

## Code release

Code and reproduction instructions are forthcoming.

## Benchmark results

Table 1. Zero-shot Pass@1 with greedy decoding across six benchmarks.

| Model | NL4Opt | IndustryOR | EasyLP | ComplexLP | OptMATH | OptiBench | Macro avg. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| GPT-5.5 | 96.7% | 61.0% | 94.4% | 91.6% | 53.0% | 68.9% | 77.6% |
| Claude-Opus-4.7 | 85.3% | 60.0% | 83.8% | 77.3% | 54.2% | 59.1% | 70.0% |
| Deepseek-V3\* | 95.9% | 37.0% | 88.3% | 50.2% | 44.0% | 71.6% | 64.5% |
| Deepseek-R1\* | 82.4% | 45.0% | 87.2% | 67.9% | 40.4% | 66.4% | 61.9% |
| Qwen2.5-7B-Instruct | 89.0% | 27.0% | 89.4% | 31.5% | 3.0% | 53.2% | 48.9% |
| Qwen3-8B | 72.2% | 17.0% | 76.8% | 17.2% | 7.2% | 36.5% | 37.8% |
| Autoformulator\* | 92.6% | 48.0% | - | 62.3% | - | - | - |
| Chain-of-Experts\* | 64.2% | - | - | 40.2% | - | - | - |
| OptiMUS\* | 78.8% | 31.0% | 77.0% | 43.6% | 20.2% | 45.8% | 49.4% |
| ORLM-Llama3-8B\* | 85.7% | 24.0% | 82.3% | 37.4% | 2.6% | 51.1% | 47.2% |
| Step-Opt-Llama3-8B\* | 84.5% | 36.4% | 85.3% | 61.6% | - | - | - |
| LLMOPT-Qwen2.5-14B\* | 80.3% | 29.0% | 89.5% | 44.1% | 12.5% | 53.8% | 51.1% |
| OptMATH-Qwen2.5-7B\* | 94.7% | 20.0% | 86.5% | 51.2% | 24.4% | 57.9% | 55.8% |
| OptMATH-Qwen2.5-32B\* | 95.9% | 31.0% | 89.9% | 54.1% | 34.7% | 66.1% | 62.0% |
| SIRL-Qwen2.5-7B\* | 96.3% | 38.0% | 91.7% | 51.7% | 30.5% | 58.0% | 61.0% |
| SIRL-Qwen2.5-32B\* | 98.0% | 48.0% | 94.6% | 61.1% | 45.8% | 67.4% | 69.2% |
| StepORLM-Qwen3-8B | 89.8% | 40.0% | 89.9% | 52.2% | 14.5% | 56.5% | 57.2% |
| **MIND-Qwen2.5-7B** | 96.7% | 38.0% | 92.2% | 60.1% | 36.7% | 56.7% | 63.4% |
| **MIND-Qwen3-8B** | 95.1% | 52.0% | 92.7% | 76.8% | 41.0% | 62.1% | 70.0% |

An asterisk marks results from the original paper or a reproduction. A dash indicates an unreported result. StepORLM-Qwen3-8B was re-evaluated using an absolute objective error tolerance of 10⁻⁶ (default: 0.05).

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

## License

The software in this repository is available under the [MIT License](LICENSE). Model weights and training data are governed by the terms on their respective Hugging Face repositories.

## Star History

[View stargazers on GitHub](https://github.com/weiting24/MIND/stargazers)
