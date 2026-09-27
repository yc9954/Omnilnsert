<h1 align="center">OmniInsert</h1>

<p align="center">
  <a href="https://arxiv.org/abs/2509.17627"><img src="https://img.shields.io/badge/arXiv-2509.17627-b31b1b?style=flat" alt="arXiv 2509.17627" /></a>
  <a href="https://phantom-video.github.io/OmniInsert/"><img src="https://img.shields.io/badge/project%20page-visualizations-4493F8?style=flat" alt="Project page" /></a>
  <a href="https://github.com/Phantom-video/OmniInsert"><img src="https://img.shields.io/badge/upstream-Phantom--video%2FOmniInsert-4493F8?style=flat" alt="Upstream repo" /></a>
  <img src="https://img.shields.io/badge/code-not%20released-lightgrey?style=flat" alt="No code in this repository" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-08C?style=flat" alt="Apache 2.0" /></a>
</p>

<p align="center">
  <strong>Mask-free video insertion of any reference subject with a diffusion transformer.</strong><br/>
  Give the model a source video, one or more reference images and a short instruction such as<br/>
  <em>"add a raccoon into the box on the table"</em>, and it renders the subject into the scene<br/>
  with no mask, box, or other control signal.
</p>

<p align="center">
  This repository is a reference copy of the public README repo for <em>OmniInsert</em> (Intelligent Creation Lab, ByteDance).<br/>
  It holds the paper abstract, the teaser figure, and the citation. <strong>There is no code in it.</strong>
</p>

<h3 align="center"><a href="#project-status"><ins>Project status</ins></a> · <a href="https://arxiv.org/abs/2509.17627">Read the paper</a> · <a href="https://phantom-video.github.io/OmniInsert/">Watch the videos</a></h3>

<p align="center">
  <img src="docs/overview.png" alt="Teaser figure: four rows of examples (real-world human insertion, real-world object insertion, reality-virtuality-mixed insertion, multi-object insertion), each showing a reference image, the source video frames, and the frames with the subject inserted" width="960" />
</p>
<p align="center"><sub>The paper's teaser figure, <code>assets/teaser.png</code> (3608×2337, 9.8 MB), downscaled to 1400 px wide for this page. Each block is: reference image on the left, four source-video frames on top, the same four frames with the subject inserted below, and the instruction on the right.</sub></p>

## What it does

The four rows of the teaser are the four settings the paper demonstrates. Each crop below is cut directly from `assets/teaser.png`; nothing is re-rendered.

<table>
<tr>
<td width="34%" valign="middle">

### Real-world human insertion

A person from a single reference photo is placed into an existing clip, and keeps their identity across frames while the original scene (the birthday table, the woman on the sofa) is left untouched. The prompt is plain language: *"Add a man kissing the woman."*

</td>
<td width="66%">
  <img src="docs/row-human.png" alt="Real-world human insertion: a man inserted at a birthday table and next to a woman on a sofa" width="100%" />
</td>
</tr>
<tr>
<td width="34%" valign="middle">

### Real-world object insertion

Objects and animals with fine detail (a gold chain necklace, a raccoon) are added to a clip and follow the motion of the people they attach to or the surface they sit on.

</td>
<td width="66%">
  <img src="docs/row-object.png" alt="Real-world object insertion: a gold necklace on a man, and a raccoon added into a box" width="100%" />
</td>
</tr>
<tr>
<td width="34%" valign="middle">

### Reality–virtuality-mixed insertion

Cartoon or rendered characters (Pikachu, a pink monster) are placed into live-action footage. The model keeps the character's look while adapting lighting and placement to the real scene.

</td>
<td width="66%">
  <img src="docs/row-mixed.png" alt="Reality-virtuality-mixed insertion: Pikachu on a playground slide and a pink monster in a car trunk" width="100%" />
</td>
</tr>
<tr>
<td width="34%" valign="middle">

### Multi-object insertion

Several references at once. Two animals are dropped into a field, and two cartoon characters into an empty room, each keeping its own appearance and interacting with the other.

</td>
<td width="66%">
  <img src="docs/row-multi.png" alt="Multi-object insertion: an elephant and a dog in a field; two cartoon characters in a room" width="100%" />
</td>
</tr>
</table>

## How it works (per the paper)

<p align="center">
  <img src="docs/method.png" alt="Block diagram of the OmniInsert method: InsertPipe data pipeline, condition-specific feature injection, progressive training with subject-focused loss, insertive preference optimization, context-aware rephraser at inference, and InsertBench for evaluation" width="960" />
</p>
<p align="center"><sub>Drawn from the abstract and contribution list of the paper, since this repository has no code to trace. Box labels use the paper's own names.</sub></p>

