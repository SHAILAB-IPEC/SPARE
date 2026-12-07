# SPARE: Learning Safety-Aware Shared Control of Quadrotors

[![Conference](https://img.shields.io/badge/AAAI-2027-blue.svg)](https://aaai.org/)
[![Paper](https://img.shields.io/badge/arXiv-Coming%20Soon-b31b1b.svg)](#)

Official repository for the AAAI-27 paper **"SPARE: Learning Safety-Aware Shared Control of Quadrotors"**.
---

## Overview

**SPARE (Shared Pilot Assistance through Risk Estimation)** is a safety-aware shared control framework for quadrotor velocity teleoperation in cluttered, unstructured environments. Using local LiDAR observations and proprioceptive state, SPARE learns a bounded residual velocity correction added to the pilot's command without requiring intent inference, a predefined global goal, or a reference path.

## Release Status

The codebase is currently being cleaned and documented for public release. Planned contents include:

- [ ] Isaac Sim / OmniDrones residual PPO training code and risk-gated regularization
- [ ] Gazebo tunnel-traversal evaluation benchmark and baseline scripts
- [ ] Post-policy distance-based velocity guard and PX4 deployment interface

## Citation

If you find this work useful in your research, please consider citing:

```bibtex
@inproceedings{wang2027spare,
  title     = {SPARE: Learning Safety-Aware Shared Control of Quadrotors},
  author    = {Wang, Haotian and Tang, Zhonghan and Li, Chenhui and Dong, Yubo and Tian, Yuyang and Dong, Zhen and Peng, Xin and Li, Jianan and Zhao, Bin and Wang, Zhigang},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```
