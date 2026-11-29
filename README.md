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
