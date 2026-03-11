# DSAN-6500-Project

# Multimodal Image–Text Retrieval with Flickr30k

**Author:** Bo Zhu  
**Course:** DSAN-6500  
**Project Type:** Individual Project  
**Modality:** Multimodal (image + text)

---

## Project Overview

This project studies **image–text retrieval**: given a caption, retrieve the most relevant image; given an image, retrieve the most relevant caption.

The goal is to build a practical multimodal retrieval pipeline that starts with a simple baseline and improves over time using stronger image and text representations. The project is designed to be feasible for a semester-long individual project and to clearly demonstrate progress at each checkpoint.

This repository contains:
- project documentation
- exploratory data analysis (EDA)
- baseline retrieval code
- evaluation scripts and results
- demo materials

---

## Problem Framing + Scope

### Task Definition
This project focuses on two retrieval tasks:

1. **Text-to-Image Retrieval**  
   Given a text caption, retrieve the correct image from a candidate set.

2. **Image-to-Text Retrieval**  
   Given an image, retrieve the correct caption from a candidate set.

### Why This Problem?
Multimodal retrieval is a natural and well-scoped multimodal task because it requires combining information from both vision and language, while still allowing a simple and interpretable baseline.

### Success Criteria
The project will be considered successful if:
- the dataset is prepared and documented clearly
- a working retrieval pipeline is implemented
- retrieval quality is evaluated with standard ranking metrics
- strengths and failure modes are analyzed qualitatively and quantitatively
- a stronger representation is compared against the initial baseline

### Scope
To keep the project feasible, this work focuses on:
- retrieval, not full image caption generation
- a manageable subset or official split of Flickr30k/Flickr30k Entities
- pretrained feature extractors for the initial baseline
- nearest-neighbor / similarity-based retrieval before more advanced multimodal models

This scope is realistic for one semester and still leaves room for extension.

---

## Dataset

### Chosen Dataset
This project uses **Flickr30k / Flickr30k Entities**, a standard benchmark for image–caption tasks.

### Dataset Description
Each image is paired with multiple natural-language captions. This makes the dataset suitable for learning and evaluating cross-modal similarity between images and text.

Possible uses in this project:
- image-to-text retrieval
- text-to-image retrieval
- optional phrase grounding analysis as an extension

### Source
- Flickr30k Entities official repository / documentation
- Original Flickr30k image dataset access page

### Access Instructions
Because the full dataset is not stored directly in this repository, please download it separately.

1. Download the Flickr30k images from the official Flickr30k access page.
2. Download the Flickr30k Entities annotations from the official repository.
3. Place the files in the following structure:

```text
data/
  raw/
    flickr30k_images/
    flickr30k_entities/