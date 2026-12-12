---
title: "3D vs 2.5D U-Net for MRI Super-Resolution via Elucidated Diffusion Models"
date: 2024-08-21
lastmod: 2026-12-11
draft: false
cover:
  image: assets/mri_slice_HR.webp
  responsiveImages: false
  alt: "MRI Super-Resolution via EDM"
card:
  title: "3D vs 2.5D U-Net for MRI super-resolution via elucidated diffusion models"
  summary: "Two diffusion models that sharpen brain MRI scans, one reading the scan in 3D and one slice by slice, trained on the same 500 subjects."
---

A brain MRI scan is a stack of slices. We trained diffusion models to double its resolution, and asked one question: is it better to show the model the scan in 3D, or one slice at a time?

{{< image_center src="assets/mri_slice_LR.webp" alt="A brain MRI volume at low resolution, seen from three directions" width="900" >}}

*Low resolution.*

{{< image_center src="assets/mri_slice_HR.webp" alt="The same brain MRI volume at high resolution, seen from three directions" width="900" >}}

*High resolution.*

#### Paper: [arXiv:2603.14667](https://arxiv.org/abs/2603.14667) &nbsp;|&nbsp; Code: [GitHub](https://github.com/Magic-Solutions/MRI-Super-Resolution) &nbsp;|&nbsp; Weights: [HuggingFace](https://huggingface.co/Chichonnade/Comparative-Analysis-3D-2.5D-MRI-Super-Resolution-EDM) &nbsp;|&nbsp; Dataset: [FOMO60K / NKI](https://huggingface.co/datasets/FOMO-MRI/FOMO60K)

## Two ways to read a scan

The **3D model** takes small cubes out of the scan and sharpens each one whole. The **2.5D model** sharpens one slice at a time, and also looks at the slice before it and the slice after it. Both are diffusion models of about 50 million parameters and both use the same sampler.

{{< image_center src="assets/fig_method_overview.png" alt="The 2.5D pipeline and the 3D pipeline side by side" width="900" >}}

The code comes from [DIAMOND](https://diamond-wm.github.io), a diffusion world model built for Atari and Counter-Strike. Our 2.5D network is its Counter-Strike upsampler with the settings left as they were. We later used the same code for [a world model of hand manipulation](/posts/hand-world-model/).

Every model is trained from scratch on the same 500 people and tested on 70 others. That includes the three methods we compare against: EDSR, Swin2SR and Res-SRDiff.

## What it looks like

{{< image_center src="assets/fig_visual_all_methods.png" alt="All methods on the same slice of a test scan, with a zoom on the cortex" width="900" >}}

*One test slice through every method, with a zoom below. The number is PSNR: higher means closer to the original. The slice is the one with the median score, so it was not picked for its looks.*

{{< image_center src="assets/fig_pixel_error_heatmap.png" alt="Error map of every method on the same slice" width="700" >}}

*Where each method is wrong on that slice. The errors sit at the skull and at the borders between gray and white matter.*

## The two models tie

On the 70 test scans the 3D model scores 37.72 dB and the 2.5D model 37.70 dB. Nobody can see a difference that small. Both are about 0.2 dB ahead of the best of the other methods.

{{< image_center src="assets/fig_per_subject_psnr.png" alt="PSNR of every method on each of the 70 test subjects" width="900" >}}

*Each point is one test subject. The best methods rise and fall together from one person to the next.*

## Until the scans change

The tie breaks when the models see scans unlike the ones they were trained on, and it breaks in both directions.

When the low-resolution input is made the way a scanner makes it, with noise added, the 2.5D model comes out first. When the scans come from other hospitals and other machines (the IXI dataset, recorded in London), the 3D model does.

{{< image_center src="assets/fig_ixi_example.png" alt="All methods on a slice of a scan from the IXI dataset" width="900" >}}

*The same models on an IXI scan, with no retraining.*

So neither model is the better one. It depends on what changes between training and use.

EDSR also deserves a mention. It is 36 times smaller than our models, lands within about 0.2 dB of them once it is trained on the same scans, and sharpens a whole scan in under a second. Ours take between half a minute and a few minutes.

## Read the paper

This page is the short version. The [paper on arXiv](https://arxiv.org/abs/2603.14667) has the full tables, the statistics, the tests we ran to check the comparison, and the limits of the study. The main limit: the low-resolution scans are simulated from scans of healthy volunteers, so we make no claim about clinical use.

*The paper is under review at IEEE Access. The HuggingFace weights are still those of the first preprint.*

<br><br>
<span style="color: grey;"> Credits:</span> <br>
<span style="color: grey;">Authored by Hendrik Chiche (UC Berkeley), Eshaan Gulati (Purdue University), Ludovic Corcos and Logan Rouge (Université Clermont Auvergne). Supported in part by [GENCI](https://www.genci.fr/en), which provided access to computing resources.
</span>

{{< image_center src="assets/genci.png" width="300" >}}
