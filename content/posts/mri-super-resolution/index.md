---
title: "3D vs 2.5D U-Net for MRI Super-Resolution via Elucidated Diffusion Models"
date: 2024-08-21
lastmod: 2026-12-08
draft: false
cover:
  image: assets/mri_slice_HR.webp
  responsiveImages: false
  alt: "MRI Super-Resolution via EDM"
card:
  title: "3D vs 2.5D U-Net for MRI super-resolution via elucidated diffusion models"
  summary: "We compare two U-Net backbones for 2x in-plane brain MRI super-resolution, both trained from scratch on the same 500 subjects."
---
{{< mathjax >}}

We compare two U-Net backbones for 2x in-plane brain MRI super-resolution with an Elucidated Diffusion Model (EDM): a **3D convolutional** U-Net that works on volumetric patches, and a **2.5D slice-conditioned** U-Net that super-resolves one slice at a time while looking at its two neighbouring slices. Every model, including the baselines, is trained from scratch on the same 500 subjects and tested on 70 held-out subjects.

**Neither architecture wins overall.** On the degradation used in training the two are tied (**37.72 dB** PSNR for 3D, **37.70 dB** for 2.5D), about 0.2 dB ahead of EDSR. When the degradation changes, the 2.5D model holds up better. When the cohort changes, the 3D model does.

#### Paper: [arXiv:2603.14667](https://arxiv.org/abs/2603.14667) &nbsp;|&nbsp; Code: [GitHub](https://github.com/Magic-Solutions/MRI-Super-Resolution) &nbsp;|&nbsp; Weights: [HuggingFace](https://huggingface.co/Chichonnade/Comparative-Analysis-3D-2.5D-MRI-Super-Resolution-EDM) &nbsp;|&nbsp; Dataset: [FOMO60K / NKI](https://huggingface.co/datasets/FOMO-MRI/FOMO60K)

*Status: the revised manuscript (arXiv v2, November 2026) has been resubmitted to IEEE Access. Its results replace those of the first preprint, which this page used to show. The HuggingFace weights are still the ones from the first preprint.*

## Demo: Low Resolution to High Resolution MRI

{{< text_align align="center" >}}
   {{< image_center src="assets/mri_slice_LR.webp" alt="Low Resolution MRI" width="900" >}}
   {{< image_center src="assets/mri_slice_HR.webp" alt="High Resolution MRI" width="900" >}}
{{< /text_align >}}

## What changed since the first version

The first preprint reported that the 3D model beat the 2.5D model and the baselines by about 2 dB. That comparison was not a fair one, and the reviewers were right to say so:

| | First preprint | Revised study |
|---|---|---|
| Training subjects | 59 | 500 |
| Test subjects | 5 | 70 (plus 6 for validation) |
| Baselines | EDSR and Swin2SR with natural-image (DIV2K) weights | EDSR, Swin2SR and Res-SRDiff trained from scratch on the same MRI data |
| Sampler | 20-step Euler for 3D, 1-step Heun for 2.5D | The same 20-step Euler sampler for both |
| Training length | Fixed number of epochs | Until validation PSNR stops improving |
| 2.5D conditioning | Previous slice | Previous and next slice |
| Statistics | Pooled over slices | Per subject, with paired tests |
| Test conditions | Training degradation only | Training degradation, k-space truncation, k-space truncation with noise, external cohort (IXI) |
| Headline | 3D ahead by about 2 dB | 3D and 2.5D tied within 0.02 dB |

## Methods

We adopt the EDM framework (Karras et al., NeurIPS 2022), which parameterizes diffusion with a continuous noise level \( \sigma \) instead of discrete timesteps. The noisy observation is:

$$ \mathbf{x}_\sigma = \mathbf{x}_\text{HR} + \sigma \cdot \boldsymbol{\epsilon}, \quad \boldsymbol{\epsilon} \sim \mathcal{N}(\mathbf{0}, \mathbf{I}) $$

The denoiser \( D_\theta \) is preconditioned as:

$$ D_\theta(\mathbf{x}_\sigma, \sigma) = c_\text{skip}\,\mathbf{x}_\sigma + c_\text{out}\,F_\theta\!\bigl(c_\text{in}\,\mathbf{x}_\sigma,\; c_\text{noise},\; \mathbf{x}_\text{LR}\bigr) $$

where \( F_\theta \) is the U-Net backbone and the scaling functions \( c_\text{in}, c_\text{skip}, c_\text{out}, c_\text{noise} \) depend on \( \sigma \) and a data standard deviation \( \sigma_\text{data} \). During training \( \sigma \) is sampled from a log-normal distribution, and the model minimizes:

$$ \mathcal{L} = \mathbb{E}_{\sigma,\, \mathbf{x}_\text{HR},\, \boldsymbol{\epsilon}} \bigl[\|D_\theta(\mathbf{x}_\sigma, \sigma) - \mathbf{x}_\text{HR}\|^2\bigr] $$

The code is adapted from DIAMOND (Alonso et al., NeurIPS 2024), a diffusion world model for Atari and Counter-Strike. The 2.5D network is DIAMOND's Counter-Strike upsampler with its hyperparameters left as they were. Only three things changed for MRI: one input channel instead of three, an upsampling factor of 2 instead of 5, and the extra conditioning on the next slice.

