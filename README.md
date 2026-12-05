<div align="center">

<h1>ReView: Online Zero-Shot 3D Instance Segmentation<br>by Revisiting Past Views</h1>

<p>
  <b>Yuanyang Zhang</b><sup>1</sup> &nbsp;&nbsp;
  <b>Li Yao</b><sup>1</sup> &nbsp;&nbsp;
  <b>Yijie Lin</b><sup>2</sup> &nbsp;&nbsp;
  <b>Xinchao Wang</b><sup>3</sup>
</p>

<p>
  <sup>1</sup>Southeast University &nbsp;&nbsp;
  <sup>2</sup>The Hong Kong University of Science and Technology &nbsp;&nbsp;
  <sup>3</sup>National University of Singapore
</p>

<p>
  <a href="https://arxiv.org/abs/2611.38008"><img src="https://img.shields.io/badge/arXiv-2611.38008-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a>
  <a href="https://zhangyuanyang21.github.io/ReView-3DIS/"><img src="https://img.shields.io/badge/Project-Page-2f54d6?style=flat-square&logo=googlechrome&logoColor=white" alt="Project Page"></a>
  <a href="https://huggingface.co/papers/2611.38008"><img src="https://img.shields.io/badge/%F0%9F%A4%97%20Hugging%20Face-Paper-ffcc4d?style=flat-square" alt="Hugging Face Paper"></a>
  <a href="https://zhangyuanyang21.github.io/ReView-3DIS/#video"><img src="https://img.shields.io/badge/Video-Watch-e85d04?style=flat-square&logo=youtube&logoColor=white" alt="Video"></a>
  <img src="https://img.shields.io/badge/Code-coming%20soon-9ca3af?style=flat-square&logo=github&logoColor=white" alt="Code coming soon">
</p>

<img src="static/images/method.png" width="100%" alt="Overview of ReView">

</div>

<p align="center"><i>
At query time, ReView revisits the instances built by an online front end using only the frames observed so far.
It refines them by view consensus, ranks them by observation-consistency confidence and recovers missed objects from
online mask tracks, without changing the online association process.
</i></p>

## Overview

Online zero-shot 3D instance segmentation identifies objects during scanning without training on 3D instance
annotations. Errors and missed instances made during incremental 2D-mask association can persist as observations
accumulate, and some methods give every instance the same confidence score. ReView is a **training-free** framework
that revisits accumulated instances at query time:

| Component | What it does |
| :--- | :--- |
| **View-consensus refinement** | Best-matching 2D masks from past views vote on visible points, removing wrongly included points and adding missing ones before connectivity cleanup. |
| **Observation-consistency confidence** | The same matches are averaged across all valid views to rank instances by reliability. |
| **Track-based recovery** | Temporal mask tracks provide candidates for missed objects, admitted after overlap checks and duplicate suppression. |

## Results

Full-input results with OnlineAnySeg's released evaluation script (paper Tables 1&ndash;2).

| Method | ScanNet200 AP | ScanNet200 AP<sub>50</sub> | SceneNN AP | SceneNN AP<sub>50</sub> |
| :--- | :---: | :---: | :---: | :---: |
| OnlineAnySeg | 18.96 | 36.77 | 18.12 | 36.17 |
| **ReView** (ours) | **21.38** | **41.05** | **20.75** | 39.33 |
| **ReView** + conf. (ours) | 19.34 | 40.31 | 18.97 | **39.82** |

ReView achieves the highest AP among the compared online and offline methods. With confidence ranking, C-AP<sub>50</sub>
on ScanNet200 rises from 24.50 (OnlineAnySeg) to 40.64. The complete comparison, including other online and offline
methods and an alternative evaluation protocol, is in the [paper](https://arxiv.org/abs/2611.38008) and on the
[project page](https://zhangyuanyang21.github.io/ReView-3DIS/#results).

## Video

<div align="center">
  <a href="https://zhangyuanyang21.github.io/ReView-3DIS/#video">
    <img src="static/images/video_poster.jpg" width="85%" alt="Watch the ReView video">
  </a>
  <p><sub>Segmentation evolving during scanning on four scans (ground truth, OnlineAnySeg and ReView side by side).
  Click to watch on the project page, or <a href="static/videos/ReView_video.mp4">download the video</a>.</sub></p>
</div>

## Code

Code will be released in this repository.

## Citation

If you find this work useful, please cite:

```bibtex
@article{zhang2026review,
  title   = {ReView: Online Zero-Shot 3D Instance Segmentation by Revisiting Past Views},
  author  = {Zhang, Yuanyang and Yao, Li and Lin, Yijie and Wang, Xinchao},
  journal = {arXiv preprint arXiv:2611.38008},
  year    = {2026}
}
```

## Contact

For questions, please contact Yuanyang Zhang (zhangyuanyang@seu.edu.cn) or open an issue.
