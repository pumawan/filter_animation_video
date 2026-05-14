# 📌 Overview
This is a lightweight Python application that uses OpenCV and facial landmark detection to create fun, real-time webcam filters. The project demonstrates how to track facial features and overlay dynamic digital assets onto a live video stream.

# 🎮 Features
1. Eye Filter Overlay: Automatically detects the user's eyes and overlays custom graphics or filters precisely over them in real-time.
2. Mouth Triggered Animation: Tracks the movement of the user's lips; opening your mouth triggers a fun, responsive animation on screen.
3. Live Webcam Processing: Smooth, low-latency face tracking and rendering directly from your computer's built-in webcam.

# 🛠️ Tech Stack
1. Language: Python
2. Computer Vision: OpenCV (cv2)
3. Facial Landmarks: MediaPipe & Numpy

# 🚀 How It Works
> The application captures the live video feed from the webcam.
> It processes each frame to map specific facial landmark coordinates (eyes and mouth).
> The script calculates the distance between the upper and lower lips to detect when the mouth is open.
> Assets are mathematically scaled and rotated to match the user's face position.