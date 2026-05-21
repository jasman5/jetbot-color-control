# 🤖 JetBot Color-Controlled Robot

A real-time color-based robot control system built using Python, OpenCV, and NVIDIA JetBot on Jetson Nano. The robot detects colored objects through the CSI camera and performs movements based on the detected color commands. It also provides a live MJPEG video stream accessible from any browser on the same network.

---

## ✨ Features

- 🎨 Real-time color detection using HSV color space
- 🤖 Robot movement control using JetBot API
- 📹 Live MJPEG video streaming over network
- 🧠 Command memory retention system
- 🔴 Stop command using Red color
- 🔵 Anti-clockwise rotation using Blue color
- 🟢 Clockwise rotation using Green color
- 🟡 Forward movement using Yellow color
- 📦 CSI Camera support using GStreamer pipeline
- ⚡ Multi-threaded MJPEG server

---

## 🛠️ Technologies Used

- Python 3.x
- OpenCV (`cv2`)
- NumPy
- JetBot API
- Jetson Nano
- GStreamer
- HTTP Server

---

## 📁 Project Structure

```text
JetBot-Color-Control/
│
├── main.py              # Main robot control program
├── requirements.txt     # Python dependencies
├── assets/              # Images/videos
└── README.md
```

---

## 🚀 How It Works

The camera continuously captures frames and converts them into HSV color space.  
The program detects the dominant color object and maps it to a robot movement command.

### Color Commands

| Color | Action |
|---|---|
| 🔴 Red | Stop |
| 🔵 Blue | Rotate Anti-clockwise |
| 🟢 Green | Rotate Clockwise |
| 🟡 Yellow | Move Forward |

The robot remembers the last detected color command and continues executing it even after the object leaves the frame.

---

## ⚙️ Installation

```bash
# Clone repository
git clone https://github.com/jasman5/JetBot-Color-Control.git

# Open project folder
cd JetBot-Color-Control

# Install dependencies
pip install opencv-python numpy
```

---

## ▶️ Run the Project

```bash
python main.py
```

---

## 📡 Live Video Stream

Once the script starts running, open this in any browser connected to the same network:

```text
http://<jetbot_ip>:8080/
```

Example:

```text
http://192.168.1.5:8080/
```

---

## 📷 Detection Pipeline

```text
Camera Input
      ↓
HSV Conversion
      ↓
Gaussian Blur
      ↓
Color Masking
      ↓
Contour Detection
      ↓
Largest Color Selection
      ↓
Robot Movement Execution
      ↓
Live MJPEG Streaming
```

---

## 🔍 Key Functionalities

- Uses contour area thresholding for reliable color detection
- Supports CSI camera via GStreamer pipeline
- Uses multi-threading for smooth streaming and robot control
- Displays command status directly on video feed
- Automatic motor shutdown on exit

---

## 📌 Applications

- Autonomous Robotics
- Color-guided Navigation
- Educational Robotics Projects
- Jetson Nano AI Projects
- Real-time Embedded Vision Systems

## 🎥 Demo Video
https://github.com/user-attachments/assets/09b1d127-ef02-4a01-95c5-d6789dd925f2
https://github.com/user-attachments/assets/c268d6b2-546b-4445-b1b6-6303631bfe76



