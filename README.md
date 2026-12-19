# MIND: Automated Optimization Modeling via a Localizable Error-Driven Perspective

[![OpenReview](https://img.shields.io/badge/OpenReview-ICLR%202027-4054a1.svg)](https://openreview.net/forum?id=u5zgxuaTtH)
[![arXiv](https://img.shields.io/badge/arXiv-2602.11164-b31b1b.svg)](https://arxiv.org/abs/2602.11164)
[![Project Page](https://img.shields.io/badge/Project%20Page-MIND-28665b.svg)](https://weiting24.github.io/MIND/)
[![Model](https://img.shields.io/badge/Model-Hugging%20Face-f5b700.svg)](https://huggingface.co/Elliote99/MIND-Qwen3-8B)
[![Dataset](https://img.shields.io/badge/Dataset-Hugging%20Face-f5b700.svg)](https://huggingface.co/datasets/Elliote99/MIND-training-datasets)

**Accepted at ICLR 2027**

Weiting Liu, Han Wu, Yufei Kuang, Xiongwei Han, Tao Zhong, Jianfeng Feng, and Wenlian Lu

## Overview

MIND is an error-driven framework for training language models to translate natural-language optimization problems into mathematical models. It uses localized modeling errors to guide training-data synthesis and post-training.

## Model and training data

- [MIND-Qwen3-8B](https://huggingface.co/Elliote99/MIND-Qwen3-8B)
- [MIND training dataset](https://huggingface.co/datasets/Elliote99/MIND-training-datasets)

## Code release

Code and reproduction instructions are forthcoming.

## Benchmark results

Selected results from Table 1. Scores are zero-shot Pass@1 with greedy decoding.

| Model | NL4Opt | IndustryOR | EasyLP | ComplexLP | OptMATH | OptiBench | Macro avg. |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen2.5-7B-Instruct | 89.0% | 27.0% | 89.4% | 31.5% | 3.0% | 53.2% | 48.9% |
| Qwen3-8B | 72.2% | 17.0% | 76.8% | 17.2% | 7.2% | 36.5% | 37.8% |
| MIND-Qwen2.5-7B | 96.7% | 38.0% | 92.2% | 60.1% | 36.7% | 56.7% | 63.4% |
| MIND-Qwen3-8B | 95.1% | 52.0% | 92.7% | 76.8% | 41.0% | 62.1% | 70.0% |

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
