<h1 align="center">MIND: Automated Optimization Modeling via a Localizable Error-Driven Perspective</h1>

<p align="center">
  <a href="https://openreview.net/forum?id=u5zgxuaTtH"><img src="https://img.shields.io/badge/OpenReview-ICLR%202027-4054a1.svg" alt="OpenReview"></a>
  <a href="https://arxiv.org/abs/2602.11164"><img src="https://img.shields.io/badge/arXiv-2602.11164-b31b1b.svg" alt="arXiv"></a>
  <a href="https://huggingface.co/Elliote99/MIND-Qwen3-8B"><img src="https://img.shields.io/badge/Model-Hugging%20Face-f5b700.svg" alt="Model"></a>
  <a href="https://huggingface.co/datasets/Elliote99/MIND-training-datasets"><img src="https://img.shields.io/badge/Dataset-Hugging%20Face-f5b700.svg" alt="Dataset"></a>
</p>

<p align="center">
  <a href="https://www.fudan.edu.cn/"><img src="docs/assets/affiliations/fudan.png" width="96" alt="Fudan University" title="Fudan University" align="middle"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.noahlab.com.hk/"><img src="docs/assets/affiliations/noahs-ark-symbol.png" width="105" alt="Noah’s Ark Lab" title="Noah’s Ark Lab" align="middle"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.ustc.edu.cn/"><img src="docs/assets/affiliations/ustc.png" width="96" alt="University of Science and Technology of China" title="University of Science and Technology of China" align="middle"></a>&nbsp;&nbsp;&nbsp;
  <a href="https://www.jihualab.ac.cn/"><img src="docs/assets/affiliations/jihua.png" width="209" alt="Ji Hua Laboratory" title="Ji Hua Laboratory" align="middle"></a>
</p>

## Timeline

