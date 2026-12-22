# Smart Navigation System for Visually Impaired People Using YOLOv8

<p align="center">
  <b>AI-Powered Obstacle Detection and Navigation Assistance System</b>
</p>

## 📌 About The Project

The **Smart Navigation System for Visually Impaired People** is an AI-based project designed to assist visually impaired individuals in identifying nearby obstacles and receiving navigation guidance.

The system uses YOLOv8 and OpenCV for object detection through a camera. It analyzes the detected objects and their positions using hybrid obstacle avoidance logic to suggest suitable navigation directions.

Voice-based alerts are used to communicate obstacle information and navigation instructions.

## 🎯 Project Objectives

- Develop a camera-based obstacle detection system.
- Detect surrounding objects using YOLOv8.
- Identify obstacles in different regions of the camera frame.
- Analyze obstacle positions and priority.
- Implement hybrid obstacle avoidance logic.
- Provide voice-based navigation assistance.

## ✨ Key Features

- Real-time object detection using YOLOv8.
- Camera integration using OpenCV.
- Object classification and recognition.
- Left, Center and Right obstacle analysis.
- Hybrid obstacle avoidance logic.
- Voice-based navigation alerts.
- Direction suggestions based on detected obstacles.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| YOLOv8 | Object detection |
| OpenCV | Image and video processing |
| NumPy | Numerical operations |
| PyYAML | YAML configuration |
| gTTS | Text-to-speech conversion |
| Playsound | Audio playback |

## ⚙️ System Workflow

1. Capture live video using a camera.
2. Process video frames using OpenCV.
3. Detect objects using YOLOv8.
4. Analyze detected obstacles and their positions.
5. Apply hybrid obstacle avoidance logic.
6. Generate navigation suggestions.
7. Provide voice-based alerts to the user.

## 📂 Project Structure

```text
Smart-Navigation-System-YOLOv8/
│
├── README.md
├── requirements.txt
├── .gitignore
│
├── cam.py
├── yolotesr.py
├── test_dataset.py
├── dataset.yaml
├── args.yaml
│
├── convert_mask_to_yolo.py
├── convert_mask_to_yolo2.py
│
├── model/
├── screenshots/
├── docs/
└── demo/
```

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/payalahire04/Smart-Navigation-System-YOLOv8.git
```

### 2. Navigate to Project Directory

```bash
cd Smart-Navigation-System-YOLOv8
```

### 3. Create Virtual Environment

```bash
python -m venv venv
```

Activate on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python cam.py
```

**Note:** The actual execution command and model configuration will be finalized after verifying the source code and model files.

## 📊 Object Detection

The system is designed to identify objects such as:

- Person
- Car
- Truck
- Bus
- Motorcycle
- Bicycle
- Train
- Traffic Light
- Traffic Sign

## 🔮 Future Enhancements

- GPS-based navigation assistance.
- Mobile application integration.
- Improved obstacle distance estimation.
- Wearable camera integration.
- Advanced navigation algorithms.
- Cloud-based data storage.

## 👩‍💻 Developer

**Payal Ahire**

BE Computer Engineering | 2026

GitHub: [Payal Ahire](https://github.com/payalahire04)

LinkedIn: [Connect with me](https://www.linkedin.com/in/payal-ahire-360178330)

## ⚠️ Disclaimer

This project is an educational prototype developed for learning and demonstration purposes. Its navigation suggestions are not guaranteed to be safe for real-world use. It is not a replacement for a white cane, guide dog, or other established mobility assistance.

## ⭐ Acknowledgement

Thanks to everyone who supported and guided us during the development of this project.

---

**If you find this project interesting, don't forget to give it a ⭐!**
