# Multi-Object Detection and Tracking in Football Footage

This project implements a computer vision pipeline to detect and track multiple objects (players, referees, and ball) in football video footage. Each detected object is assigned a unique ID that remains consistent across frames.

The system is designed to handle real-world challenges such as occlusion, camera movement, and fast player motion.

---

<<<<<<< HEAD
## Features

### Core Features
✅ **Real-time Object Detection** - Detects players, referees, and ball using YOLO v5  
✅ **Persistent ID Tracking** - Maintains unique IDs across frames using ByteTrack  
✅ **Team Assignment** - Automatically assigns players to teams using K-means color clustering  
✅ **Ball Possession Tracking** - Identifies which player has the ball  
✅ **Camera Movement Compensation** - Uses optical flow to estimate and adjust for camera motion  
✅ **Perspective Transformation** - Converts pixel coordinates to world coordinates  
✅ **Speed & Distance Calculation** - Estimates player movement speed and distance covered  

### Advanced Features 
✨ **Trajectory Visualization** - Displays player movement trails with fade effect  
✨ **Possession Analytics** - Calculates team possession percentage in real-time  
✨ **Performance Metrics** - Computes MOTA, ID consistency, tracking accuracy  
✨ **Player Statistics** - Per-player analysis (distance covered, avg/max speed)  
✨ **Movement Heatmaps** - Visualizes high-activity zones on the field  
✨ **Configuration System** - YAML-based parameter tuning (no code changes needed)  
✨ **GPU Auto-Detection** - Automatically uses GPU if available for 8-10x speedup  
✨ **Advanced Analytics Report** - JSON export of all computed metrics  
✨ **Real-time Statistics Overlay** - Possession bar and metrics on video  
✨ **Parallel Processing** - Multi-threaded frame processing for efficiency  

---

## Installation & Setup
=======
## 1. Installation Steps
>>>>>>> a39f051d64b601c7bbad58271fa1854614586b42

### Prerequisites
- Python 3.8+
- pip
- (Optional) GPU with CUDA support

### Setup

```bash
# Clone repository
git clone <your-repo-link>
cd football_tracking

# Create virtual environment
python -m venv venv
venv\Scripts\activate   # Windows
# source venv/bin/activate   # macOS/Linux

# Install dependencies
pip install -r requirements.txt
````

---

## 2. Dependencies

Main libraries used:

* ultralytics / YOLOv5 → object detection
* OpenCV → video processing
* NumPy → numerical operations
* scikit-learn → K-means clustering (team assignment)
* supervision → tracking utilities

---

## 3. How to Run the Pipeline

### Step 1: Add Input Video

Place your video inside:

```
input_videos/
```

Example:

```
input_videos/match.mp4
```

---

### Step 2: Run the Pipeline

```bash
python main.py
```

---

### Step 3: Output

The processed video will be saved in:

```
output_videos/output_video.avi
```

This video includes:

* Bounding boxes for detected objects
* Unique ID for each player
* Ball tracking

---

## 4. Model and Tracker Choice

### Object Detection: YOLOv5

* Used for detecting players, referees, and ball
* Chosen because it provides a good balance between speed and accuracy
* Works well for real-time video processing

---

### Tracking: ByteTrack

* Used for assigning and maintaining object IDs
* Based on IoU matching between frames
* Handles occlusion better than simple trackers
* Does not require heavy appearance models (faster than DeepSORT)

---

## 5. Assumptions

* The video contains two teams with different jersey colors
* Only one ball is present in the scene
* Camera is mostly stable (pan/zoom allowed)
* Players are visible for most of the video
* Video quality is sufficient for detection

---

## 6. Limitations

* ID switches can occur during heavy occlusion
* Players leaving the frame get new IDs when they reappear
* Team assignment may fail if jersey colors are similar
* Performance decreases with motion blur or poor lighting
* Not optimized for real-time on CPU

---

## 7. Notes

* The system processes video frame-by-frame
* Detection and tracking are modular and can be improved independently
* Output is intended for visualization and analysis, not perfect accuracy

---

## 8. Reference

* YOLOv5 – Ultralytics
* ByteTrack – ECCV 2022

---
