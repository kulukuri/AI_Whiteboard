# AI Whiteboard - Hand Gesture Controlled Drawing Application

Welcome to the AI Whiteboard project! This application allows you to draw on a digital canvas using hand gestures detected via your webcam.

## Features

- Hand gesture recognition using MediaPipe and OpenCV.
- Brush size control via specific finger combinations:
  - Index finger only: Medium brush
  - Index + Thumb: Thick brush
  - Index + Little finger: Thin brush
- Selection mode using Index + Middle fingers to choose colors and eraser.
- Clear the canvas by showing all five fingers.
- Save your drawing as a PNG image by pressing the 's' key.

Follow the on-screen gestures guide to select colors, change brush size, erase, and clear the whiteboard.

Press 'ctrl+s' to save your current drawing as an image file in your working directory.

## Installation

1. Clone this repository:
git clone https://github.com/kulukuri/AI_Whiteboard.git
2. Navigate to the project directory:
cd AI_Whiteboard
3. Create and activate a virtual environment (optional but recommended):
python -m venv venv
venv\Scripts\activate
4. Install dependencies:
pip install opencv-python mediapipe numpy
5. Run the main application:
python VirtualPainter.py