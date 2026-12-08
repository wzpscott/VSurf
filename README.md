# VSurf: Feed-forward Visual Surface Learning with Structured Scene States

> [Zipeng Wang](https://wzpscott.github.io/)<sup>1</sup>, [Zehao Wu](https://openreview.net/profile?id=~Zehao_Wu7)<sup>2</sup>, [Dan Xu](https://www.danxurgb.net/)<sup>1</sup>
>
> <sup>1</sup> The Hong Kong University of Science and Technology<br>
> <sup>2</sup> Nanjing University

[🌐 Project Page](https://v-surf.github.io/) · [📄 Paper](https://arxiv.org/abs/2612.10398) · [🤗 Hugging Face](https://huggingface.co/papers/2612.10398)

**Code and Hugging Face demo coming soon.**

![VSurf teaser showing feed-forward surface reconstruction and examples from in-the-wild scenes](assets/teaser.png)

## Framework

VSurf reconstructs coherent 3D surfaces from unposed multi-view images in a single forward pass.

![VSurf framework from multi-view images to surface-aligned oriented points](assets/framework.png)

1. A frozen geometry transformer estimates coarse pointmaps and extracts image features from the input views.
2. Contractive voxelization organizes the pointmaps into a sparse voxel grid. A voxel transformer combines global voxel self-attention with cross-attention to image features, using Context-Lifted Positional Embedding (CLiPE) to align features in 3D.
3. A sparse convolutional decoder progressively upsamples the resulting Structured Scene States into surface-aligned points with normals.

## Results

VSurf achieves the best Chamfer distance, F1 score, and normal consistency among the compared feed-forward methods on all five benchmarks. The table reports VSurf’s scores.

| Dataset | Chamfer distance (%) ↓ | F1 (%) ↑ | Normal consistency (%) ↑ |
| --- | ---: | ---: | ---: |
| 7-Scenes | 0.98 | 59.89 | 76.44 |
| N-RGBD | 0.35 | 86.52 | 89.98 |
| ScanNet++ | 0.72 | 77.84 | 84.59 |
| BMVS | 0.43 | 77.91 | 80.17 |
| DTU | 0.34 | 83.32 | 89.41 |

Chamfer distance is normalized by the ground-truth scene diagonal. F1 uses a threshold of 0.5% of that diagonal. [Interactive benchmark comparison](https://v-surf.github.io/#numerical-comparison)

![Qualitative surface reconstruction comparison with VGGT-Omega and Surflo, showing colored points and surface normals](assets/results.png)

## Citation

```bibtex
@article{wang2026vsurf,
  title={VSurf: Feed-forward Visual Surface Learning with Structured Scene States},
  author={Wang, Zipeng and Wu, Zehao and Xu, Dan},
  journal={arXiv preprint arXiv:2612.10398},
  year={2026}
}
```

## Acknowledgement

We thank the authors of the following and other projects for sharing their research and resources with the community. Their advances in visual geometry and 3D surface reconstruction helped shape VSurf, from our choice of geometry frontends to the methods we compare against.

- [VGGT](https://vgg-t.github.io/)
- [Depth Anything 3](https://depth-anything-3.github.io/)
- [MapAnything](https://map-anything.github.io/)
- [π³ (Pi3)](https://yyfz.github.io/pi3/)
- [VGGT-Ω](https://vggt-omega.github.io/)
- [Surflo](https://anttwo.github.io/surflo/)
