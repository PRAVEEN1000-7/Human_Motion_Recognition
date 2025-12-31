# 🧍 Human Motion Recognition System

A comprehensive solution for **real-time human motion detection and recognition** leveraging **OpenCV**, **MediaPipe**, and deep learning architectures. The system seamlessly integrates with **Unity** for 3D character visualization and animation.

---

## 🎬 Demo

https://github.com/user-attachments/assets/7b6b3cde-1782-4f79-a3d2-e05cfd3dd773

---

## 🔥 Key Features

- 🎥 Real-time human body tracking via webcam or video input
- 🧠 Action classification powered by CNN + LSTM neural networks
- 🧍‍♂️ 3D avatar mapping and animation in Unity
- 🧾 Motion data export in `.txt` or `.csv` formats for downstream applications
- 🧩 Modular pipeline supporting data collection, model training, inference, and visualization

---

## 📁 Project Structure

```
Human_Motion_Recognition/
├── dataset/                    # Training and testing datasets
├── models/                     # Trained model weights
├── scripts/                    # Core Python modules
│   ├── capture_points.py       # Pose landmark extraction
│   ├── recognize_action.py     # Action inference script
│   └── preprocess_data.py      # Data preprocessing utilities
├── unity_integration/          # Unity project files and scripts
│   └── AnimateFromText.cs      # Character animation controller
├── outputs/                    # Generated results and logs
├── sample_videos/              # Demo video files
└── README.md                   # Documentation
```

---

## 🛠️ Technology Stack

| Technology              | Description                                      |
|-------------------------|--------------------------------------------------|
| Python                  | Core backend for motion processing pipeline      |
| OpenCV                  | Video acquisition and image manipulation         |
| MediaPipe               | Real-time skeletal pose estimation               |
| TensorFlow/Keras/PyTorch| Deep learning framework for action classification|
| Unity                   | 3D rendering and character animation engine      |
| C#                      | Unity scripting for bone manipulation            |

---

## 🧠 System Architecture

### Phase 1: Pose Extraction
- Leverage **MediaPipe** to extract 33 skeletal landmarks per frame
- Aggregate temporal coordinate data to capture motion dynamics

### Phase 2: Action Classification
- Process pose sequences (x, y, z coordinates) through a **CNN + LSTM** architecture
- Output predicted action labels (e.g., walking, waving, jumping)

### Phase 3: Data Export
- Serialize motion sequences to `.txt` format
- Unity scripts parse exported data and map coordinates to character bones

### Phase 4: 3D Visualization
- Drive rigged character animations using motion data
- Support for frame-by-frame playback and analysis

---

## 🔧 Installation Guide

### 1. Clone the Repository
```bash
git clone https://github.com/PRAVEEN1000-7/Human_Motion_Recognition.git
cd Human_Motion_Recognition
```

### 2. Set Up Virtual Environment
```bash
python -m venv venv
```
**Activation:**
- Windows: `venv\Scripts\activate`
- Linux/Mac: `source venv/bin/activate`

### 3. Install Required Packages
```bash
pip install -r requirements.txt
```

### 4. Execute Motion Capture
```bash
python scripts/capture_points.py
```

### 5. Run Action Recognition (Optional)
```bash
python scripts/recognize_action.py
```

---

## 🕹️ Unity Integration

### Configuration Steps:
1. Import the `unity_integration` folder into your Unity project
2. Place your exported `.txt` motion file in the `Resources` directory
3. Attach `AnimateFromText.cs` script to your target character GameObject
4. Configure the bone mapping parameters (e.g., `Head`, `LeftArm`, `RightArm`)
5. Enter Play mode to visualize the motion animation

---

## 🧪 Custom Model Training

To train a custom action recognition model:

1. Capture and export motion sequences from video sources
2. Execute `scripts/preprocess_data.py` for data preparation
3. Construct a CNN + LSTM network architecture
4. Train the model using TensorFlow or PyTorch
5. Export trained weights to the `models/` directory
