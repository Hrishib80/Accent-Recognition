# AccentRecognition — Wav2Vec2-Based Accent Classifier

This project fine-tunes **facebook/wav2vec2-base** for English accent classification using **167K+ audio clips**. It supports **.mp3** and **.wav** inputs and provides a simple web interface built with **Flask**.

---

##  Overview

-  Predicts **11 English accents** from audio clips
-  Built using **Hugging Face Transformers** and **PyTorch**
-  Inference-ready: supports real-time MP3/WAV uploads
-  Web-based interface for quick testing

---

##  Demo

▶️ **Watch the demo:** demo/demo.mp4

##  Run Locally

### 1. Download the model

Download `model.safetensors` (see instructions below).

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Start the application

```bash
python app.py
```

### 4. Open the web interface

Visit:

```
http://localhost:8080
```

---

##  Model

- **Base Model:** `facebook/wav2vec2-base`
- **Framework:** Hugging Face Transformers + PyTorch
- **Task:** Multi-class English accent classification

### Supported Accents

- 🇺🇸 American
- 🇬🇧 British
- 🇦🇺 Australian
- 🇮🇳 South Asian
- 🇩🇪 German
- 🇵🇭 Filipino
- 🇭🇰 Hong Kong
- 🇳🇿 New Zealand
- 🇨🇦 Canadian
- 🏴 Scottish
- 🌍 Southern African

### Input

- `.wav`
- `.mp3` (automatically converted during inference)

All audio is resampled to **16 kHz** before being passed to the model.

---

##  Dataset

The model was trained on the **Mozilla Common Voice 20.0** corpus.

- **Language:** English
- **Dataset:** `cv-corpus-20.0-2024-12-06/en/`
- Only samples containing valid accent metadata were used.
- Audio files were standardized and resampled to **16 kHz** for compatibility with Wav2Vec2.

---

## Required Files

The following files must be present for inference:

```text
wav2vec2-accent-cls/
├── model.safetensors
├── config.json
└── preprocessor_config.json
```

---

##  Download `model.safetensors`

GitHub cannot host the model because of its file size.

Download **`model.safetensors`** from **Google Drive** and place it in:

```text
AccentRecognition/
└── wav2vec2-accent-cls/
    └── model.safetensors
```

---

##  Tech Stack

- Python
- PyTorch
- Hugging Face Transformers
- Flask
- Librosa
- SoundFile

---