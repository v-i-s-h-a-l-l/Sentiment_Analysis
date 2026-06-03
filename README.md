# TamilEmoCorpus: A Parallel Multimodal Speech-Text Emotion Corpus for Tamil

A parallel multimodal emotion corpus for Tamil comprising **978 speech utterances** and **3,346 text samples** across six emotion categories, designed for speech emotion recognition (SER) and text emotion classification research in low-resource Dravidian languages.

---

## Table of Contents

- [Overview](#overview)
- [Dataset Statistics](#dataset-statistics)
  - [Speech Corpus](#speech-corpus)
  - [Text Corpus](#text-corpus)
- [Emotion Categories](#emotion-categories)
- [Data Collection](#data-collection)
  - [Speech Recording Protocol](#speech-recording-protocol)
  - [Text Collection Sources](#text-collection-sources)
- [Annotation Methodology](#annotation-methodology)
- [Data Partitioning](#data-partitioning)
- [File Structure](#file-structure)
- [Usage](#usage)
- [Citation](#citation)
- [Authors](#authors)
- [License](#license)

---

## Overview

**TamilEmoCorpus** addresses the critical lack of publicly available emotion-annotated corpora for Tamil — one of the world's oldest classical languages with approximately **80 million speakers** worldwide and official language status in India, Sri Lanka, and Singapore.

Despite its large speaker base, Tamil remains significantly under-resourced for affective computing applications. Most SER research has focused on high-resource languages such as English (IEMOCAP, RAVDESS), German (EmoDB), and Mandarin Chinese. This corpus bridges that gap by providing a structured, annotated, and publicly accessible multimodal emotion dataset for Tamil.

### Key Features

- 🎤 **978 speech utterances** recorded at 16 kHz by 16 speakers (8 male, 8 female)
- 📝 **3,346 text samples** from literary, conversational, and chat/social media sources
- 🎭 **6 emotion categories**: Happy, Sad, Angry, Neutral, Fear, Surprise
- 🔬 **Speaker-independent evaluation splits** for rigorous benchmarking
- ✅ **Multi-annotator verified** with Fleiss' κ inter-annotator agreement
- 🌍 **Dialectal diversity** — speakers from varied Tamil-speaking regions

---

## Dataset Statistics

### Speech Corpus

| Property | Details |
|---|---|
| **Total Utterances** | 978 |
| **Sampling Rate** | 16,000 Hz |
| **Format** | 16-bit PCM WAV |
| **Recording Setup** | Indoor, close-talk microphone |
| **Total Duration** | ~65 minutes |
| **Avg. Utterance Length** | 3–4 seconds |
| **Number of Speakers** | 16 (8 male, 8 female) |
| **Speaker Age Range** | 16–28 years |

#### Speech Emotion Distribution

| Emotion | Samples |
|---|---|
| Angry | 189 |
| Sad | 185 |
| Neutral | 181 |
| Happy | 169 |
| Fear | 129 |
| Surprise | 125 |
| **Total** | **978** |

### Text Corpus

| Property | Details |
|---|---|
| **Total Sentences** | 3,346 |
| **Sources** | Literary text, speech conversation transcriptions, chat/social media |
| **Format** | Excel spreadsheet (`.xlsx`) |
| **Languages** | Tamil (includes code-switching instances) |
| **Avg. Samples per Class** | ~558 |

#### Text Emotion Distribution

| Emotion | Samples |
|---|---|
| Sad | 568 |
| Happy | 567 |
| Surprise | 563 |
| Neutral | 562 |
| Fear | 556 |
| Angry | 530 |
| **Total** | **3,346** |

> [!NOTE]
> The text corpus maintains a near-uniform distribution across all six emotion classes (~558 samples per class), whereas the speech corpus has a moderate imbalance with the smallest class (Surprise: 125) being approximately 66% of the largest class (Angry: 189).

---

## Emotion Categories

The corpus uses **six discrete emotion categories**, consistently applied across both speech and text modalities:

| Emotion | Description |
|---|---|
| 😠 **Angry** | Expressions of frustration, irritation, or rage |
| 😢 **Sad** | Expressions of sorrow, melancholy, or grief |
| 😐 **Neutral** | Emotionally flat, factual, or unaffected expressions |
| 😊 **Happy** | Expressions of joy, satisfaction, or excitement |
| 😨 **Fear** | Expressions of anxiety, dread, or apprehension |
| 😲 **Surprise** | Expressions of astonishment, shock, or unexpectedness |

---

## Data Collection

### Speech Recording Protocol

- **Speakers**: 16 voluntary Tamil native speakers (8 male, 8 female) from diverse dialectal backgrounds
- **Age Range**: 16–28 years, representative of conversational and social media interaction demographics
- **Recording Conditions**: Indoor, natural setting using close-talk microphones
- **Elicitation Method**: Speakers were provided with emotionally neutral Tamil sentences and instructed to express them under one of the six target emotional states
- **Naturalness**: No theatrical acting instructions were given — speakers conveyed emotions naturally, using their own regional phrasing, vocabulary, and colloquial speaking styles
- **Dialectal Diversity**: Sentences were not identical across speakers; participants used regionally varied phrasing reflecting dialectal and colloquial differences
- **Technical Specifications**: 16 kHz sampling rate, 16-bit PCM WAV format

> [!IMPORTANT]
> The speech corpus captures **naturalistic emotional expression** rather than studio-acted speech. This design choice ensures the corpus reflects real-world acoustic and prosodic variability including natural tonal variation, speaking-rate differences, and regional slang usage.

### Text Collection Sources

The text corpus draws from three complementary sources to ensure linguistic diversity:

1. **Literary Text** — Formal Tamil language from published literary works
2. **Speech Conversation Transcriptions** — Informal, natural conversational Tamil
3. **Chat/Social Media Text** — Digital communication including code-switching instances

This diverse sourcing strategy ensures the dataset covers formal, informal, and digital Tamil language use patterns.

---

## Annotation Methodology

Annotation followed a rigorous **two-stage protocol** to ensure label reliability:

### Stage 1: Independent Annotation

- **Annotators**: 3 trained native Tamil speakers with bachelor's-level education
- **Interface**: Purpose-built annotation interface
- **Protocol**: Each annotator independently verified the emotion label for every speech utterance and text sentence
- **Speech-specific**: Annotators listened to audio samples **without access to transcripts** to ensure labels reflected acoustic and prosodic cues rather than lexical content

### Stage 2: Disagreement Resolution

- **Method**: Majority voting (label agreed upon by ≥ 2 of 3 annotators)
- **Exclusion**: Samples with no majority agreement were excluded (< 3% of total collected items)

### Inter-Annotator Agreement (Fleiss' κ)

| Modality | Fleiss' κ | Interpretation |
|---|---|---|
| Text | 0.90 | Near-perfect agreement |
| Speech | 0.63 | Substantial agreement |

> [!NOTE]
> The moderate inter-annotator agreement for speech (κ = 0.63) compared to text (κ = 0.90) is expected — lexical emotion cues in text are more explicit and less ambiguous than acoustic/prosodic cues in naturalistic speech.

---

## Data Partitioning

### Speech Corpus Splits

| Split | Samples | Percentage |
|---|---|---|
| Training | 685 | 70% |
| Validation | 146 | 15% |
| Test | 147 | 15% |

- **Speaker-independent partitioning**: No speaker appears in more than one split
- **Stratified by emotion class**: Original class distribution preserved across splits

### Text Corpus Splits

| Split | Samples | Percentage |
|---|---|---|
| Training | 2,342 | 70% |
| Validation | 336 | 10% |
| Test | 668 | 20% |

- **Stratified random sampling**: Based on emotion labels to maintain near-uniform class distribution

> [!IMPORTANT]
> Speaker-independent splitting is critical for authentic evaluation — it ensures models learn to generalise based on emotion-related cues rather than speaker-dependent voice characteristics.

---

## File Structure

```
TamilCorpusDataset/
├── README.md
├── speech_dataset/
│   └── tamil_audio_dataset.zip      # 978 WAV files (16 kHz, 16-bit PCM)
└── text_dataset/
    └── TamilEmotionTextDataset.xlsx  # 3,346 labeled Tamil text samples
```

### Speech Dataset

The `tamil_audio_dataset.zip` file contains **978 WAV audio files** recorded at 16 kHz with 16-bit PCM encoding. Each utterance is 3–4 seconds in duration on average.

### Text Dataset

The `TamilEmotionTextDataset.xlsx` file contains **3,346 Tamil sentences** with associated emotion labels across the six categories. Sources include literary text, conversational transcriptions, and chat/social media content.

---

## Usage

### Loading the Text Dataset

```python
import pandas as pd

# Load the text emotion dataset
df = pd.read_excel("text_dataset/TamilEmotionTextDataset.xlsx")
print(f"Total samples: {len(df)}")
print(df.head())
```

### Loading the Speech Dataset

```python
import zipfile
import librosa

# Extract speech files
with zipfile.ZipFile("speech_dataset/tamil_audio_dataset.zip", "r") as z:
    z.extractall("speech_dataset/audio_files/")

# Load a sample audio file
audio, sr = librosa.load("speech_dataset/audio_files/<filename>.wav", sr=16000)
print(f"Sample rate: {sr}, Duration: {len(audio)/sr:.2f}s")
```

### Example: Quick Exploration

```python
import pandas as pd

df = pd.read_excel("text_dataset/TamilEmotionTextDataset.xlsx")

# View emotion distribution
print(df["Emotion"].value_counts())

# Sample entries per emotion
for emotion in df["Emotion"].unique():
    sample = df[df["Emotion"] == emotion].iloc[0]
    print(f"\n{emotion}: {sample['Text']}")
```

---

