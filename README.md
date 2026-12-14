# Mood-Based Music Recommendation System

A Python project that combines webcam-based facial emotion detection and text sentiment analysis to suggest music. It includes a Flask web interface and a command-line interface.

> **Project status:** The repository contains the Python application modules. The current `requirements.txt` is empty, and the Flask app references local `templates/` and `music/` assets. Add and verify those files before presenting the project as a ready-to-run public demo.

## What it does

### 1. Facial emotion mode
- Captures frames from a webcam using OpenCV.
- Uses DeepFace to identify the dominant facial emotion.
- Selects a random MP3 from a matching local emotion folder through Pygame.

### 2. Text sentiment mode
- Accepts text from the user.
- Uses TextBlob polarity to classify the input as positive, negative, or neutral.
- Maps the sentiment to a small, predefined song recommendation list.

### 3. Music controls
The Flask application exposes endpoints to play a selected song and stop, pause, or resume playback.

## Application structure

| File | Responsibility |
|---|---|
| `app.py` | Flask routes, webcam frame streaming, emotion and sentiment endpoints, music controls |
| `main.py` | Command-line menu for webcam emotion detection or text sentiment analysis |
| `face_emotion.py` | DeepFace emotion analysis for a supplied OpenCV frame |
| `sentiment_model.py` | TextBlob polarity-based sentiment classification |
| `sentiment_analysis.py` | Maps sentiment labels to predefined song suggestions |
| `music_recommender.py` | Local MP3 selection and Pygame playback controls |
| `test_sentiment.py` | Interactive manual check of sentiment classification and recommendations |

## Technology

- Python
- Flask
- DeepFace
- OpenCV
- TextBlob
- Pygame

## Local assets expected by the code

The current music player expects MP3 files in emotion-named folders under a `music/` directory. For example:

```text
music/
├── happy/
├── sad/
├── angry/
└── neutral/
```

Use music files that you have the rights to use. The repository's current Flask routes also render templates named `index.html`, `emotion.html`, and `sentiment.html`; those templates need to be present in a `templates/` directory for the corresponding pages to load.

## Setup notes

The repository's `requirements.txt` is currently empty. Before running the application, create and verify a dependency list for the Python version and operating system you use. The code imports Flask, DeepFace, OpenCV, TextBlob, and Pygame.

The webcam workflow requires a working camera. Audio playback requires a working audio output device and local MP3 files. DeepFace may require additional model downloads and system dependencies on first use.

## Important limitations

- Text sentiment is based on TextBlob polarity, not a trained custom sentiment model.
- The song lists for text sentiment are hard-coded examples.
- Webcam emotion predictions can be affected by lighting, camera quality, face angle, and model limitations. They should not be treated as reliable assessments of a person's actual emotional state.
- Music playback is local/offline; the code does not stream songs from a music service.
- The current repository contents should be completed and tested before claiming a hosted or fully reproducible deployment.

## Future improvements

- Add a non-empty, tested `requirements.txt` with pinned compatible versions.
- Include the required Flask templates and a documented sample music-folder layout.
- Add automated unit tests for sentiment classification and recommendation mapping.
- Handle unavailable cameras, missing audio devices, and missing music folders gracefully.
- Add screenshots or a short demo recording after the complete application has been tested.
