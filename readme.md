# Skin Lesion Segmentation

Automatic segmentation of dermoscopic skin lesion images using texture analysis (LBP), CIE Lab color space transformation, and k-means++ clustering.

**Authors:** Bakir Habib, Ellefi Ala  
**Supervisor:** M. Pietro Gori  
**Course:** 4IM01 — Télécom Paris / Institut Polytechnique de Paris, 2025-2026

---

## Overview

The pipeline segments skin lesions from dermoscopic images in three main stages:

1. **Preprocessing** — hair removal (DullRazor) + contrast enhancement (CLAHE)
2. **Segmentation** — LBP texture descriptors + CIE Lab clustering (k-means++)
3. **Post-processing** — convex hull mask refinement

Final mean Dice score: **0.912**

---

## Pipeline

```
Input Image → Preprocessing → Segmentation → Post-processing → Output Mask
```

### 1. Preprocessing

#### Hair Removal (DullRazor)
Detects and removes hair artifacts using morphological closing with directional structuring elements (0°, 22°, 45°, 67°, 90°, 112°), followed by Telea inpainting and Gaussian smoothing (kernel 5×5, σ=1.2).

Hair mask per channel:
```
G_r = | O_r - max(O_r•S_h, O_r•S_d, O_r•S_v, O_r•S_22, O_r•S_67, O_r•S_112) |
M_r(x,y) = 1 if G_r(x,y) > 25, else 0
M = M_r ∪ M_g ∪ M_b
```

#### CLAHE
Applied on the luminance channel to improve contrast between skin and lesion, especially in low-contrast images. Prevents over-amplification of noise via clip limit.

---

### 2. Segmentation

#### Local Binary Patterns (LBP)
Luminance Y is extracted from RGB, then LBP is computed per pixel by comparing each pixel to its 8 neighbors:
```
LBP = Σ s(I_p - I_c) · 2^p,   s(x) = 1 if x > 0, else 0
```
LBP codes are grouped into 36 rotation-invariant groups. A Gaussian filter is applied to produce smoothed texture map L.

#### Color Space Transformation
Pseudo-RGB is built as `R=L, G=Y, B=L`, then converted through gamma correction → XYZ (D65) → CIE L\*a\*b\*. Only the a\* and b\* channels are used for clustering (L\* is discarded).

#### K-Means++ Clustering
Pixels are clustered in (a\*, b\*) space into 2 clusters (max 100 iterations, 3 restarts). The lesion cluster is identified as the one with the highest `mean(a*) - mean(b*)` score, since lesions appear redder (positive a\*) than surrounding skin.

---

### 3. Post-processing — Convex Hull

The largest contour in the binary mask is identified as the lesion. Nearby secondary contours (within a predefined distance threshold) are merged with it. A convex hull is computed over all selected points and filled to produce the final smooth mask.

---

## Evaluation

**Metric:** Dice Score
```
Dice(A, B) = 2|A ∩ B| / (|A| + |B|)
```

| Stage | Mean Dice |
|---|---|
| No preprocessing | 0.708 |
| + Hair removal | 0.754 |
| + CLAHE + Convex Hull | **0.912** |

---

## Dataset

20 dermoscopic images from the ISIC dataset, each with a ground truth segmentation mask. Images vary in lesion type, texture, contrast, hair density, and illumination conditions.

---

## References

1. Cavalcanti et al., *Shading Attenuation in Human Skin Color Images*, 2010.
2. Pereira et al., *Dermoscopic skin lesion image segmentation based on Local Binary Pattern Clustering*, Biomedical Signal Processing and Control, 2020.
3. Lee et al., *DullRazor: A software approach to hair removal from images*, Computers in Biology and Medicine, 1997.