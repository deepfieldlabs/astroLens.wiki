# Galaxy Mode

Galaxy Mode uses a **Vision Transformer (ViT)** for classification and an **ensemble of 3 OOD detection methods** to flag anomalous galaxies.

## Vision Transformer (ViT)

AstroLens uses Google's Vision Transformer architecture, treating images as sequences of 16x16 pixel patches:

1. Image split into 16x16 patches
2. Each patch embedded into a vector
3. Transformer processes patches with self-attention
4. Output classifies into one of 10 galaxy types (Galaxy10 dataset)

**Fine-tuning results:**
- Base model: `google/vit-base-patch16-224`
- Before fine-tuning: 79.0% accuracy
- After fine-tuning: **83.9% accuracy** (+4.9%)
- Training: 10 epochs, AdamW, cosine LR schedule

### Galaxy10 Classes

1. Disturbed Galaxies
2. Merging Galaxies
3. Round Smooth Galaxies
4. In-between Round Smooth Galaxies
5. Cigar Shaped Smooth Galaxies
6. Barred Spiral Galaxies
7. Unbarred Tight Spiral Galaxies
8. Unbarred Loose Spiral Galaxies
9. Edge-on Galaxies without Bulge
10. Edge-on Galaxies with Bulge

## Out-of-Distribution (OOD) Detection

OOD detection identifies images unlike anything in the training data. AstroLens uses **3 complementary methods** with majority voting:

### 1. Maximum Softmax Probability (MSP)
- Converts logits to probabilities via softmax
- Low max probability = model uncertain = suspicious
- Score: `1 - max(softmax(logits))`

### 2. Energy-Based Detection
- Free energy score: `E(x) = -T * log(sum(exp(logit_i / T)))`
- Higher energy = lower confidence = more likely OOD
- Based on: Liu et al., NeurIPS 2020

### 3. Mahalanobis Distance
- Distance from image embedding to nearest class centroid
- Uses shared covariance matrix of all classes
- Based on: Lee et al., NeurIPS 2018

**Ensemble voting:** If 2+ methods flag an image, it's marked anomalous. Reduces false positives.

**Adaptive threshold:** Auto-calibrates to the 90th percentile of OOD scores. Top 10% flagged.

## Morphology Analysis

### CAS Parameters

| Parameter | Measures | High Value | Low Value |
|-----------|----------|------------|-----------|
| **Concentration** | Light centrality | >3.5: Elliptical/compact | <2.5: Diffuse/irregular |
| **Asymmetry** | Rotational symmetry | >0.35: Merger signatures | <0.1: Symmetric |
| **Smoothness** | Clumpiness | >0.2: Star-forming | <0.05: Smooth elliptical |

### Gini-M20

- **Gini:** Pixel brightness inequality (0=uniform, 1=concentrated)
- **M20:** Spread of brightest 20% pixels
- **Merger detection:** Gini > -0.14 * M20 + 0.33 (Lotz et al. 2004)

## Catalog Cross-Reference

Anomalies are checked against:

| Database | Objects | Coverage |
|----------|---------|----------|
| **SIMBAD** | ~15M objects | Identifiers, types, bibliography |
| **NED** | ~400M objects | Redshifts, photometry |
| **VizieR** (SDSS DR12) | Photometric catalog | u, g, r, i, z magnitudes |

Results classified as: **Known**, **Published** (studied), or **Unknown** (potential discovery).
