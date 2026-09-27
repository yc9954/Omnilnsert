<h1 align="center">OmniInsert</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2509.17627"><img src="https://img.shields.io/badge/arXiv-2509.17627-b31b1b?style=flat" alt="arXiv 2509.17627" /></a>
  <a href="https://phantom-video.github.io/OmniInsert/"><img src="https://img.shields.io/badge/project%20page-visualizations-4493F8?style=flat" alt="Project page" /></a>
  <a href="https://github.com/Phantom-video/OmniInsert"><img src="https://img.shields.io/badge/upstream-Phantom--video%2FOmniInsert-4493F8?style=flat" alt="Upstream repo" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-08C?style=flat" alt="Apache 2.0" /></a>
</p>

<p align="center">
  <strong>Mask-free video insertion of any reference subject with a diffusion transformer.</strong><br/>
  This repository is a copy of the public README repo for <em>OmniInsert</em> (ByteDance Intelligent Creation Lab),<br/>
  kept here for reference. It holds the paper abstract, the teaser figure and the citation. There is no code in it.
</p>

<h3 align="center"><a href="#project-status"><ins>Project status</ins></a> · <a href="https://arxiv.org/abs/2509.17627">Read the paper</a></h3>

<p align="center">
  <img src="assets/teaser.png" alt="Teaser figure: four rows of examples (real-world human insertion, real-world object insertion, reality-virtuality-mixed insertion, multi-object insertion), each showing a reference image, the source video frames, and the frames with the subject inserted" width="960" />
</p>

## What the paper proposes

**Authors.** [Jinshu Chen](https://openreview.net/profile?id=~Jinshu_Chen2)\*, [Xinghui Li](https://crayon-shinchan.github.io/xinghui99.github.io/)\*†, [Xu Bai](https://openreview.net/profile?id=~Baixu1)\*, [Tianxiang Ma](https://tianxiangma.github.io/), [Pengze Zhang](https://openreview.net/profile?id=%7EPengze_Zhang1), [Zhuowei Chen](https://scholar.google.com/citations?user=ow1jGJkAAAAJ), [Gen Li](https://scholar.google.com/citations?user=wqA7EIoAAAAJ), [Lijie Liu](https://liulj13.github.io/), [Songtao Zhao](https://openreview.net/profile?id=~Songtao_Zhao1)†, [Bingchuan Li](https://scholar.google.com/citations?user=ac5Se6QAAAAJ)‡, [Qian He](https://scholar.google.com/citations?user=9rWWCgUAAAAJ). \*Equal contribution, †Corresponding author, ‡Project lead. Intelligent Creation Lab, ByteDance.

- **Mask-free video insertion**: insert one or several reference subjects into a source video without a mask or other complex control signal.
- **InsertPipe**: a data pipeline that automatically constructs diverse cross-pair training data, addressing data scarcity.
- **Condition-Specific Feature Injection** and **Progressive Training**: inject multi-source conditions distinctly and balance feature injection from subjects and the source video (subject–scene equilibrium).
- **Subject-Focused Loss**: improves the detailed appearance of inserted subjects.
- **Insertive Preference Optimization** and a **Context-Aware Rephraser**: optimise the model against simulated human preferences and integrate the subject into the scene at inference (insertion harmonization).
- **InsertBench**: a benchmark of diverse scenes with selected subjects. The paper reports that OmniInsert outperforms state-of-the-art closed-source commercial solutions on it.

<details>
<summary><strong>Abstract</strong></summary>

Recent advances in video insertion based on diffusion models are impressive. However, existing methods rely on complex control signals but struggle with subject consistency, limiting their practical applicability. In this paper, we focus on the task of Mask-free Video Insertion, and aim to resolve three key challenges: data scarcity, subject–scene equilibrium, and insertion harmonization. To address the data scarcity, we propose a new data pipeline InsertPipe, constructing diverse cross-pair data automatically. Building upon our data pipeline, we develop OmniInsert, a novel unified framework for mask-free video insertion from both single and multiple subject references. Specifically, to maintain subject-scene equilibrium, we introduce a simple yet effective Condition-Specific Feature Injection mechanism to distinctly inject multi-source conditions and propose a novel Progressive Training strategy that enables the model to balance feature injection from subjects and source video. Meanwhile, we design the Subject-Focused Loss to improve the detailed appearance of the subjects. To further enhance insertion harmonization, we propose an Insertive Preference Optimization methodology to optimize the model by simulating human preferences, and incorporate a Context-Aware Rephraser module during reference to seamlessly integrate the subject into the original scenes. To address the lack of a benchmark for the field, we introduce InsertBench, a comprehensive benchmark comprising diverse scenes with meticulously selected subjects. Evaluation on InsertBench indicates OmniInsert outperforms state-of-the-art closed-source commercial solutions.

</details>

---

## Repository structure

| Path | What lives there |
| --- | --- |
| `README.md` | This file. |
| `assets/teaser.png` | The teaser figure from the paper (about 9.8 MB). |
| `LICENSE` | Apache License 2.0, as in the upstream repository. |

---

## Project status

**Reference copy, not a fork.** The commit history is the upstream authors' (initial commits from September 2025 and three README updates); the repo name here contains a typo (`Omnilnsert`, lowercase L). Nothing has been added on top of upstream except this README.

**No code.** Upstream's to-do list at the time of copying was: paper released; InsertBench and inference code not yet released. Check [Phantom-video/OmniInsert](https://github.com/Phantom-video/OmniInsert) and the [project page](https://phantom-video.github.io/OmniInsert/) for releases; nothing in this repository can be run.

**News (from upstream).** Sep 23, 2025: project page and technical report released.

---

## Citation

If you find OmniInsert useful, star the upstream repo and cite the paper:

```bibtex
@misc{chen2025omniinsert,
      title={OmniInsert: Mask-Free Video Insertion of Any Reference via Diffusion Transformer Models},
      author={Jinshu Chen and Xinghui Li and Xu Bai and Tianxiang Ma and Pengze Zhang and Zhuowei Chen and Gen Li and Lijie Liu and Songtao Zhao and Bingchuan Li and Qian He},
      year={2025},
      eprint={2509.17627},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2509.17627},
}
```

For questions about the work itself, open an issue upstream or contact [Jinshu Chen](https://openreview.net/profile?id=~Jinshu_Chen2) and [Xinghui Li](mailto:li-xh21@tsinghua.org.cn), as the original README asks.

---

## License

[Apache License 2.0](LICENSE), carried over from the upstream repository. Copyright belongs to the OmniInsert authors.
