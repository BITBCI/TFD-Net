# NoFatigueDriving: Adaptive Cross-Modal Fusion for IoT-Enabled Wearable Driver Fatigue Detection

> **Paper:** NoFatigueDriving: Adaptive Cross-Modal Fusion for IoT-Enabled Wearable Driver Fatigue Detection 
<!-- > **Status:** Under Review -->

---

## Overview

TFD-Net is a trimodal physiological signal fusion network for real-time driver fatigue detection using a lightweight wearable headband. The model fuses three modalities — EEG, PPG, and IMU — through cross-modal attention and adaptive gating to perform binary classification (Alert vs. Fatigue).

<!-- <p align="center">
  <img src="fig/architecture.png" width="720" alt="TFD-Net Architecture"/>
</p> -->

### Key Features

- **Trimodal input:** single-channel EEG · dual-channel PPG (red/IR) · quaternion IMU
- **Multi-scale EEG encoder** capturing delta/theta/alpha/beta/gamma bands simultaneously
- **Cross-modal attention fusion** for modality interaction across all pairs
- **Adaptive gated fusion** with interpretable per-modality weights
- **End-to-end training** with cosine annealing and label smoothing

---

## Code Release

> **The source code will be made publicly available upon acceptance and online publication of the paper.**

This repository currently contains only the README as a placeholder. The full implementation — including model architecture, training scripts, and data utilities — will be released once the paper is officially published.

---

## Citation

If you find this work useful, please consider citing our paper:

```bibtex
@article{nofatiguedriving2026,
  title   = {NoFatigueDriving: Adaptive Cross-Modal Fusion for IoT-Enabled Wearable Driver Fatigue Detection},
  author  = {},
  journal = {},
  year    = {2026},
  note    = {Under Review}
}
```

*(Citation details will be updated upon publication.)*

---
