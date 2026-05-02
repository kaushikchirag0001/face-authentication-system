Face Authentication System

 Overview
This project detects and authenticates a real user using face recognition and liveness detection.

 Features
- Face Detection using Haar Cascade
- Face Recognition using LBPH
- Blink-based Liveness Detection
- Real vs Fake Classification

 Tech Stack
- Python
- OpenCV
- NumPy

How to Run
1. Install dependencies:
   pip install opencv-contrib-python numpy

2. Train model:
   python train.py

3. Run detection:
   python detect.py

Output
- Real Chirag → Authorized user
- Fake Chirag → Unauthorized / phone image

Note
Works best in good lighting conditions.
