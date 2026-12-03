# STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification

[**Sangwoon Kwak**](https://skwak-kaist.github.io/)<sup>1*</sup>,
[**Weeyoung Kwon**](https://klavna.github.io/WeeyoungKwon.github.io/)<sup>2*</sup>,
[**Jun Young Jeong**](https://ksp.etri.re.kr/ksp/user/7891e7f4-9124-43ef-8759-f1164a8956da)<sup>1</sup>,
[**Won-Sik Cheong**](https://ksp.etri.re.kr/ksp/user/a644ddcf-a071-471f-a03b-09a01d64c0c1)<sup>1</sup>,
[**Hyon-Gon Choo**](https://ksp.etri.re.kr/ksp/user/79b85f7e-56c8-4517-a67d-63bab2e5e2d6)<sup>1</sup>,
[**Jihyong Oh**](https://cmlab-korea.github.io/people.html)<sup>2†</sup>

<sup>1</sup> Electronics and Telecommunications Research Institute (ETRI)<br>
<sup>2</sup> Creative Vision and Multimedia Lab (CMLab), Chung-Ang University<br>
<sup>*</sup> Equal contribution · <sup>†</sup> Corresponding author

[![Project Page](https://img.shields.io/badge/Project-Page-1E90FF)](https://cmlab-korea.github.io/STLoD-GS/)
[![arXiv:2612.03230](https://img.shields.io/badge/arXiv-2612.03230-b31b1b)](https://arxiv.org/abs/2612.03230)
[![GitHub stars](https://img.shields.io/github/stars/CMLab-Korea/arXiv-STLoD-GS?style=social&cacheSeconds=1800)](https://github.com/CMLab-Korea/arXiv-STLoD-GS/stargazers)

This repository will host the official PyTorch implementation of **STLoD-GS**.

![Figure 1. A comparison of precomputed levels of detail, image-space enhancement, and on-demand spatial and temporal densification in STLoD-GS.](assets/teaser.jpg)

*Figure 1. From a single stored 4D scene, STLoD-GS generates finer Gaussians in magnified static regions (orange) and reconstructs motion between observed frames in dynamic regions (blue).*

## News

- **2026.11.28** — The [STLoD-GS project page](https://cmlab-korea.github.io/STLoD-GS/) is now available.

## Abstract

Zooming in on a reconstructed dynamic scene calls for finer spatial detail. Slowing playback reveals motion between the frames seen during training. STLoD-GS supports both operations with a single compact 4D Gaussian scene model. It represents static regions with implicit anchors and moving regions with explicit 4D Gaussians. At render time, a learned generator splits selected static Gaussians into finer children, while a temporal relocator predicts the positions and velocities of moving Gaussians at unobserved times. Both operations adapt to the requested view and time. Experiments on five dynamic-scene datasets evaluate joint spatial and temporal magnification, slow motion, and zoom beyond the captured resolution.

## Method Overview

![Figure 2. The STLoD-GS pipeline from region partitioning and hybrid 4DGS training to spatial and temporal refinement at render time.](assets/overview.jpg)

| Component | Role |
| --- | --- |
| Hybrid 4DGS | The base model jointly trains static anchors and dynamic 4D Gaussians on the observed images. Both branches contribute to the same rendered frame. |
| Spatial test-time densification | When the camera zooms in, a generator splits selected static Gaussians into two children. Blending parent and child opacities makes the transition continuous as magnification changes. |
| Temporal test-time relocation | At intermediate times, a network moves disappearing Gaussians forward from the earlier frame and appearing Gaussians backward from the later frame, blending their contributions across the interval. |

The stored model contains the hybrid base and two small networks. Child Gaussians and relocated Gaussians are computed for the requested view and time.

## Code Release

**Code will be released soon.** The [demo videos](https://cmlab-korea.github.io/STLoD-GS/#demos) and [interactive spatial and temporal controls](https://cmlab-korea.github.io/STLoD-GS/#controls) are available on the project page.

## Results

At **4× spatial magnification and 2× frame rate**, STLoD-GS achieves the highest mean PSNR (**25.74 dB**) and the lowest mean LPIPS (**0.268**) among the evaluated methods on held-out views across 24 scenes. The stored model averages **53.7 MB** per scene. [Main paper, Table 1](https://cmlab-korea.github.io/STLoD-GS/#results)

- [Overview video](https://cmlab-korea.github.io/STLoD-GS/#overview) — See how spatial splitting and temporal relocation affect a rendered sequence.
- [Demo videos](https://cmlab-korea.github.io/STLoD-GS/#demos) — Compare zoom and slow-motion renderings with the baselines along the same camera path.
- [Quantitative results](https://cmlab-korea.github.io/STLoD-GS/#results) — Explore joint magnification, spatial-only zoom, intermediate-frame synthesis, and zoom beyond the captured resolution.

## Acknowledgement

## Citation

```bibtex
@article{kwak2026stlodgs,
  title   = {STLoD-GS: Spatio-Temporal Level-of-Detail 4D Gaussian Splatting via On-Demand Test-Time Densification},
  author  = {Kwak, Sangwoon and Kwon, Weeyoung and Jeong, Jun Young and Cheong, Won-Sik and Choo, Hyon-Gon and Oh, Jihyong},
  journal = {arXiv preprint arXiv:2612.03230},
  year    = {2026}
}
```

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=CMLab-Korea%2FarXiv-STLoD-GS&type=Date)](https://star-history.com/#CMLab-Korea/arXiv-STLoD-GS&Date)
