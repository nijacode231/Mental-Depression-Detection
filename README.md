# 🧠 Early Mental Depression Detection System

A Multimodal Deep Learning Approach for Early Detection of Depression Using Audio, Visual, and Textual Cues

---

## 🌟 Inspiration

Depression is a silent and complex mental health condition that often goes unnoticed until it becomes severe. Traditional diagnosis relies heavily on self-reported symptoms and clinical interviews, which may fail to capture subtle behavioral changes.

This project is inspired by the need for an **automatic, accurate, and early detection system** for depression. Research shows that depression manifests through multiple signals, including:

* Changes in speech patterns
* Facial expressions and body posture
* Emotional and linguistic cues in spoken language

By combining **audio, visual, and text modalities**, this system aims to capture these subtle indicators and support early intervention.

---

## ❗ Problem Statement

Depression does not always express itself clearly through words alone. It is reflected in:

* Hesitations and pauses in speech
* Reduced facial expressions and eye contact
* Emotional tone and word choice

Existing approaches often depend on questionnaires and self-assessment, which can miss these hidden signals.

### **Objective**

To build a multimodal deep learning model that can:

* Analyze audio, video, and text together
* Detect subtle behavioral patterns
* Predict different levels of depression accurately

### **Key Challenges**

1. Synchronizing audio, video, and text data
2. Detecting subtle signals amid noise
3. Designing a model adaptable to individual differences

---

## 📘 Introduction

Depression is a growing global concern, and early diagnosis is essential for effective treatment. Conventional clinical interviews are time-consuming and subjective.

This project mimics a clinical interview process by analyzing:

* **What is said** (text)
* **How it is said** (audio)
* **How the person behaves** (video)

A deep learning framework is developed to fuse these three modalities and classify individuals into different depression levels. This multimodal approach improves accuracy and interpretability compared to single-modality systems.

---

## ⚙️ System Approach

### 🔹 System Overview

The system extracts features from:

* Audio signals
* Facial expressions and visual cues
* Transcribed speech text

These features are aligned using timestamps to preserve temporal relationships.

---

### 🔹 Gating Mechanism

A gating mechanism controls the contribution of each modality by assigning learnable weights. This allows the model to:

* Focus on important features
* Reduce noise from less informative signals

A word-level LSTM processes the fused features to capture temporal dependencies.

---

### 🔹 Hybrid Fusion Strategy

The system uses a **hybrid fusion approach**, combining:

* Early fusion (feature-level integration)
* Late fusion (decision-level integration)

This improves performance and ensures better utilization of multimodal information.

---

## 🧪 Procedure

### 1️⃣ Required Libraries

* NumPy, Pandas
* NLTK, Gensim
* Keras, TensorFlow
* Scikit-learn
* Matplotlib

---

### 2️⃣ Dataset Description

The project uses the **DAIC-WOZ Dataset**, developed by the University of Southern California. It contains:

* Audio and video recordings
* Transcribed interviews
* Psychological assessments

The dataset includes interviews conducted by a virtual agent and annotated with verbal and non-verbal features.

---

### 3️⃣ Data Preprocessing

**Video Modality**

* Facial landmarks (2D & 3D)
* Facial Action Units (AU)
* Eye gaze and head pose features

**Audio Modality**

* MFCCs
* Pitch and voice quality features
* Spectral and prosodic parameters

**Text Modality**

* Sentence-level transcripts
* Speaker labels
* Emotional annotations

---

### 4️⃣ Model Training

* Audio and video features pass through highway layers
* Dimensionality reduction using dense layers
* Feature fusion using LSTM / Bi-LSTM
* Final prediction using sigmoid activation
* Early stopping for optimized training

---

### 5️⃣ Intel oneAPI Optimization

The model is trained using **Intel oneAPI** to improve performance.

**Advantages**

* Faster training time
* Improved accuracy
* CPU–GPU compatibility
* Efficient for low-powered systems

---

### 6️⃣ Model Saving

The trained model is saved for performance evaluation using accuracy and loss metrics.

---

## 📊 Results: Accuracy & Loss

The model demonstrates:

* Stable convergence
* Reduced training loss
* Improved classification accuracy

Graphs show consistent performance across training and validation phases.

---

## ✅ Conclusion

This project presents an effective multimodal framework for early depression detection by integrating audio, visual, and text-based features. The use of gating mechanisms and hybrid fusion significantly improves prediction accuracy.