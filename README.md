<div align="center">

# CEPO: A General Framework for Improving Prompt Optimization in Multi-Agent Systems

![ICLR 2027](https://img.shields.io/badge/ICLR-2027-7c3aed.svg)
[![arXiv](https://img.shields.io/badge/arXiv-2610.34722-b31b1b.svg)](https://arxiv.org/abs/2610.34722)
[![Project Page](https://img.shields.io/badge/Project-Page-1f4fbf.svg)](https://mlvlab.github.io/CEPO/)

**Jongha Kim**<sup>1,\*</sup>&nbsp;&nbsp; **Seohyun Lee**<sup>2,\*</sup>&nbsp;&nbsp; **Jonathan Minho Chung**<sup>2</sup>&nbsp;&nbsp; **Jinsung Yoon**<sup>3</sup>&nbsp;&nbsp; **Hyunwoo J. Kim**<sup>2,&dagger;</sup>

<sup>1</sup> Korea University &nbsp;&nbsp; <sup>2</sup> KAIST &nbsp;&nbsp; <sup>3</sup> Google Cloud AI

<sub>\* Equal contribution &nbsp;&nbsp; &dagger; Corresponding author</sub>

</div>

<p align="center">
  <a href="https://mlvlab.github.io/CEPO/#video"><img src="assets/cepo-teaser.gif" alt="CEPO teaser" width="90%"></a>
  <br>
  <sub>Teaser (1:40). <a href="assets/cepo-teaser.mp4">1080p mp4</a> &middot; <a href="https://mlvlab.github.io/CEPO/">Project page</a></sub>
</p>

CEPO splits the prompts of a multi-agent system into a shared **coordinator prompt** (system-level
coordination) and per-agent **executor prompts** (agent-level execution), and optimizes the two
layers sequentially with role-aligned guidance on top of an existing prompt optimizer
(PE2, OPRO, ProTeGi, ...).

## News

- **2026.12.18** &nbsp;🎉 CEPO is accepted to **ICLR 2027**!
- **2026.10.26** &nbsp;📄 The preprint is out on [arXiv](https://arxiv.org/abs/2610.34722).
- 🚧 Code is **coming soon**.

## Citation

```bibtex
@inproceedings{kim2027cepo,
  title     = {CEPO: A General Framework for Improving Prompt Optimization in Multi-Agent Systems},
  author    = {Kim, Jongha and Lee, Seohyun and Chung, Jonathan Minho and Yoon, Jinsung and Kim, Hyunwoo J.},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```
