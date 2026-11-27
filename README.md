# Driver Drowsiness Detection System

## 1. Project Overview

The **Driver Drowsiness Detection System** is a real-time driver monitoring application developed using Python, OpenCV, and Dlib. The system detects driver drowsiness by monitoring eye movements through facial landmark detection.

It uses the Eye Aspect Ratio (EAR) technique to identify whether the driver's eyes remain closed for a specified number of consecutive frames. When drowsiness is detected, an alert sound is played to warn the driver.

The main objective of this project is to help reduce accidents caused by driver fatigue and drowsiness.

## 2. Project Objectives

- To develop a real-time driver drowsiness detection system.
- To detect facial landmarks and monitor eye movements.
- To calculate the Eye Aspect Ratio (EAR) to identify eye closure.
- To detect drowsiness when the eyes remain closed for consecutive frames.
- To generate an audio alert when drowsiness is detected.
- To improve driver awareness and road safety.

## 3. Features

- **Real-Time Face Detection:** Detects the driver's face using Dlib's frontal face detector.
- **Facial Landmark Detection:** Identifies 68 facial landmarks to locate important facial features, including the eyes.
- **Eye Aspect Ratio Calculation:** Calculates EAR to monitor eye movements and detect eye closure.
- **Drowsiness Detection:** Identifies possible drowsiness when the EAR value falls below a predefined threshold for consecutive frames.
- **Audio Alert:** Plays a buzzer sound when drowsiness is detected.
- **Live Webcam Monitoring:** Uses a webcam to continuously monitor the driver's eyes.

## 4. System Architecture

The system follows a sequence of operations to detect driver drowsiness.

```mermaid
flowchart TD
    A[Start Application] --> B[Capture Video Using Webcam]
    B --> C[Resize Video Frame]
    C --> D[Detect Face Using Dlib]
    D --> E[Detect 68 Facial Landmarks]
    E --> F[Extract Eye Coordinates]
    F --> G[Calculate Eye Aspect Ratio EAR]
    G --> H{EAR Below Threshold?}
    H -- Yes --> I[Increment Frame Counter]
    H -- No --> J[Reset Frame Counter]
    I --> K{Counter Reaches Limit?}
    K -- Yes --> L[Play Audio Alert]
    K -- No --> B
    L --> B
    J --> B
```

## 5. Working Principle

The system uses the **Eye Aspect Ratio (EAR)** technique to detect whether the driver's eyes are open or closed.

### Step 1: Video Capture

The webcam captures live video frames using OpenCV.

### Step 2: Face Detection

Dlib's frontal face detector identifies the driver's face in each video frame.

### Step 3: Facial Landmark Detection

The 68-point facial landmark predictor identifies important facial regions, including the left and right eyes.

### Step 4: Eye Aspect Ratio Calculation

The system extracts six landmark points from each eye and calculates the Eye Aspect Ratio.

The EAR formula is:

\[
EAR = \frac{\|p_2-p_6\|+\|p_3-p_5\|}{2\|p_1-p_4\|}
\]

Where:

- \(p_1\) and \(p_4\) represent the horizontal eye endpoints.
- \(p_2, p_3, p_5, p_6\) represent the vertical eye landmark points.

When the eyes are open, the EAR value is generally higher. When the eyes close, the EAR value decreases.

### Step 5: Drowsiness Detection

The calculated EAR value is compared with a predefined threshold.

If the EAR value falls below the threshold, the frame counter is incremented. If this condition continues for the specified number of consecutive frames, the system identifies possible drowsiness.

### Step 6: Audio Alert

When drowsiness is detected, an alert message is displayed on the video frame and a buzzer sound is played to warn the driver.

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| OpenCV | Video capture and image processing |
| Dlib | Face detection and facial landmark detection |
| Imutils | Image processing utilities |
| SciPy | Distance calculation between facial landmarks |
| Playsound | Playing the audio alert |
| NumPy | Numerical operations used by the image-processing libraries |

## 7. Project Structure

```text
Driver-Drowsiness-Detection/
│
├── Drowsiness_Detection.py
├── buzzer.mp3
├── dlib-19.24.99-cp313-cp313-win_amd64.whl
│
└── models/
    └── shape_predictor_68_face_landmarks.dat
```

### File Description

- **Drowsiness_Detection.py:** Main Python application containing the driver drowsiness detection logic.
- **buzzer.mp3:** Audio file played when drowsiness is detected.
- **dlib-19.24.99-cp313-cp313-win_amd64.whl:** Dlib installation package included with the project.
- **shape_predictor_68_face_landmarks.dat:** Pre-trained facial landmark predictor used to detect 68 facial landmark points.

## 8. Important Parameters

The system uses the following parameters for drowsiness detection:

| Parameter | Value | Description |
|---|---:|---|
| EAR Threshold | 0.25 | Threshold used to identify eye closure |
| Frame Check | 20 | Number of consecutive frames used to confirm possible drowsiness |
| Video Frame Width | 450 pixels | Width used when resizing the captured video frame |

These parameters determine how the system identifies prolonged eye closure.

## 9. Installation and Execution

### Prerequisites

- Python 3.13 (for the included Dlib wheel)
- Webcam
- Git
- Required Python libraries

### Step 1: Clone the Repository

```bash
git clone https://github.com/Layasree-ammulu/Driver-Drowsiness-Detection.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Driver-Drowsiness-Detection
```

### Step 3: Install Dlib

The repository includes a Dlib wheel for Windows 64-bit and Python 3.13.

```bash
pip install dlib-19.24.99-cp313-cp313-win_amd64.whl
```

### Step 4: Install Required Libraries

```bash
pip install opencv-python imutils scipy playsound
```

### Step 5: Run the Application

```bash
python Drowsiness_Detection.py
```

The webcam will start capturing video frames and monitoring the driver's eyes.

Press **Q** to exit the application.

## 10. Testing

The system can be tested under different eye conditions:

- **Eyes Open:** The system continuously monitors the driver's eyes without triggering an alert.
- **Eyes Closed Briefly:** The system checks the EAR value and monitors the number of consecutive frames.
- **Eyes Closed for Multiple Frames:** When the eye closure continues for the specified number of frames, the system triggers an audio alert.

## 11. Advantages

- Provides real-time monitoring of driver eye movements.
- Uses facial landmark detection for eye monitoring.
- Generates an audio alert when possible drowsiness is detected.
- Uses a webcam for video input.
- Demonstrates the practical application of computer vision and image processing.

## 12. Limitations

- Requires a working webcam.
- Detection accuracy may be affected by lighting conditions and camera positioning.
- Facial obstructions, such as sunglasses, may affect landmark detection.
- The system monitors eye closure and does not directly measure the driver's actual fatigue level.
- The included Dlib wheel is specific to Windows 64-bit and Python 3.13.

## 13. Future Enhancements

- Improve detection under different lighting conditions.
- Include yawning detection to identify additional signs of drowsiness.
- Integrate head-position monitoring.
- Improve the alert mechanism.
- Develop a more comprehensive driver monitoring system.

## 14. Conclusion

The Driver Drowsiness Detection System demonstrates how computer vision and facial landmark detection can be used to monitor driver eye movements in real time.

By calculating the Eye Aspect Ratio and identifying prolonged eye closure, the system detects possible drowsiness and generates an audio alert. This project provides practical experience in Python programming, OpenCV, Dlib, image processing, and real-time computer vision applications.

## 15. Author

**Developed by:** Peddanolla Layasree

**Project:** Driver Drowsiness Detection System

**GitHub Repository:** [Driver-Drowsiness-Detection](https://github.com/Layasree-ammulu/Driver-Drowsiness-Detection)
