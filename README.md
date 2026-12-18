# LARED: Large-Angle Rotation-Equivariant Descriptor

Official repository of the paper

> **LARED: Large-Angle Rotation-Equivariant Descriptor for Robust Local Feature Matching**
> Hao Xing, Wenlan Shen, Xiangyu Fu, Xuedong Zhang, Gordon Cheng, Darius Burschka, Alexander König
> *Pattern Recognition*, under review.

LARED is a compact (0.41M parameters) patch descriptor built from steerable convolutions. Rotating the input patch cyclically shifts its descriptor channels; this shift is used as a parameter-free steerer for a test-time search over rotation hypotheses from a single forward pass. The repository also hosts the two datasets of the paper:

- **SimPatches**: a feature-centric training dataset of patch pairs rendered from scanned object meshes, with controlled out-of-plane rotation and exact correspondences.
- **ManipRot-450**: a real-world benchmark of 450 RGB-D image pairs recorded with two wrist-mounted cameras on a dual-arm robot, with relative camera rotations between 30° and 162°.

## Status

The code, the trained models, and both datasets will be released upon acceptance of the paper.

## Datasets

| Dataset | Content | Size | Link |
|---|---|---|---|
| ManipRot-450 | 450 RGB-D pairs, ground-truth rotation angles and relative poses, evaluation script | 1.4 GB | coming soon <!-- TODO: DOI --> |
| SimPatches (patches) | 1,800 scenes, patches, 3-D points, correspondences, and poses (HDF5) | 63 GB | coming soon <!-- TODO: DOI --> |
| SimPatches (rendered views) | RGB views of all scenes | 80 GB | coming soon <!-- TODO: DOI --> |

## Code

Coming soon: training on PhotoTour and SimPatches, evaluation on HPatches, Roto-360, SimPatches, and ManipRot-450, the SimPatches generator (Isaac Sim), and the trained models.

## Citation

```bibtex
@article{xing_lared,
  title   = {{LARED}: Large-Angle Rotation-Equivariant Descriptor for Robust Local Feature Matching},
  author  = {Xing, Hao and Shen, Wenlan and Fu, Xiangyu and Zhang, Xuedong and Cheng, Gordon and Burschka, Darius and K{\"o}nig, Alexander},
  journal = {Pattern Recognition},
  note    = {Under review}
}
```

## License

To be announced with the release.
