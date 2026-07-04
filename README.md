# Plank Posture AI Coach

Plank Posture AI Coach is a real-time posture coaching application that uses your webcam and computer vision to help you maintain proper plank form. It watches your body position frame by frame, detects common form mistakes, and gives spoken corrections through Gradium TTS so you can train without looking at the screen.

## What this project does

This project turns a simple plank workout into an interactive coaching experience.

- It captures video from your camera using OpenCV.
- It tracks your body landmarks with MediaPipe Pose.
- It analyzes posture in real time for issues such as:
  - hips sagging or rising too high
  - head lifting too much
  - head dropping too low
  - not being in a proper plank position
- It provides live visual feedback and spoken voice cues.
- It records a session summary so you can track progress over time.

## Why it was built

Many people perform planks without realizing when their posture drifts. This project was created to make posture training more intuitive by combining pose estimation, real-time analysis, and voice feedback in one lightweight desktop app.

## Features

- Real-time pose detection from a webcam
- Live posture analysis for common plank mistakes
- Visual overlays showing the ideal plank line and hip deviation
- Voice alerts with Gradium TTS
- Sensitivity presets for different training styles
- Session logging to JSON for review

## Demo

A short demo video is included in this repository’s media assets.

You can open the full demo here:

- [Download and view the demo video](assets/Video%20Project.mp4)

GitHub does not render MP4 files inline in README files, but the video is attached to the repository and will play when opened directly.

## How it works

1. The app opens your camera and reads video frames.
2. MediaPipe Pose detects body landmarks on each frame.
3. The analyzer checks the geometry of your posture against ideal plank alignment.
4. If a mistake persists for several frames, the app triggers a correction.
5. Voice feedback is played through Gradium TTS, with cooldowns to avoid spam.

## Camera setup

For best results, place the camera to your side at roughly torso height so your body appears horizontally aligned in the frame.

- A side-facing camera works best.
- A front-facing camera is usually less reliable for hip-angle analysis.
- If you use a laptop camera, placing it on a stand or beside the mat helps.

## Installation

### Prerequisites

- Python 3.10+
- A webcam
- A Gradium API key

### 1. Clone the repository

```bash
git clone https://github.com/Aravind5577/plank-posture.git
cd plank-posture
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Set your Gradium API key

```bash
export GRADIUM_API_KEY=your-key-here
```

### 5. Run the app

```bash
bash run.sh
```

## Controls

When the preview window is focused:

- q or Esc: quit
- d: toggle debug overlay
- p: pause or resume
- 1: low sensitivity
- 2: medium sensitivity
- 3: high sensitivity

## Project structure

- main.py – main application loop and UI overlay
- pose_detector.py – MediaPipe pose wrapper
- posture_analyzer.py – posture analysis logic
- voice_coach.py – voice alert system
- session_logger.py – session statistics and logging
- config.py – thresholds, presets, and voice messages
- run.sh – startup script for running the app

## License

This project is licensed under the MIT License. See the LICENSE file for details.

# AI-Plank-Coach
