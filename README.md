# DSAN-6500-Project
**Author:** Bo Zhu  

# Multimodal Image–Text Retrieval with Flickr30k

This repository contains my DSAN-6500 individual project on multimodal image–text retrieval using Flickr30k.

## Project Documents

- [Check-In 1](check-in-1.md)
- [Notebook / EDA Demo](notebooks/main.ipynb)

## Dataset Access

The dataset used in this project was downloaded from:
- [awsaf49/flickr-dataset](https://github.com/awsaf49/flickr-dataset)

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
- the Flickr30k image-caption dataset
- pretrained feature extractors for the initial baseline
- nearest-neighbor / similarity-based retrieval before more advanced multimodal models

This scope is realistic for one semester and still leaves room for extension.

---

## Dataset

### Chosen Dataset

This project uses a Flickr30k image-caption dataset package containing:
- an `Images/` folder with image files
- a `captions.txt` file with image filenames and captions

### Dataset Structure

The dataset is expected in the following location:

```text
data/
  flickr30k/
    Images/
    captions.txt