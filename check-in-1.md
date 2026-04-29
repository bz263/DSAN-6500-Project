# Check-in 3: Advanced Extension — CLIP-Based Multimodal Retrieval

## 1. Overview

This check-in adds an advanced multimodal extension to the image-text retrieval project. The earlier system used traditional text features and image features, then mapped them into a shared representation space. The new extension uses CLIP, a pretrained vision-language model, to directly encode images and captions into a shared embedding space.

The goal of this extension is to improve both text-to-image retrieval and image-to-text retrieval. Instead of training a custom mapping between hand-designed image features and text embeddings, CLIP provides pretrained image and text encoders that already understand visual-semantic relationships.

This extension represents a major improvement over the earlier baseline and CNN-based models because CLIP was trained on large-scale image-text pairs. As a result, it can better match natural language descriptions with visually relevant images.

## 2. Advanced Topic Used

The advanced topic used in this check-in is multimodal representation learning through CLIP.

CLIP learns a shared embedding space for images and text. In this space, a caption and its matching image are expected to have high similarity, while unrelated image-text pairs have lower similarity. This makes CLIP naturally suitable for retrieval tasks.

For this project, CLIP is used in two directions:

1. Text-to-image retrieval: given a caption, retrieve the most relevant image.
2. Image-to-text retrieval: given an image, retrieve the most relevant caption.

This is different from the previous baseline approach, where text features and image features were created separately and then connected through a regression-style mapping. CLIP already contains a learned cross-modal alignment, so it is more effective for this task.

## 3. Model Comparison

Three main retrieval systems were compared:

| Model | Description |
|---|---|
| Classical Baseline | TF-IDF + SVD text embeddings with handcrafted image features such as color histograms and HOG |
| CNN Baseline | ResNet18 image features mapped into the text embedding space |
| CLIP Extension | Pretrained CLIP image and text encoders used directly in a shared embedding space |

The classical baseline provides a simple starting point, but it has limited visual understanding. It can capture some low-level image patterns, but it does not understand objects, actions, or scene-level meaning very well.

The CNN baseline improves over the classical baseline because ResNet18 extracts stronger visual features. However, it still requires a learned mapping into the text space, which can limit retrieval quality.

The CLIP model performs best because image and text features are already aligned during pretraining. This allows the model to compare captions and images directly using similarity scores.

## 4. Quantitative Results

The earlier baseline models produced weak retrieval results, especially for Recall@1. This is expected because matching natural language captions to images is a difficult multimodal task.

The CNN baseline improved retrieval performance compared with the classical model. In particular, the CNN model performed better because ResNet18 features captured stronger visual information than color histograms and HOG features.

The CLIP extension gave the strongest overall retrieval performance. It improved the quality of both text-to-image and image-to-text matching by using pretrained multimodal embeddings.

See more details in [CLIP Notebook](notebooks/CLIP.ipynb).

## 5. Text-to-Image Retrieval Analysis

In the text-to-image setting, the model receives a caption and ranks candidate images by similarity.

The classical baseline often struggles when the caption describes semantic content such as people, objects, actions, or scene context. This happens because the image features are mostly low-level visual features. Color histograms and HOG features can describe visual texture or shape, but they cannot fully represent the meaning of a caption.

The CNN baseline improves this task because ResNet18 image features capture higher-level visual patterns. However, the model still depends on a learned mapping from image features into a text embedding space, which introduces information loss.

CLIP performs better because the text and image encoders were trained together. A caption such as a person riding a bike, a dog running through grass, or children playing near water can be matched more directly to images containing those concepts.

## 6. Image-to-Text Retrieval Analysis

In the image-to-text setting, the model receives an image and ranks candidate captions by similarity.

This direction is also difficult because many captions can describe the same image in different ways. For example, one caption may focus on the people, another may focus on the background, and another may focus on the action.

The classical baseline has difficulty with this because the image representation does not contain enough semantic information. The CNN baseline improves the image representation, but the mapping to text space is still limited.

CLIP provides stronger image-to-text retrieval because the image embedding is already trained to align with natural language descriptions. This makes the retrieved captions more semantically related to the image, even when the wording is not identical to the ground-truth caption.

## 7. Why CLIP Improves Performance

CLIP improves retrieval performance because it solves the main weakness of the earlier systems: the gap between visual features and language features.

The classical baseline and CNN baseline create visual features and text features separately. The project then tries to connect these spaces using a mapping model. This approach can work, but the alignment is limited by the training data and the quality of the feature representations.

CLIP avoids this problem by using a pretrained shared embedding space. Images and captions are encoded into vectors that can be compared directly. This makes the retrieval task simpler and more accurate.

The performance gain comes from three main factors:

1. CLIP was pretrained on large-scale image-text data.
2. CLIP learns semantic alignment between language and vision.
3. CLIP does not require a separate regression mapping from image features to text features.

## 8. Prompt and Caption Behavior

The CLIP model works especially well when captions contain clear visual information. Captions describing objects, people, actions, locations, and scene context tend to produce better retrieval results.

Captions that are too vague or abstract are harder for the model. For example, a caption with general wording such as “a nice outdoor scene” provides less useful retrieval information than a caption such as “a group of people walking on a beach near the water.”

This shows that retrieval quality depends not only on the model but also on the descriptive quality of the text query.

## 9. Limitations

Although CLIP improves retrieval quality, several limitations remain.

First, CLIP can still confuse visually similar scenes. Images with similar objects, backgrounds, or activities may receive similar scores even if the exact ground-truth image is different.

Second, Recall@1 remains challenging because many images in Flickr30k have overlapping content. A retrieved image may look semantically correct even when it is not the exact labeled match.

Third, CLIP is a pretrained model, so its performance depends on patterns learned from external training data. This can introduce bias or uneven performance across different image types.

Finally, the project evaluates retrieval using Recall@K, which rewards exact ground-truth matching. In some cases, a retrieved image or caption may be reasonable but still counted as incorrect because it is not the original paired item.

## 10. Qualitative Examples

The qualitative examples show that CLIP produces more meaningful retrieval results than the earlier models.

The examples include:

1. A successful CLIP text-to-image query.
2. A successful CLIP image-to-text query.

In the successful text-to-image case, the retrieved image matches the major objects and scene described by the caption. In the successful image-to-text case, the retrieved caption describes the main visual content of the image.

See more details in [CLIP Notebook](notebooks/CLIP.ipynb).

## 11. Main Findings

The main finding is that CLIP provides the strongest retrieval performance among the tested approaches.

The classical baseline is useful as a simple reference model, but it is limited by handcrafted image features and shallow text representations. The CNN baseline improves visual representation quality, but it still depends on a learned mapping between separate feature spaces.

CLIP gives the best results because it directly represents images and text in a shared semantic embedding space. This makes it much more suitable for image-text retrieval.

Overall, the advanced extension successfully improves the project by moving from separate unimodal feature engineering toward pretrained multimodal representation learning.

## 12. Conclusion

This check-in extends the project from traditional feature-based retrieval to modern multimodal retrieval using CLIP. The result is a stronger and more realistic system for matching images and captions.

The results show that pretrained vision-language models are highly effective for this type of task. CLIP improves both text-to-image and image-to-text retrieval by using semantic alignment between visual and language representations.

This extension strengthens the project because it demonstrates a clear progression:

Classical baseline → CNN visual features → CLIP multimodal embeddings

The final CLIP-based approach is the most effective model because it directly addresses the central challenge of the project: connecting natural language descriptions with visual content.