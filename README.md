# PhyEqui-GAT

Official code repository for **"Physics-Guided Phase-Equivariant Modal Graph Attention Network for Output-Only Unsupervised Weld Damage Localization in Modular Box-Frame Structures"**.

## Status

> **Code Release Notice:** The full PyTorch implementation, surrogate-model pretraining scripts, reproduced SOTA benchmark baselines, and evaluation protocols will be publicly released in this repository upon acceptance of the manuscript.

## Overview

- **Exact $U(1)$-Equivariant Dual-Branch Architecture:** Couples a global zero-diagonal differentiable causal modal-pole transmissibility backbone with a local single-hop Hermitian inner-product graph attention residual and frequency-modulated radial gating.
- **Output-Only Unsupervised Localization:** Automated multi-seam damage cardinality detection via outer-frame reference-channel common-mode rejection (Ref-CMRR) with zero-shot cross-regime generalization.
- **Online Fault Isolation & Virtual Sensing:** Real-time off-diagonal coherence gating for sensor disconnection excision and zero-shot entire-zone virtual phase reconstruction.
