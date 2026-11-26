# 🎙️ Emotion Detection System from Voice Analysis

## Introduction

This project is an **Emotion Detection System from Voice Analysis** developed using **Machine Learning and Audio Processing techniques**.

The main objective of this project is to identify human emotions by analyzing voice recordings. The system extracts important audio features from speech signals and uses a Machine Learning model to classify the emotions.

Human speech contains different characteristics such as pitch, frequency, tone, and intensity that can help identify emotional states.

This project uses the **RAVDESS (Ryerson Audio-Visual Database of Emotional Speech and Song)** dataset to train the model and predict different emotions from voice recordings.

The system can identify eight different emotional states:

- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprised

The project also provides a live voice recording feature to analyze speech and predict emotions.

---

## Methods

### 1. Dataset Collection

The project uses the **RAVDESS dataset**, which contains emotional speech and song recordings from 24 professional actors.

The dataset includes eight emotional categories:

- Neutral
- Calm
- Happy
- Sad
- Angry
- Fearful
- Disgust
- Surprised

These audio recordings are used to train and evaluate the Machine Learning model.

### 2. Audio Preprocessing

Audio preprocessing is performed to prepare voice recordings for feature extraction.

The preprocessing steps include:

- Loading audio files
- Trimming unnecessary silence
- Normalizing audio signals
- Converting audio into the required format
- Preparing audio data for feature extraction

This helps improve the quality and consistency of audio data.

### 3. Feature Extraction

Feature extraction is one of the important steps in voice emotion detection.

The project uses Librosa to extract the following audio features:

**MFCC (Mel-Frequency Cepstral Coefficients)**

MFCC captures important spectral characteristics of speech and helps identify differences in voice patterns.

**Chroma Features**

Chroma features represent pitch-related and harmonic information in audio signals.

**Mel Spectrogram**

Mel Spectrogram represents the frequency content of audio based on the human auditory perception scale.

These features help the model understand different characteristics of human speech.

### 4. Model Training

The project uses a **Support Vector Machine (SVM)** classifier for emotion classification.

The extracted audio features are used as input to train the Machine Learning model.

The dataset is divided into:

- 80% Training Data
- 20% Testing Data

Feature scaling is applied before model training to standardize the extracted features.

The trained model learns patterns from different emotional voice recordings and uses them to classify new audio inputs.

### 5. Model Evaluation

After training, the model is evaluated using the testing dataset.

The evaluation process includes:

- Accuracy
- Classification Report
- Confusion Matrix
- Emotion Classification Performance

These evaluation techniques help understand how effectively the model identifies different emotional states.

### 6. Live Voice Recording

The project also includes a live voice recording system.

Users can record their voice through a microphone and analyze the recording.

The system processes the recorded audio, extracts the required features, and passes them to the trained SVM model for emotion prediction.

---

## Output

The system accepts voice recordings as input and predicts the emotional state of the speaker.

### Prediction Workflow

```text
Voice Recording
       ↓
Audio Preprocessing
       ↓
Feature Extraction
       ↓
MFCC + Chroma + Mel Spectrogram
       ↓
Feature Scaling
       ↓
SVM Classification Model
       ↓
Emotion Prediction
       ↓
Emotion Probability
```

### Supported Emotion Predictions

The model classifies voice recordings into eight emotional categories:

1. Neutral
2. Calm
3. Happy
4. Sad
5. Angry
6. Fearful
7. Disgust
8. Surprised

### Visualization Output

The project generates visualizations to understand audio characteristics and prediction results.

**Audio Waveform**

![Audio Waveform](Audio_Waveform.png)

**Emotion Probability**

![Emotion Probability](emotion_probability.png)

### Application Output

The system displays the predicted emotion and corresponding probability scores through its interactive interface.

---

## Conclusion

This project demonstrates how **Machine Learning and Audio Processing techniques** can be used to recognize human emotions through voice analysis.

By using Librosa for audio feature extraction and an SVM classifier for emotion prediction, the system identifies different emotional patterns from voice recordings.

The project covers the complete Machine Learning workflow, including dataset collection, audio preprocessing, feature extraction, model training, evaluation, and live emotion prediction.

The system can be further improved by:

- Using larger and more diverse voice datasets
- Exploring advanced Deep Learning models such as CNN and LSTM
- Improving emotion classification performance
- Enhancing noise reduction techniques
- Supporting multiple languages
- Developing a real-time emotion detection application

Overall, this project provides a practical implementation of **Machine Learning for Speech Emotion Recognition**.

---

## Technologies Used

- Python
- Librosa
- Scikit-learn
- NumPy
- Matplotlib
- Pydub
- Joblib
- IPython
- Google Colab
- Support Vector Machine (SVM)

---

## Dataset

**RAVDESS – Ryerson Audio-Visual Database of Emotional Speech and Song**

Dataset includes emotional speech and song recordings from 24 professional actors.

---

## Author

**Viamrsh P.S.**
