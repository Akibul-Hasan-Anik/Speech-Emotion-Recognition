# Speech Emotion Recognition

A speech emotion recognition system developed by using FastAPI, TensorFlow/Keras, CNN-LSTM, and a browser-based HTML, CSS, and JavaScript frontend.

## Overview

Speech Emotion Recognition is a machine learning based web application that detects human emotion from speech audio files. The system uses a trained CNN-LSTM deep learning model to classify emotions from uploaded audio. The backend is developed using FastAPI and Python. It processes audio files, extracts log-Mel spectrogram features, loads the trained CNN-LSTM model, and returns the predicted emotion with probability scores. The frontend provides a simple and interactive interface where users can upload or drag and drop an audio file and view the predicted emotion.

## Features

* Speech emotion recognition from audio files
* Audio upload support
* CNN-LSTM deep learning model
* Log-Mel spectrogram based feature extraction
* Top-k prediction probability output
* Long audio prediction support

## Emotion Classes

The model predicts the following speech emotion classes:

* Neutral
* Calm
* Happy
* Sad
* Angry
* Fearful

## Technologies Used

### Backend
* Python
* FastAPI
* TensorFlow
* Librosa
* NumPy
* SoundFile
* Pydantic
* Uvicorn

### Frontend
* HTML
* CSS
* JavaScript
* Fetch API

## Machine Learning Model

This project uses a trained CNN-LSTM model for speech emotion recognition.

The model takes audio input and converts it into log-Mel spectrogram features. These features are then passed into the CNN-LSTM model to predict the emotion of the speaker.

The backend uses the following files:

* `cnn_lstm.h5` — trained CNN-LSTM model
* `label_encoder_cnn_lstm.pkl` — label encoder for emotion classes

## Project Structure

```text
Speech-Emotion-Recognition-main/
│
├── Backend/
│   ├── main.py                         # FastAPI backend for audio emotion prediction
│   ├── cnn_lstm.h5                     # Trained CNN-LSTM model
│   ├── label_encoder_cnn_lstm.pkl      # Label encoder for predicted emotion classes
│   └── req.txt                         # Backend dependencies
│
├── Frontend/
│   ├── index.html                      # Main frontend page
│   ├── script.js                       # Frontend logic and API connection
│   └── style.css                       # Frontend design and styling
│
└── README.md                           # Project documentation
```

## Learning Purpose

This project was developed for learning and practice purposes. The main goal of this project is to understand how speech emotion recognition can be implemented using deep learning, audio signal processing, backend APIs, and a simple web interface.

Through this project, the following concepts were practiced:

* Audio file processing
* Log-Mel spectrogram feature extraction
* Deep learning model deployment
* CNN-LSTM based emotion classification
* FastAPI backend development
* File upload handling using API
* Frontend and backend integration
* JavaScript Fetch API
* Browser-based machine learning application interface

## Research Purpose

This project can be useful for real-time emotion-aware applications. Speech emotion recognition can support human-computer interaction, assistive technologies, conversational agents, healthcare monitoring, and intelligent user feedback systems.

## License

This project is open-source and available for learning, research, and educational purposes.
