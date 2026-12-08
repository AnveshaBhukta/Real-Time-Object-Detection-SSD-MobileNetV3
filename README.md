# Real-Time Object Detection using SSD MobileNet V3

## 📌 Project Overview

This project implements a real-time object detection system using the **SSD Lite MobileNet V3 Large** architecture with PyTorch and Torchvision.

The system uses a webcam to capture live video frames, processes them through a pretrained deep learning model, and identifies objects by displaying bounding boxes and detection results.

The project demonstrates the application of deep learning and computer vision for real-time object detection.

## ✨ Key Features

- Real-time object detection using a webcam.
- SSD Lite MobileNet V3 Large architecture.
- Pretrained object detection model using Torchvision.
- Image and video frame processing using OpenCV.
- Bounding box visualization for detected objects.
- Confidence-based detection filtering.
- Frame skipping for efficient processing.

## 🧠 Model Architecture

**SSD Lite MobileNet V3 Large**

The project uses Single Shot Detector (SSD) with MobileNet V3 as its backbone.

- **SSD:** Performs object localization and classification in a single forward pass.
- **MobileNet V3:** Provides an efficient and lightweight feature extraction architecture.
- **PyTorch & Torchvision:** Used for model loading and inference.

The model uses pretrained weights provided by Torchvision.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| PyTorch | Deep learning framework |
| Torchvision | Pretrained object detection model |
| OpenCV | Webcam access and image processing |
| NumPy | Numerical operations |
| Pillow | Image processing |
| Jupyter Notebook | Development and experimentation |

## 📂 Project Structure

```text
Real-Time-Object-Detection-SSD-MobileNetV3/
│
├── Obj4.ipynb
├── requirements.txt
├── README.md
├── .gitignore
│
└── results/
    └── detection_outputs
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/AnveshaBhukta/Real-Time-Object-Detection-SSD-MobileNetV3.git
```

### 2. Navigate to the project directory

```bash
cd Real-Time-Object-Detection-SSD-MobileNetV3
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

### 4. Activate the environment

**For macOS/Linux:**

```bash
source .venv/bin/activate
```

**For Windows:**

```bash
.venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Obj4.ipynb` and execute the notebook cells.

Allow webcam access when prompted.

## 🚀 Working Process

1. Initialize the pretrained SSD Lite MobileNet V3 model.
2. Access the webcam using OpenCV.
3. Capture video frames.
4. Preprocess frames for model inference.
5. Perform object detection.
6. Filter detections based on confidence scores.
7. Display detected objects with bounding boxes.

## 📸 Results

The system performs object detection on live webcam frames and displays the detected objects with their corresponding bounding boxes.

*Screenshots of actual detection outputs will be added here.*

## 🔮 Future Enhancements

- Improve detection performance in different lighting conditions.
- Add object tracking across video frames.
- Evaluate model performance using standard object detection metrics.
- Optimize inference speed.
- Develop a user-friendly graphical interface.

## 👩‍💻 Author

**Anvesha Bhukta**

GitHub: [AnveshaBhukta](https://github.com/AnveshaBhukta)

---

⭐ If you find this project interesting, consider giving the repository a star!
