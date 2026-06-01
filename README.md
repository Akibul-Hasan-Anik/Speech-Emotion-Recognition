# Speech Emotion Recognition

A speech emotion recognition system developed using FastAPI, TensorFlow/Keras, CNN-LSTM, and a browser-based HTML, CSS, and JavaScript frontend.

## Overview

Speech Emotion Recognition is a machine learning based web application that detects human emotion from speech audio files. The system uses a trained CNN-LSTM deep learning model to classify emotions from uploaded audio.

The backend is developed using FastAPI and Python. It processes audio files, extracts log-Mel spectrogram features, loads the trained CNN-LSTM model, and returns the predicted emotion with probability scores. The frontend provides a simple and interactive interface where users can upload or drag and drop an audio file and view the predicted emotion.

## Features

* Speech emotion recognition from audio files
* Audio upload support
* Drag and drop audio upload interface
* CNN-LSTM deep learning model
* Log-Mel spectrogram based feature extraction
* Top-k prediction probability output
* Long audio prediction support
* FastAPI backend
* HTML, CSS, and JavaScript frontend
* Browser-based user interface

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

## How to Run the Project

1. Clone the repository.
```bash
git clone <repository-link>
```
2. Open the project folder.
```bash
cd Speech-Emotion-Recognition-main
```
3. Open the backend folder.
```bash
cd Backend
```
4. Create a virtual environment.
```bash
python -m venv env
```
5. Activate the virtual environment.
For Windows:
```bash
env\Scripts\activate
```
For Linux or macOS:
```bash
source env/bin/activate
```
6. Install the required backend dependencies.
```bash
pip install -r req.txt
```
7. Run the FastAPI backend server.
```bash
python -m fastapi dev main.py
```
Or:
```bash
uvicorn main:app --reload
```
8. Open the backend API in your browser.
```text
http://127.0.0.1:8000
```
9. Open the FastAPI documentation.
```text
http://127.0.0.1:8000/docs
```
10. Open a new terminal and go to the frontend folder.
```bash
cd Frontend
```
11. Open the frontend file in your browser.
```text
index.html
```
You can also open the frontend using VS Code Live Server.

## API Endpoints

### Health Check

```text
GET /health
```

### Get Emotion Labels

```text
GET /labels
```

### Predict Emotion from Audio

```text
POST /predict
```

Request type:

```text
multipart/form-data
```

Field name:

```text
file
```

### Predict Emotion from Long Audio

```text
POST /predict-long
```

## Example API Response

```json
{
  "topk": [
    {
      "label": "happy",
      "prob": 0.87
    },
    {
      "label": "calm",
      "prob": 0.08
    },
    {
      "label": "neutral",
      "prob": 0.05
    }
  ]
}
```

## Frontend API Configuration

The frontend sends the uploaded audio file to the FastAPI backend using the following endpoint:

```javascript
fetch("http://127.0.0.1:8000/predict/", {
  method: "POST",
  body: formData,
});
```

Make sure the backend server is running before using the frontend.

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
