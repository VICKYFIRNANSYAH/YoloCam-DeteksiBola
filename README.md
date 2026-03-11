# 🎯 Ball Detection using YOLO and OpenCV

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![OpenCV](https://img.shields.io/badge/OpenCV-Computer%20Vision-green)
![YOLO](https://img.shields.io/badge/YOLO-Ultralytics-red)
![License](https://img.shields.io/github/license/YOUR_USERNAME/YOUR_REPOSITORY)
![Stars](https://img.shields.io/github/stars/YOUR_USERNAME/YOUR_REPOSITORY)
![Issues](https://img.shields.io/github/issues/YOUR_USERNAME/YOUR_REPOSITORY)
![Last Commit](https://img.shields.io/github/last-commit/YOUR_USERNAME/YOUR_REPOSITORY)

A real-time **ball detection system** using a custom-trained **YOLO model** and **OpenCV**.

The program captures video from a camera and detects objects (e.g., colored balls) while displaying **bounding boxes, confidence scores, and object center coordinates**.

This project is designed for **computer vision experiments, robotics navigation, and object detection research**.

---

## 📸 Demo

The system performs:

- Real-time object detection
- Bounding box visualization
- Confidence score display
- Center point calculation of detected objects

Example output on camera stream:

```
Label | Confidence | (Center_X, Center_Y)
```

---

## ⚙️ Features

- Real-time detection using **YOLO**
- Camera-based live detection
- Displays detection information including:
  - Object label
  - Detection confidence
  - Center coordinate of detected object
- Lightweight and easy to integrate into **robotics or computer vision systems**

---

## 🧠 Technologies Used

This project is built using:

- **Python**
- **OpenCV**
- **YOLO (Ultralytics)**
- **Computer Vision**

### Libraries

```
opencv-python
ultralytics
```

---

## 🚀 How It Works

1. The program opens the system camera using **OpenCV**.
2. Each frame is processed using a **YOLO object detection model**.
3. YOLO detects objects and returns bounding boxes.
4. The program calculates the **center point of each detected object**.
5. Detection results are displayed in real-time.

Center coordinate calculation:

```
cx = (x1 + x2) // 2
cy = (y1 + y2) // 2
```

---

## ▶️ Running the Program

Run the program using:

```
python main.py
```

Press **Q** to exit the detection window.

---

## 🛠 Configuration

Make sure to update the YOLO model path inside the script:

```python
MODEL_PATH = "path/to/your/model/best.pt"
```

Example:

```python
MODEL_PATH = "model/best.pt"
```

---

## 📌 Use Cases

This project can be used for:

- Object detection experiments
- Robotics vision systems
- Autonomous navigation research
- Smart camera applications
- AI and computer vision learning projects

---

## 👨‍💻 Author

**Muhammad Vicky Firnansyah**

Areas of interest:

- Artificial Intelligence  
- Machine Learning  
- Computer Vision  
- Robotics  
- Full Stack Development

---

## 📄 License

This project is released under the **MIT License**.