- [2026/12/19] 🤗 **Model & Dataset Release** · [MIND-Qwen3-8B](https://huggingface.co/Elliote99/MIND-Qwen3-8B) and the [MIND training dataset](https://huggingface.co/datasets/Elliote99/MIND-training-datasets) are available on Hugging Face.
- [2026/12/19] 🎉 **We announced that MIND was accepted at [ICLR 2027](https://openreview.net/forum?id=u5zgxuaTtH)!**
- [2026/01/17] 📄 **We submitted the [MIND preprint](https://arxiv.org/abs/2602.11164) to arXiv.**

## Overview

MIND is an error-driven framework for training language models to translate natural-language optimization problems into mathematical models. It uses localized modeling errors to guide training-data synthesis and post-training.

Across six benchmarks, MIND improves Qwen3-8B’s macro-average Pass@1 from **37.8% to 70.0%**, a gain of **32.2 percentage points**.

<p align="center">
  <a href="docs/assets/dfpo-overview.png"><img src="docs/assets/dfpo-overview.png" width="900" alt="DFPO post-training workflow with reinforcement learning and a dynamic supervised fine-tuning branch"></a>
</p>
<p align="center"><em>Figure 4 from the paper. DFPO activates supervised refinement when every rollout in a group is incorrect.</em></p>

## Benchmark results

**Table 1.** Performance comparison on six benchmarks (Pass@1 ↑). [OpenReview](https://openreview.net/forum?id=u5zgxuaTtH)

<table>
  <thead>
    <tr><th align="left">Method</th><th>Macro AVG</th><th>NL4Opt</th><th>IndustryOR</th><th>EasyLP</th><th>ComplexLP</th><th>OptMATH</th><th>OptiBench</th></tr>
  </thead>
  <tbody>
    <tr><th colspan="8" align="left">Proprietary</th></tr>
    <tr align="right"><td align="left">GPT-5.5</td><td>77.6%</td><td>96.7%</td><td>61.0%</td><td>94.4%</td><td>91.6%</td><td>53.0%</td><td>68.9%</td></tr>
    <tr align="right"><td align="left">Claude-Opus-4.7</td><td>70.0%</td><td>85.3%</td><td>60.0%</td><td>83.8%</td><td>77.3%</td><td>54.2%</td><td>59.1%</td></tr>
    <tr><th colspan="8" align="left">Open-Source</th></tr>
    <tr align="right"><td align="left">Deepseek-V3*</td><td>64.5%</td><td>95.9%</td><td>37.0%</td><td>88.3%</td><td>50.2%</td><td>44.0%</td><td>71.6%</td></tr>
    <tr align="right"><td align="left">Deepseek-R1*</td><td>61.9%</td><td>82.4%</td><td>45.0%</td><td>87.2%</td><td>67.9%</td><td>40.4%</td><td>66.4%</td></tr>
    <tr align="right"><td align="left">Qwen2.5-7B-Instruct</td><td>48.9%</td><td>89.0%</td><td>27.0%</td><td>89.4%</td><td>31.5%</td><td>3.0%</td><td>53.2%</td></tr>
    <tr align="right"><td align="left">Qwen3-8B</td><td>37.8%</td><td>72.2%</td><td>17.0%</td><td>76.8%</td><td>17.2%</td><td>7.2%</td><td>36.5%</td></tr>
    <tr><th colspan="8" align="left">TTS-based</th></tr>
    <tr align="right"><td align="left">Autoformulator*</td><td>-</td><td>92.6%</td><td>48.0%</td><td>-</td><td>62.3%</td><td>-</td><td>-</td></tr>
    <tr align="right"><td align="left">Chain-of-Experts*</td><td>-</td><td>64.2%</td><td>-</td><td>-</td><td>40.2%</td><td>-</td><td>-</td></tr>
    <tr align="right"><td align="left">OptiMUS*</td><td>49.4%</td><td>78.8%</td><td>31.0%</td><td>77.0%</td><td>43.6%</td><td>20.2%</td><td>45.8%</td></tr>
    <tr><th colspan="8" align="left">Fine-Tuning</th></tr>
    <tr align="right"><td align="left">ORLM-Llama3-8B*</td><td>47.2%</td><td>85.7%</td><td>24.0%</td><td>82.3%</td><td>37.4%</td><td>2.6%</td><td>51.1%</td></tr>
    <tr align="right"><td align="left">Step-Opt-Llama3-8B*</td><td>-</td><td>84.5%</td><td>36.4%</td><td>85.3%</td><td>61.6%</td><td>-</td><td>-</td></tr>
    <tr align="right"><td align="left">LLMOPT-Qwen2.5-14B*</td><td>51.1%</td><td>80.3%</td><td>29.0%</td><td>89.5%</td><td>44.1%</td><td>12.5%</td><td>53.8%</td></tr>
    <tr align="right"><td align="left">OptMATH-Qwen2.5-7B*</td><td>55.8%</td><td>94.7%</td><td>20.0%</td><td>86.5%</td><td>51.2%</td><td>24.4%</td><td>57.9%</td></tr>
    <tr align="right"><td align="left">OptMATH-Qwen2.5-32B*</td><td>62.0%</td><td>95.9%</td><td>31.0%</td><td>89.9%</td><td>54.1%</td><td>34.7%</td><td>66.1%</td></tr>
    <tr><th colspan="8" align="left">RLVR</th></tr>
    <tr align="right"><td align="left">SIRL-Qwen2.5-7B*</td><td>61.0%</td><td>96.3%</td><td>38.0%</td><td>91.7%</td><td>51.7%</td><td>30.5%</td><td>58.0%</td></tr>
    <tr align="right"><td align="left">SIRL-Qwen2.5-32B*</td><td>69.2%</td><td>98.0%</td><td>48.0%</td><td>94.6%</td><td>61.1%</td><td>45.8%</td><td>67.4%</td></tr>
    <tr align="right"><td align="left">StepORLM-Qwen3-8B</td><td>57.2%</td><td>89.8%</td><td>40.0%</td><td>89.9%</td><td>52.2%</td><td>14.5%</td><td>56.5%</td></tr>
    <tr><th colspan="8" align="left">Ours</th></tr>
    <tr align="right"><td align="left"><strong>MIND-Qwen2.5-7B</strong></td><td><strong>63.4%</strong></td><td>96.7%</td><td>38.0%</td><td>92.2%</td><td>60.1%</td><td>36.7%</td><td>56.7%</td></tr>
    <tr align="right"><td align="left"><strong>MIND-Qwen3-8B</strong></td><td><strong>70.0%</strong></td><td>95.1%</td><td>52.0%</td><td>92.7%</td><td>76.8%</td><td>41.0%</td><td>62.1%</td></tr>
  </tbody>
</table>

\* marks results taken from the original or reproduced papers. A dash indicates an unreported result.

**Note.** StepORLM-Qwen3-8B is re-evaluated using the paper’s 10⁻⁶ criterion instead of its default 0.05 absolute error tolerance.

## Citation

```bibtex
@inproceedings{liu2027mind,
  title   = {{MIND}: Automated Optimization Modeling via a Localizable Error-Driven Perspective},
  author  = {Liu, Weiting and Wu, Han and Kuang, Yufei and Han, Xiongwei and Zhong, Tao and Feng, Jianfeng and Lu, Wenlian},
  booktitle = {International Conference on Learning Representations},
  year    = {2027},
  url     = {https://openreview.net/forum?id=u5zgxuaTtH}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=weiting24/MIND&type=date&legend=top-left)](https://www.star-history.com/#weiting24/MIND&type=date&legend=top-left)
