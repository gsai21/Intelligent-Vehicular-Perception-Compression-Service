# An Intelligent Vehicular Perception Compression Service for Enhancing Communication Efficiency in Autonomous Vehicles

[![Status](https://img.shields.io/badge/Status-Under%20Major%20Revision-orange.svg)]()
[![Venue](https://img.shields.io/badge/Venue-IEEE%20TVT-blue.svg)]()
[![License](https://img.shields.io/badge/License-MIT-green.svg)]()

> **Note:** This repository contains the official implementation of the paper *"An Intelligent Vehicular Perception Compression Service for Enhancing Communication Efficiency in Autonomous Vehicles"*, currently under Major Revision in **IEEE Transactions on Vehicular Technology (TVT)**.

## 📌 Overview

Autonomous Vehicles (AVs) rely on continuous, high-resolution visual perception, generating immense bandwidth demands that real-world wireless networks struggle to support. 

This repository introduces a **Generative Image Compression Framework** designed explicitly for resource-limited AV platforms. By distributing the workload between a lightweight edge encoder and a powerful cloud-assisted decoder, this framework bridges the gap between high-fidelity vision and real-time deployment on edge devices.

### Key Contributions
* **Ultra-Low Bitrate Encoding:** Achieves a bitrate of **0.02 bpp** (up to 200x compression) with an FID of 12 and PSNR of 39 dB on the Cityscapes dataset.
* **Edge-Optimized Architecture:** Utilizes a Vector-Quantized Variational Autoencoder (VQ-VAE) with depth-wise separable convolutions, explicitly designed for low-power microcontrollers.
* **High-Fidelity Cloud Decoder:** Leverages a GAN-based decoder equipped with structurally efficient upsampling and residual blocks to recover rich semantic and perceptual details.
* **Semantic Preservation:** Retains over 96% mean Average Precision (mAP) on downstream SSD object detection networks, ensuring AV safety protocols are not compromised by compression.

---

## 🏗️ System Architecture

The framework is systematically divided into two core modules to balance edge constraints with cloud computing power:

### 1. Latent Embedding Module (Vehicle-Side Edge Node)
* **Feature Extraction:** Employs depthwise separable convolutions to dramatically reduce computational complexity from $\mathcal{O}(K^2C^2)$ to $\mathcal{O}(K^2C+C^2)$.
* **Vector Quantization:** Parameterizes a continuous probabilistic distribution and maps it to a discrete latent space using an EMA-updated codebook to prevent codebook collapse and ensure stable training.

### 2. Image Synthesis Module (Cloud-Hosted Server)
* **Reconstruction:** Uses a GAN-based generator featuring transposed convolutions, residual connections, and non-linear activations.
* **Optimization:** Driven by a composite loss function that balances L1 pixel-wise reconstruction, MS-SSIM structural similarity, AlexNet-based perceptual loss, and adversarial regularization to synthesize images indistinguishable from real-world samples.

---

## 📊 Quantitative Results

Our approach significantly outperforms standard codecs at comparable ultra-low bitrates while preserving both pixel accuracy and high-level perceptual realism.

### Comparison with Standard Codecs (Cityscapes Dataset)

| Method | Bitrate (bpp) | PSNR (dB) | MS-SSIM |
| :--- | :--- | :--- | :--- |
| JPEG2000 | 0.023 | 25.59 | 0.740 |
| AVIF | 0.032 | 29.61 | 0.840 |
| BPG | 0.020 | 30.00 | 0.902 |
| **Ours (VQ-VAE + GAN)** | **0.020** | **39.00** | **0.990** |

### Detailed Image Quality Metrics

| FID ↓ | PSNR (dB) ↑ | MS-SSIM ↑ | FSIM ↑ | LPIPS ↓ |
| :---: | :---: | :---: | :---: | :---: |
| 12.03 | 39.15 | 0.9958 | 0.9930 | 0.0045 |

*(Evaluation conducted across the Cityscapes and OpenImages datasets).*

---

## 💻 Hardware Testbed Setup

To validate real-time deployability, our practical testbed simulates an autonomous vehicle scenario:

* **Edge Encoding Node:** Raspberry Pi 4 Model B (Quad-core ARM Cortex-A72 @ 1.5GHz, 4GB RAM) equipped with an 8 MP camera, simulating an embedded vehicle dashboard device.
* **Cloud Decoder Node:** Remote machine equipped with an NVIDIA RTX 3050 GPU, Intel Core i7 CPU, and 16GB RAM for high-performance real-time image synthesis from the compressed latent space.

---

## 📜 Citation

If you find this research or code helpful in your work, please consider citing our paper:

```bibtex
@article{gonthina2026intelligent,
  title={An Intelligent Vehicular Perception Compression Service for Enhancing Communication Efficiency in Autonomous Vehicles},
  author={Gonthina, Sai Sriram and U, Venkanna},
  journal={IEEE Transactions on Vehicular Technology (Under Review)},
  year={2026}
}
