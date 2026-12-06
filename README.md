# AirGuitar

<i>A guitar that you can play in the air.</i>

AirGuitar uses a live video feed and machine learning to track hand landmarks and fingertip positions to classify guitar chords and trigger chord playback through the collected training data in `chords.csv`.

## Features

* **Real-Time Hand & Fingertip Tracking:** Uses MediaPipe `HandLandmarker` and OpenCV to detect hand landmarks from a live video feed.
* **Chord Classification & Playback:** Classifies simple chords like A, C, E, F, and G through a sckit-learn classifier model trained on finger locations of each chord.

## Project Structure

```text
.
├── chords.csv              # Training dataset (f1x..f4y, chord)
├── chords/                 # Chord audio files (G.m4a, F.m4a, C.m4a, A.m4a, E.m4a)
├── hand_landmarker.task    # MediaPipe HandLandmarker model asset
└── main.py                 # Video feed & classifier script
```

## Installation 

### Requirements

Before installing AirGuitar, make sure you have:

- Python 3.10 or newer
- A working webcam
- Git (optional, for cloning the repository)
- An internet connection for installing dependencies

### 1. Download the Project

Clone the repository using Git:

```bash
git clone https://github.com/TopMyster/AirGuitar.git
cd AirGuitar
```

Alternatively, download the repository as a ZIP file and extract it.

### 2. Create a Virtual Environment

It is recommended to use a virtual environment to keep project dependencies separate.

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows:**

```bash
py -m venv .venv
.venv\Scripts\activate
```

### 3. Install Dependencies

Install the required Python packages:

```bash
pip install opencv-python mediapipe scikit-learn numpy pandas playsound3
```

All required files must be present for AirGuitar to work correctly.

### 4. Run AirGuitar

Start the application by running:

```bash
python main.py
```

If you're on macOS, you may need to grant camera access to your terminal or IDE.
