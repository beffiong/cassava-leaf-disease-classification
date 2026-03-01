# Cassava Leaf Disease Classification — YC Application Transcript

## 60-Second Video Script

Hi, I'm [Founder Name].

Cassava feeds over 800 million people worldwide — it's a critical staple crop across sub-Saharan Africa. But cassava farmers lose up to 40% of their harvest every year to undetected leaf diseases. They have no affordable, fast way to diagnose what's wrong before the damage spreads.

I built a deep learning model that can identify cassava leaf disease from a single photo taken on a phone. You point your camera at a leaf, and within seconds the model tells you exactly which of four diseases the plant has — or confirms it's healthy.

The model was trained on 21,367 labelled images crowdsourced from farmers in Uganda and annotated by experts at the National Crops Resources Research Institute. I used advanced techniques including CutMix, MixUp, FMix data augmentation, cross-validation, and model ensembling — achieving a top competition score on Kaggle.

The goal is to put this into a mobile app so any farmer with a smartphone can diagnose their crops instantly, get treatment recommendations, and save their harvest.

---

## Project Summary

**What it does:**
An end-to-end deep learning solution for classifying cassava leaf diseases from images. The model identifies 4 disease types — Cassava Bacterial Blight, Cassava Brown Streak Disease, Cassava Green Mottle, Cassava Mosaic Disease — or labels the leaf as Healthy.

**Problem:**
Cassava is the second largest provider of carbohydrates in Africa. Viral diseases threaten the crop and farmers lack access to affordable, expert-level diagnostic tools. Current diagnosis relies on costly agronomist visits that most smallholder farmers cannot afford.

**Dataset:**
- 21,367 labelled images collected from farmers in Uganda
- Crowdsourced and annotated by expert agronomists at NaCRRI / Makerere University AI Lab
- Represents real-world conditions: photos taken in the field on consumer devices

**Technical Approach:**

| Component | Detail |
|-----------|--------|
| Framework | TensorFlow 2.x |
| Training hardware | TPU (Google Colab) |
| Inference hardware | GPU |
| Data pipeline | `tf.data.Dataset` with TFRecords |
| Augmentation | CutMix, MixUp, FMix + Albumentations |
| Validation | K-Fold Cross Validation |
| Prediction | Ensemble of multiple models |
| Training epochs | 100 |
| Precision | Mixed Precision (FP16/FP32) |
| Optimisation | XLA compilation |

**Key Features:**
- Custom learning rate scheduler for stable convergence
- CutMix, MixUp, FMix augmentation techniques to improve generalisation
- Model ensemble for higher accuracy and robustness
- TPU-trained model ported to GPU-compatible inference notebook for submission
- Full training, evaluation, and visualisation pipeline in Jupyter notebooks

**Results:**
- Achieved competitive score on the Kaggle Cassava Leaf Disease Classification leaderboard
- Low loss, high accuracy confirmed by confusion matrix and accuracy/loss plots

**Outcome Visualisations:**
- Label distribution plots
- Augmented sample previews (CutMix, MixUp, FMix)
- Training accuracy and loss curves
- Normalised confusion matrix
- Kaggle competition submission score

**What's Next:**
- Package the model into a lightweight mobile-friendly API (TensorFlow Lite)
- Build a mobile app for Android/iOS where farmers photograph leaves for instant diagnosis
- Add treatment recommendation engine per disease type
- Partner with NGOs and agricultural extension services in Uganda, Nigeria, and Ghana for deployment
