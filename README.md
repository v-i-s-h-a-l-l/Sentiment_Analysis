# Multimodal Tamil Emotion Recognition 🎙️+📝 ➔ 🎭

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)](https://pytorch.org/)
[![HuggingFace](https://img.shields.io/badge/HuggingFace-F9AB00?style=flat&logo=huggingface&logoColor=white)](https://huggingface.co/)
[![Wav2Vec2](https://img.shields.io/badge/Wav2Vec2-Audio-success)](#)
[![XLM-RoBERTa](https://img.shields.io/badge/XLM--R-Text-success)](#)

> **A multimodal emotion recognition system for Tamil that combines speech and text signals to improve emotion prediction accuracy.**

## 📌 Overview

This project implements a state-of-the-art multimodal emotion recognition pipeline for the Tamil language. The system accurately classifies emotions into six categories (**Angry, Sad, Fear, Surprise, Neutral, Happy**) by processing both acoustic features from speech and semantic features from the corresponding transcribed text. 

The pipeline leverages **Sarvam Saarika** for Speech-to-Text conversion, processes the audio using a **Wav2Vec2** model, and evaluates the text with an **XLM-RoBERTa** model. Finally, the system employs **Late Weighted Fusion** to merge the predictions and yield a highly robust emotion classification.

---

## 🏗️ System Architecture

```mermaid
graph TD;
    A[Audio Input] -->|Speech Signal| B[Sarvam Saarika STT]
    A -->|Raw Audio| C[Audio Model: Wav2Vec2]
    B -->|Transcribed Text| D[Text Model: XLM-R]
    
    C -->|Audio Probabilities| E[Late Weighted Fusion]
    D -->|Text Probabilities| E
    
    E -->|Fusion = 0.75 * Text + 0.25 * Audio| F((Final Emotion Prediction))
    
    style A fill:#2e3440,stroke:#88c0d0,stroke-width:2px,color:#d8dee9
    style B fill:#3b4252,stroke:#8fbcbb,stroke-width:2px,color:#d8dee9
    style C fill:#3b4252,stroke:#81a1c1,stroke-width:2px,color:#d8dee9
    style D fill:#3b4252,stroke:#81a1c1,stroke-width:2px,color:#d8dee9
    style E fill:#434c5e,stroke:#5e81ac,stroke-width:2px,color:#d8dee9
    style F fill:#8fbcbb,stroke:#2e3440,stroke-width:2px,color:#2e3440
```

---

## 📊 Dataset

I curated two custom datasets specifically for this project consisting of natural emotional variations across participants aged **14 – 35 years**. Both datasets were manually labeled for six emotional classes.

### 🎧 Audio Dataset
**(Total Samples: ~994)**

| Emotion | Samples |
| :--- | :--- |
| **Angry** 😡| 189 |
| **Sad** 😢 | 185 |
| **Fear** 😨 | 125 |
| **Happy** 😄 | 169 |
| **Neutral** 😐| 181 |
| **Surprise** 😲| 185 |

### 📝 Text Dataset
**(Total Samples: 3,347)**

| Emotion | Samples |
| :--- | :--- |
| **Sad** 😢 | 568 |
| **Happy** 😄 | 567 |
| **Surprise** 😲| 563 |
| **Neutral** 😐| 562 |
| **Fear** 😨 | 556 |
| **Angry** 😡| 531 |

---

## 🧠 Models & Performance

### 1️⃣ Speech Emotion Model
- **Architecture**: `Wav2Vec2`
- **Purpose**: Extracts acoustic features from raw audio to classify emotion directly from speech signals.
- **Performance (Accuracy)**: **74%**
- **Observations**: There is occasional overlap between `Fear` and `Neutral` due to similarity in acoustic features, but it classifies `Surprise` with high accuracy.

### 2️⃣ Text Emotion Model
- **Architecture**: `XLM-RoBERTa`
- **Purpose**: Understands Tamil semantic and contextual cues to classify emotion from textual content.
- **Performance (Accuracy)**: **96%**
- **Observations**: Very strong diagonal performance across the confusion matrix with minimal misclassifications. Exhibits high semantic understanding of Tamil sentences.

### 🔗 Multimodal Fusion (Late Weighted Fusion)
Speech and text often provide different but complementary emotional cues. Fusion helps reduce misclassifications, improves robustness, and effectively combines acoustic + semantic signals.

**Final Prediction Formula:**
```math
\text{Final Prediction} = (0.75 \times \text{Text Model Probability}) + (0.25 \times \text{Audio Model Probability})
```

---

## 🔍 Model Evaluation

*(Graphics showing model evaluation results from the Test Set)*

### Speech Model Confusion Matrix
<!-- Update the path below if your image file is named differently -->
![Audio Model Confusion Matrix](confusion_matrix/audio_model_confusion.png)
<p align="center"><i>Visualizes the performance of the Wav2Vec2 speech emotion model.</i></p>

### Text Model Confusion Matrix
<!-- Update the path below if your image file is named differently -->
![Text Model Confusion Matrix](confusion_matrix/text_model_confusion.png)
<p align="center"><i>Demonstrates the strong semantic understanding and high accuracy of XLM-R on Tamil text.</i></p>

---

## 🧪 Testing Results

The integrated system was evaluated on real-world test sentences using the Speech-to-Text inference pipeline.

| Test Case | Text (Tamil) | Predicted Emotion | Correct? |
| :---: | :--- | :--- | :---: |
| 1 | அவன் பண்ணது எனக்கு எவ்வளோ சோகமா இருக்கு தெரியுமா? | **Sad** 😢 | ✅ |
| 2 | ஏண்டா என்னைய பாத்தா செருப்பு மாதிரி இருக்கா? | **Angry** 😡 | ✅ |
| 3 | தயவுசெய்து கடுப்பேத்தாமா பாயிண்ட்டுக்கு மட்டும் வரியா? | **Angry** 😡 | ✅ |
| 4 | ஐயோ இப்படி ஆயிடுச்சே என்ன பண்றது? | **Surprise** 😲 | ✅ |
| 5 | எனக்கு இன்னைக்கு தான்டா ரொம்ப ஆனந்தமா இருக்கு. | **Happy** 😄 | ✅ |

*All 5 test samples were predicted correctly by the combined multimodal system.*

---

## 📂 Repository Structure

```text
📦 Speech and text emotion recognition
 ┣ 📂 datasets
 ┃ ┣ 📂 audio_dataset
 ┃ ┗ 📂 text_dataset
 ┣ 📂 training
 ┃ ┣ 📜 train_audio_model.py
 ┃ ┗ 📜 train_text_model.py
 ┣ 📂 models
 ┃ ┣ 📂 wav2vec_emotion_model
 ┃ ┗ 📂 text_emotion_model
 ┣ 📂 testing
 ┃ ┗ 📜 inference_pipeline.py
 ┗ 📂 confusion_matrix
   ┣ 🖼️ audio_model_confusion.png
   ┗ 🖼️ text_model_confusion.png
```

---

## 🛠️ Technologies Used

- **Programming:** Python
- **Deep Learning:** PyTorch, HuggingFace Transformers
- **Architectures:** Wav2Vec2, XLM-RoBERTa
- **APIs/Services:** Sarvam Saarika STT
- **Data & Visualization:** Librosa, Scikit-learn, Matplotlib, Seaborn

---

## 🚀 Key Contributions

- [x] Curated custom Tamil emotion datasets (Speech & Text)
- [x] Built speech emotion classifier using Wav2Vec2
- [x] Built text emotion classifier using XLM-R
- [x] Integrated Sarvam Saarika speech-to-text pipeline
- [x] Implemented multimodal late weighted fusion strategy
- [x] Achieved strong multimodal emotion recognition performance on real-world test cases

---

## 🔮 Future Improvements

- [ ] Transition from Late Fusion to **Cross-Modal Transformer Fusion** for deeper feature integration.
- [ ] Expand with **Larger Tamil Emotion Datasets** across wider demographics.
- [ ] Develop **Real-time Conversational Emotion Detection** capabilities.
- [ ] Deploy the models as a scalable **API service**.

---

### 👨‍💻 Author
**Vishal Hariharan**  
*AI Engineer | Multimodal AI | Conversational AI*