**Authors.** [Jinshu Chen](https://openreview.net/profile?id=~Jinshu_Chen2)\*, [Xinghui Li](https://crayon-shinchan.github.io/xinghui99.github.io/)\*†, [Xu Bai](https://openreview.net/profile?id=~Baixu1)\*, [Tianxiang Ma](https://tianxiangma.github.io/), [Pengze Zhang](https://openreview.net/profile?id=%7EPengze_Zhang1), [Zhuowei Chen](https://scholar.google.com/citations?user=ow1jGJkAAAAJ), [Gen Li](https://scholar.google.com/citations?user=wqA7EIoAAAAJ), [Lijie Liu](https://liulj13.github.io/), [Songtao Zhao](https://openreview.net/profile?id=~Songtao_Zhao1)†, [Bingchuan Li](https://scholar.google.com/citations?user=ac5Se6QAAAAJ)‡, [Qian He](https://scholar.google.com/citations?user=9rWWCgUAAAAJ). \*Equal contribution, †Corresponding author, ‡Project lead. Intelligent Creation Lab, ByteDance.

The paper frames mask-free video insertion as three problems and answers each one:

| Problem | What the paper introduces |
| --- | --- |
| **Data scarcity** | **InsertPipe**, a data pipeline that automatically constructs diverse cross-pair training data (source video, reference subject, inserted result). |
| **Subject–scene equilibrium** | **Condition-Specific Feature Injection** injects the subject references and the source video as distinct conditions; **Progressive Training** balances how much the model draws from each; the **Subject-Focused Loss** sharpens the inserted subject's appearance. |
| **Insertion harmonization** | **Insertive Preference Optimization** tunes the model against simulated human preferences, and a **Context-Aware Rephraser** at inference rewrites the prompt so the subject is described in the context of the scene. |

To measure all of this the authors also release **InsertBench**, a benchmark of diverse scenes with hand-selected subjects, and report that OmniInsert outperforms state-of-the-art closed-source commercial solutions on it.

<details>
<summary><strong>Abstract</strong></summary>

Recent advances in video insertion based on diffusion models are impressive. However, existing methods rely on complex control signals but struggle with subject consistency, limiting their practical applicability. In this paper, we focus on the task of Mask-free Video Insertion, and aim to resolve three key challenges: data scarcity, subject–scene equilibrium, and insertion harmonization. To address the data scarcity, we propose a new data pipeline InsertPipe, constructing diverse cross-pair data automatically. Building upon our data pipeline, we develop OmniInsert, a novel unified framework for mask-free video insertion from both single and multiple subject references. Specifically, to maintain subject-scene equilibrium, we introduce a simple yet effective Condition-Specific Feature Injection mechanism to distinctly inject multi-source conditions and propose a novel Progressive Training strategy that enables the model to balance feature injection from subjects and source video. Meanwhile, we design the Subject-Focused Loss to improve the detailed appearance of the subjects. To further enhance insertion harmonization, we propose an Insertive Preference Optimization methodology to optimize the model by simulating human preferences, and incorporate a Context-Aware Rephraser module during reference to seamlessly integrate the subject into the original scenes. To address the lack of a benchmark for the field, we introduce InsertBench, a comprehensive benchmark comprising diverse scenes with meticulously selected subjects. Evaluation on InsertBench indicates OmniInsert outperforms state-of-the-art closed-source commercial solutions.

</details>

## Repository structure

| Path | What lives there |
| --- | --- |
| `README.md` | This file. |
| `assets/teaser.png` | The teaser figure from the paper, as committed upstream (3608×2337, about 9.8 MB). |
| `docs/overview.png` | The same figure downscaled to 1400 px so the page loads quickly. |
| `docs/row-*.png` | The four rows of the teaser cropped out individually (human, object, mixed, multi). |
| `docs/method.png` | A block diagram of the method, drawn from the paper's abstract. |
| `LICENSE` | Apache License 2.0, as in the upstream repository. |

## Project status

**Reference copy, not a fork.** The commit history is the upstream authors' (initial commits from September 2025 and three README updates). The repo name here contains a typo (`Omnilnsert`, with a lowercase L). Nothing has been added on top of upstream except this README and the `docs/` images derived from the teaser.

**No code.** Upstream's to-do list at the time of copying was: paper released; InsertBench and inference code not yet released. Check [Phantom-video/OmniInsert](https://github.com/Phantom-video/OmniInsert) and the [project page](https://phantom-video.github.io/OmniInsert/) for releases; nothing in this repository can be run.

**News (from upstream).** Sep 23, 2025: project page and technical report released.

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

## License

[Apache License 2.0](LICENSE), carried over from the upstream repository. Copyright belongs to the OmniInsert authors; the teaser figure and its crops in `docs/` are theirs as well.
