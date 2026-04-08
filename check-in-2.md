# Check-In 2: Multimodal Image-Text Retrieval with Flickr30k

## Project Overview
This project studies **multimodal retrieval** on the Flickr30k dataset. The goal is to learn image and text representations that allow:

1. **Text-to-Image Retrieval**: given a caption, retrieve the correct image.
2. **Image-to-Text Retrieval**: given an image, retrieve a matching caption.

For Check-In 2, I moved from dataset inspection and planning to a working retrieval pipeline with two baseline models:

- a **classical baseline** using hand-crafted image features
- a **CNN baseline** using a pretrained ResNet18 encoder

Both models are evaluated in the same shared text space using the same Recall@K metrics.

---

## Dataset and Split
I used the **Flickr30k** dataset with image-caption pairs.

### Basic dataset facts
- Total image-caption pairs: **158,915**
- Unique images: **31,783**
- Captions per image: **5** for nearly every image
- One caption row contained a missing value and was removed during cleaning
- Duplicate rows found: **34**
- Missing image files: **0**

### Caption statistics
- Mean caption length: **13.39 words**
- Median caption length: **12 words**
- Maximum caption length: **82 words**

### Image statistics
Using a random sample of 500 images:
- Mean width: **457.55 px**
- Mean height: **394.16 px**
- Mean aspect ratio: **1.23**
- Many images are landscape-oriented, but portrait and unusually wide images also appear

### Train/Validation/Test split
To avoid leakage, the split was done by **unique image ID**, not by caption row.

- **Train**: 22,248 images / 111,240 pairs
- **Validation**: 4,767 images / 23,835 pairs
- **Test**: 4,768 images / 23,840 pairs

This split is important because each image has multiple captions. Splitting by caption rows would allow captions from the same image to appear across train and test sets and would make retrieval performance look artificially better.

---

## Retrieval Setup
The retrieval system uses a shared evaluation framework for both baselines.

### Text representation
Captions were converted into TF-IDF features and then reduced into a dense latent space using **Truncated SVD**.

- TF-IDF max features: **2000**
- Stop words: English
- N-grams: unigrams
- Minimum document frequency: **5**
- SVD dimension: **16**

To keep the baseline lightweight, I used **the first caption per image** when building the image-level training target. Caption-level evaluation still uses all test captions associated with each test image.

### Evaluation metrics
I used:
- **Recall@1**
- **Recall@5**
- **Recall@10**

for both:
- **Text-to-Image**
- **Image-to-Text**

These metrics measure whether the correct match appears in the top-k retrieved results.

### Shared evaluation size
- Test images used in retrieval: **4,768**
- Test captions used in retrieval: **23,840**

---

## Baseline 1: Classical Retrieval Model
The first baseline avoids deep learning and uses hand-crafted visual features.

### Image features
For each image, I extracted:
- **RGB color histograms**
- **HOG features** for local shape and texture

If `skimage` is unavailable, the notebook falls back to a simpler grayscale and gradient-based feature representation.

### Mapping into text space
A **Ridge regression** model is trained to map image features into the same reduced TF-IDF/SVD text space used for captions. Retrieval is then done using cosine similarity.

### Why this baseline matters
This baseline is simple, interpretable, and computationally cheap. It gives a lower bound for retrieval performance before using stronger learned visual features.

---

## Baseline 2: CNN Retrieval Model
The second baseline uses a pretrained CNN.

### Architecture
- Backbone: **pretrained ResNet18**
- Final classification layer removed
- Added projection head:
  - Linear
  - ReLU
  - Dropout(0.2)
  - Linear
- Output normalized into the same text latent space

### Training setup
- Only part of the backbone is fine-tuned; earlier ResNet layers remain frozen
- Loss: **cosine regression loss**
- Optimizer: **AdamW**
- Learning rate: **1e-3**
- Weight decay: **1e-4**
- Batch size: **32** for train, **64** for eval
- Training ran on **CUDA**
- Early stopping patience: **2**
- Total epochs completed: **6**

### Training progress
Validation loss improved steadily across training:
- Epoch 1: train 0.4542, val 0.4200
- Epoch 2: train 0.4289, val 0.4059
- Epoch 3: train 0.4208, val 0.4033
- Epoch 4: train 0.4146, val 0.3971
- Epoch 5: train 0.4090, val 0.3952
- Epoch 6: train 0.4044, val 0.3936

This suggests the CNN baseline is learning a better mapping into the shared text space than the classical model.

---

## Results