## Architecture

{{< text_align align="center" >}}
   {{< image_center src="assets/fig_method_overview.png" alt="Method overview: 2.5D and 3D pipelines" width="900" >}}
{{< /text_align >}}

### 3D Convolutional U-Net

The 3D model works on volumetric patches of shape \( (B, C, D, H, W) \). It has a 4-level encoder-decoder with channels [32, 64, 128, 256], 3x3x3 convolutions, adaptive group normalization conditioned on the noise level, and self-attention at the deepest level. The low-resolution volume is upsampled and concatenated with the noisy high-resolution target. It trains on \( 64^3 \) low-resolution patches and runs inference with a sliding window whose overlapping predictions are averaged. **50.7M parameters.**

### 2.5D Slice-Conditioned U-Net

The 2.5D model turns the volume into per-slice 2D problems. For each target slice it receives the low-resolution target slice and its previous and next neighbours, each bicubic-upsampled, concatenated with the noisy high-resolution target. The 2D U-Net has channels [64, 64, 128, 256] with self-attention at the deepest level. A variant that sees only the previous slice (*2.5D-prev*) is kept as an ablation. **51.1M parameters.**

### Sampling and training

Both models use the same deterministic Euler sampler: 20 steps from \( \sigma_\text{max} = 5 \) to \( \sigma_\text{min} = 0.002 \). All models are trained from scratch with AdamW (lr = 1e-4 for the EDM models) until validation PSNR stops improving. The checkpoint with the best validation score is the one that gets tested, so the test set never picks a checkpoint.

## Dataset

We use the **NKI (Nathan Kline Institute) cohort** of FOMO60K: T1-weighted brain volumes at about 1 mm isotropic resolution. Each volume is clipped to its 1st-99th percentile range, scaled to [0, 255] and sliced along the sagittal axis. Each 256x256 slice is downsampled by 2x2 block averaging to give the 128x128 input.

**Split:** 500 training subjects, 6 validation subjects and 70 test subjects. No subject appears in more than one split.

**Test conditions.** The models are trained on block averaging only. They are then tested, without retraining, on four conditions:

- **Block averaging**: the degradation used in training.
- **k-space truncation**: keep the central half of each slice's k-space. This is closer to how a scanner produces a low-resolution image, and it leaves Gibbs ringing next to sharp edges.
- **k-space truncation with noise**: the same, with Rician noise added.
- **IXI**: 70 subjects from a different cohort, scanned at three London hospitals on three scanners, degraded by block averaging.

## Results

All numbers are means over the 70 test subjects. PSNR is in dB. LPIPS is lower-is-better.

### Training degradation (block averaging)

| Method | PSNR ↑ | SSIM ↑ | LPIPS ↓ | Params |
|---|---|---|---|---|
| Bicubic | 33.66 | 0.957 | 0.087 | --- |
| EDSR | 37.50 | 0.977 | 0.026 | 1.4M |
| Swin2SR | 37.43 | 0.976 | 0.027 | 1.0M |
| Res-SRDiff | 36.48 | 0.972 | 0.008† | 56.7M |
| 2.5D-prev EDM (ours) | 37.43 | 0.977 | 0.023 | 51.1M |
| **2.5D EDM (ours)** | 37.70 | **0.978** | **0.022** | 51.1M |
| **3D EDM (ours)** | **37.72** | **0.978** | 0.023 | 50.7M |

† Res-SRDiff is trained with the same LPIPS network that is used as the metric, so its LPIPS cannot be compared with the others.

The 3D and 2.5D models are 0.02 dB apart, far below anything visible. Both are 0.20-0.23 dB ahead of EDSR, the strongest baseline, and both have a lower LPIPS than the CNN and transformer baselines.

### When the test data changes

| Method | k-space PSNR ↑ | k-space + noise PSNR ↑ | IXI foreground PSNR ↑ |
|---|---|---|---|
| Bicubic | 33.93 | 32.63 | 31.16 |
| EDSR | **35.01** | 33.26 | 33.04 |
| Swin2SR | 34.94 | 33.02 | 33.29 |
| Res-SRDiff | 34.20 | 33.00 | 31.54 |
| 2.5D-prev EDM (ours) | 34.80 | 33.30 | 32.54 |
| **2.5D EDM (ours)** | 34.98 | **33.54** | 32.77 |
| **3D EDM (ours)** | 34.87 | 33.24 | **33.65** |

The IXI column is PSNR over brain pixels only. IXI volumes are skull-stripped, so most of each slice is empty background that every method gets right, which inflates plain PSNR.

- **A change of degradation favours the 2.5D model.** Under k-space truncation it ties with EDSR. With noise added it is the best method on every metric, 0.28 dB ahead of EDSR and 0.30 dB ahead of the 3D model.
- **A change of cohort favours the 3D model.** On IXI it is 0.36 dB ahead of the best baseline and 0.88 dB ahead of the 2.5D model.
- **Our diffusion models keep a lower LPIPS than the CNN and transformer baselines** on every test set, even where EDSR matches them on PSNR.

### Visual comparison

All methods on the mid-sagittal slice of the test volume whose 2.5D score is closest to the median, so the slice is chosen by a rule and not by how good it looks:

{{< image_center src="assets/fig_visual_all_methods.png" alt="All methods on a mid-sagittal slice of an NKI test volume" width="900" >}}

Absolute error of the same slice on one colour scale. Every learned method leaves its largest errors at the skull and at gray-white boundaries:

{{< image_center src="assets/fig_pixel_error_heatmap.png" alt="Per-pixel error heatmap for every method" width="700" >}}

### Per-subject PSNR

The five best methods move together from subject to subject and stay within 0.7 dB of each other on every one of the 70 test volumes:

{{< image_center src="assets/fig_per_subject_psnr.png" alt="Per-subject PSNR of every method on the 70 test volumes" width="900" >}}

### External cohort (IXI)

One IXI slice, chosen by the same median rule:

{{< image_center src="assets/fig_ixi_example.png" alt="All methods on a mid-sagittal slice of an IXI subject" width="900" >}}

### A failure case

Where the 2.5D model loses most against EDSR. Its largest losses are at the first and last slices of a volume, where one of the neighbouring slices does not exist and is replaced by padding:

{{< image_center src="assets/fig_failure_case.png" alt="Failure case: the slice where the 2.5D model loses most against EDSR" width="900" >}}

### Convergence and sampling steps

Validation PSNR of every run, including the continuation that trains each model until it stops improving. Circles mark the reported checkpoints:

{{< image_center src="assets/fig_training_curves.png" alt="Validation PSNR of every training run" width="800" >}}

Five Euler steps give the same quality as twenty for both architectures (within 0.03 dB). A single step costs the 2.5D model 0.6 dB and the 3D model 4.4 dB.

| Method | Time per 176-slice volume (one A100) |
|---|---|
| EDSR | 0.8 s |
| Swin2SR | 12 s |
| Res-SRDiff (4 steps) | 27 s |
| 2.5D EDM (5 steps / 20 steps) | 28 s / 111 s |
| 3D EDM (5 steps / 20 steps) | 88 s / 350 s |

## What we learned

1. **The comparison protocol decided the first result, not the architecture.** Sampling the 2.5D model with one step and the 3D model with twenty is enough on its own to put the 3D model 0.5 dB ahead. Unequal training time and a 5-subject test set move the result by similar amounts. Once data, sampler, training length and test set are matched, the 2 dB gap disappears.
2. **Train your baselines on your data.** In the first study, EDSR with natural-image weights scored 35.57 dB (on a smaller test set). Trained on our MRI slices, the same 1.4M-parameter network scores 37.50 dB, within about 0.2 dB of diffusion models 36 times its size, at 0.8 s per volume.
3. **"Which architecture is better" has no single answer.** The 2.5D model is more robust when the degradation changes, the 3D model when the cohort changes. A study that only tests on its training degradation cannot see this. We do not yet know why the 3D model transfers better to IXI.
4. **The training degradation flatters every model.** On block averaging the learned models gain 2.8-4.1 dB over bicubic interpolation. On k-space truncation, which is closer to a real acquisition, the same models gain only about 1 dB. The first table is an upper bound; the second is the more honest estimate.
5. **For the 2.5D model, the second neighbour is worth it.** Conditioning on both neighbouring slices adds 0.18-0.27 dB over the previous slice alone on every test set, for the same parameter count.
6. **Diffusion steps are not the bottleneck at 2x.** Five steps are enough, because at high noise levels the denoiser already returns a good estimate from the low-resolution input.
7. **Small evaluation details matter at this precision.** Padding the missing neighbour of the last slice with zeros, which the model never saw in training, cost 0.13 dB per volume until we replaced it with a repeat of the last slice. Empty background inflates PSNR, so we report foreground PSNR as well. Slices of one subject are not independent, so statistics are per subject. A model trained on LPIPS cannot be ranked by LPIPS.
8. **A world-model codebase transfers to medical imaging.** DIAMOND's upsampler works for MRI with its Counter-Strike hyperparameters untouched. We later used the same codebase the other way round, for [a world model of hand manipulation](/posts/hand-world-model/).

## Limitations

All training uses one cohort (NKI), one contrast (T1) and healthy volunteers, so behaviour on pathology is untested. The degradations are simulated from processed magnitude images, not from raw scanner data, and no model was trained with noise. The task is 2x in-plane upsampling of synthetically degraded slices. Through-plane super-resolution, the more common clinical need, is not addressed. Each model was trained once. We report image-quality metrics only, with no downstream evaluation such as segmentation agreement or a reader study, so we make no claim about clinical utility.

<br><br>
<span style="color: grey;"> Credits:</span> <br>
<span style="color: grey;">Authored by Hendrik Chiche (UC Berkeley), Eshaan Gulati (Purdue University), Ludovic Corcos and Logan Rouge (Université Clermont Auvergne). Supported in part by [GENCI](https://www.genci.fr/en), which provided access to computing resources.
</span>

{{< image_center src="assets/genci.png" width="300" >}}