### Retrieval performance
| Baseline | Task | R@1 | R@5 | R@10 |
|---|---|---:|---:|---:|
| Classical | Text-to-Image | 0.0013 | 0.0052 | 0.0098 |
| Classical | Image-to-Text | 0.0004 | 0.0019 | 0.0044 |
| CNN | Text-to-Image | 0.0076 | 0.0278 | 0.0486 |
| CNN | Image-to-Text | 0.0038 | 0.0212 | 0.0394 |

### Main takeaway
The **CNN baseline clearly outperforms the classical baseline** on every retrieval metric.

A rough comparison shows:
- CNN Text-to-Image **R@1** is about **5.8x higher** than the classical baseline
- CNN Text-to-Image **R@10** is about **5x higher**
- CNN Image-to-Text **R@5** is about **11x higher**
- CNN Image-to-Text **R@10** is about **9x higher**

Even though the absolute recall values are still low, the results are meaningful for this stage: they show that learned visual features transfer better to multimodal retrieval than hand-crafted features.

---

## Interpretation
Several patterns explain why the scores are still modest.

### 1. The shared text space is very compressed
The SVD dimension is only **16**, which keeps the pipeline lightweight but also limits expressiveness.

### 2. Only one caption per image is used as the training target
This speeds up training, but it throws away useful supervision from the other four captions.

### 3. Retrieval is inherently difficult on Flickr30k
Many scenes are visually similar, and captions often focus on different details of the same image. A retrieved result can be semantically close while still being counted as incorrect.

### 4. The current model aligns images to a reduced text target rather than learning a full contrastive joint embedding
This is simpler than CLIP-style contrastive learning, but it is also less powerful.

---

## Qualitative Analysis Plan
The notebook includes helper functions for qualitative inspection of retrieval results.

I prepared code to show:
- top-k images for a caption query
- top-k captions for an image query
- side-by-side comparison between the classical baseline and the CNN baseline

This part is useful because retrieval quality is not fully captured by Recall@K alone. In Flickr30k, some “wrong” retrievals are still visually or semantically close to the query.

The notebook also includes a failure-analysis section focused on:
- visually similar scenes with different meanings
- captions that emphasize actions rather than large objects
- crowded scenes
- fine-grained attributes
- noisy or subjective captions

---

## Runtime / Practical Notes
The notebook also records timing for the TF-IDF/SVD pipeline.

Key observations:
- TF-IDF and SVD are very fast at this scale
- Most of the computational cost comes from image feature extraction and CNN training
- To keep runtime manageable, I reduced:
  - TF-IDF vocabulary size from a larger setting to **2000**
  - SVD dimension to **16**
  - caption aggregation to **one caption per image** during target construction

These choices were made to ensure the baseline could run reliably on my environment while still producing usable retrieval results.

---

## What Changed from Check-In 1
Compared with Check-In 1, this checkpoint adds:

- a completed train/validation/test split by image ID
- a cleaned caption-processing pipeline
- TF-IDF + SVD text targets
- a full **classical retrieval baseline**
- a full **CNN retrieval baseline**
- retrieval metrics for both directions
- a saved results table (`checkin2_results.csv`)
- qualitative retrieval utilities for examples and failure analysis

So this checkpoint moves the project from **planning and EDA** to a **working baseline retrieval system**.

---

## Next Steps
The next stage of the project will focus on improving alignment quality.

### Planned improvements
1. **Use all five captions per image** instead of only the first caption.
2. Increase the text representation capacity with a stronger language encoder.
3. Replace the regression-style setup with a **contrastive multimodal objective**.
4. Try a stronger pretrained backbone such as **CLIP** or a larger vision encoder.
5. Add better qualitative examples and explicit failure-case discussion in the final report.
6. Experiment with fine-tuning strategy, embedding dimension, and data augmentation.

### Expected impact
These changes should improve retrieval performance substantially, especially on semantically rich queries where word choice and visual detail both matter.

---

## Files Produced
The notebook saves the following outputs:
- `train_pairs.csv`
- `val_pairs.csv`
- `test_pairs.csv`
- `checkin2_results.csv`

The repository submission for this checkpoint should include:
- the updated notebook
- this `check-in-2.md`
- the saved results CSV
- retrieval screenshots or figures if required
- dataset access instructions in the README

---

## Conclusion
Check-In 2 establishes a complete baseline retrieval pipeline for Flickr30k.

The project now has:
- cleaned data
- leakage-safe dataset splits
- a shared text latent space
- two retrieval baselines
- quantitative evaluation in both retrieval directions

The main result is that the **ResNet18 CNN baseline consistently outperforms the classical hand-crafted baseline**, which supports moving toward stronger multimodal representation learning in the next phase of the project.