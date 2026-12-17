# Smart Classroom AI System

An AI-powered smart classroom platform that integrates **Computer Vision, Face Recognition, Real-Time Attendance Management, Classroom Monitoring, and IoT Automation** to create an intelligent and automated learning environment.

The system combines a Raspberry Pi camera, GPU-accelerated AI models, a FastAPI backend, a React dashboard, and ESP32-based hardware control to automate classroom operations.

---

## Overview

The Smart Classroom AI System is designed to simplify classroom management through artificial intelligence and IoT integration.

It uses real-time camera streams to detect people, recognize registered students, track classroom activity, and automate attendance recording. Faculty members can manage classroom sessions, monitor attendance, view analytics, and control connected devices through a centralized dashboard.

The platform also integrates smart lighting and fan automation using ESP32, enabling automatic device control based on classroom occupancy.

## Key Features

### 1. AI-Based Attendance Management
- Real-time face detection and recognition.
- Automated student identification.
- Student registration with facial enrollment.
- Automatic attendance recording.
- Present, Late, and Absent classification.
- Duplicate attendance prevention.
- Faculty attendance override.
- Attendance history and session-wise reports.

### 2. Intelligent Classroom Monitoring
- Live Raspberry Pi camera streaming.
- YOLOv8-based person detection.
- Multi-person tracking using Deep SORT.
- Face recognition using InsightFace.
- Real-time camera feed with detection overlays.
- Classroom occupancy monitoring.
- Live monitoring through the dashboard.

### 3. Classroom Session Management
- Start and stop classroom sessions.
- Configurable session duration.
- Configurable attendance time window.
- Automatic attendance classification.
- Session-wise attendance records.
- Automatic absent-student identification at session completion.
- Session history and analytics.

**Attendance Classification:**

| Condition | Attendance Status |
|---|---|
| Recognized within the attendance window | Present |
| Recognized after the attendance window | Late |
| Not recognized during the session | Absent |

### 4. IoT-Based Classroom Automation
- ESP32-based hardware communication.
- Smart light control.
- Smart fan control.
- Automatic and manual operating modes.
- Automatic device activation when people are detected.
- Automatic switch-off after classroom inactivity.
- Device status monitoring.

### 5. Real-Time Analytics Dashboard
- Total registered students.
- Present and absent student statistics.
- Classroom occupancy information.
- Active session information.
- Camera and server connectivity status.
- Recent classroom activities.
- Attendance visualizations.
- Real-time updates through WebSockets.

### 6. Student Management
- Register new students.
- Enroll student facial data.
- Store student information.
- Update student profiles.
- Delete student records.
- Retrieve registered student information.

---

## System Architecture

The system follows a modular architecture in which hardware devices, AI processing, backend services, databases, and the frontend dashboard communicate with each other.

```text
                 CLASSROOM ENVIRONMENT
                          |
                          v
                Raspberry Pi Camera
                          |
                          v
                 Camera Stream Server
                    (Flask / MJPEG)
                          |
                          v
                  FastAPI Backend
                          |
             +------------+------------+
             |                         |
             v                         v
       YOLOv8 Detection          Camera Processing
             |                         |
             v                         v
        Deep SORT                 InsightFace
        Tracking                 Recognition
             |                         |
             +------------+------------+
                          |
                          v
                  Attendance Manager
                          |
             +------------+------------+
             |            |            |
             v            v            v
          SQLite       MongoDB      Session
          Database     Database     Manager
             |            |            |
             +------------+------------+
                          |
              +-----------+-----------+
              |                       |
              v                       v
        FastAPI REST API          WebSockets
              |                       |
              +-----------+-----------+
                          |
                          v
                  React Dashboard
                          |
              +-----------+-----------+
              |                       |
              v                       v
        Live Analytics           IoT Controller
                                      |
                                      v
                                    ESP32
                                      |
                              +-------+-------+
                              |               |
                              v               v
                            Lights           Fans
```

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python, JavaScript |
| Backend Framework | FastAPI |
| Frontend Framework | React.js |
| Frontend Build Tool | Vite |
| Object Detection | YOLOv8 |
| Face Recognition | InsightFace |
| Object Tracking | Deep SORT |
| Computer Vision | OpenCV, NumPy |
| Deep Learning | PyTorch |
| GPU Acceleration | NVIDIA CUDA, ONNX Runtime GPU |
| API Communication | REST API |
| Real-Time Communication | WebSockets |
| Relational Database | SQLite |
| NoSQL Database | MongoDB |
| Database ORM | SQLAlchemy |
| Frontend Charts | Recharts |
| HTTP Client | Axios |
| Hardware | Raspberry Pi, ESP32 |
| IoT Communication | HTTP |

---

## AI Models and Processing

### YOLOv8

YOLOv8 is used for real-time object detection and person detection.

**Responsibilities:**
- Detect people in classroom camera frames.
- Identify bounding boxes.
- Provide detection results for tracking.
- Support classroom occupancy monitoring.

### InsightFace

InsightFace provides the facial recognition functionality.

**Responsibilities:**
- Face detection.
- Facial embedding generation.
- Face recognition.
- Student identification against registered facial data.

### Deep SORT

Deep SORT provides multi-object tracking.

**Responsibilities:**
- Track detected individuals across frames.
- Maintain tracking identities.
- Support continuous classroom monitoring.

### GPU Acceleration

The detection pipeline uses NVIDIA GPU acceleration to improve processing performance.

Technologies:
- PyTorch with CUDA.
- ONNX Runtime GPU.
- Ultralytics YOLOv8.

**Note:** The current detection implementation initializes YOLO on CUDA. A compatible NVIDIA GPU and CUDA environment are therefore required for the existing GPU-based configuration.

---

## Database Architecture

The application uses SQLite and MongoDB for different data-management requirements.

### SQLite

SQLite is used by the existing attendance database module.

Stores:
- Student attendance records.
- Student names.
- Batch information.
- Roll numbers.
- Attendance dates and timestamps.
- Attendance status.

### MongoDB

MongoDB provides additional persistence for the extended classroom management system.

Collections include:
- `students` – Student profiles and registration information.
- `sessions` – Classroom session information.
- `attendance` – Session-wise attendance records.
- `iot_logs` – IoT activity logs.

MongoDB is optional during initial backend startup because the application has a connection fallback. However, MongoDB is needed for the extended MongoDB-backed student and session persistence features.

---

## Project Structure

```text
ai-powered-smart-classroom/
│
├── backend/
│   ├── database/
│   │   ├── database.py
│   │   └── mongo_client.py
│   │
│   ├── registered_faces/
│   │
│   ├── async_detection.py
│   ├── attendance_manager.py
│   ├── automation_manager.py
│   ├── camera.py
│   ├── config.py
│   ├── detection_manager.py
│   ├── event_manager.py
│   ├── face_manager.py
│   ├── main.py
│   ├── session_manager.py
│   ├── shared_state.py
│   ├── websocket_manager.py
│   ├── yolov8n.pt
│   ├── requirements-lock.txt
│   └── attendance.csv
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── routes/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   └── main.jsx
│   │
│   ├── package.json
│   ├── package-lock.json
│   └── vite.config.js
│
├── ESP and light.jpeg
├── Rasp Pi cam.jpg
├── Raspberry Pi.jpg
├── Smart Attendance System.mp4
├── .gitignore
└── README.md
```

---

## Hardware Requirements

The system integrates the following hardware components:

| Hardware | Purpose |
|---|---|
| Raspberry Pi | Camera streaming and hardware interface |
| Raspberry Pi Camera | Classroom video capture |
| ESP32 | IoT device communication |
| Smart Lights | Automated lighting |
| Smart Fans | Automated fan control |
| NVIDIA GPU | AI model acceleration |
| Computer / Laptop | Backend and frontend execution |

### Hardware Communication

**Raspberry Pi Camera**

The Raspberry Pi streams classroom video to the backend through an MJPEG camera stream.

**ESP32**

The ESP32 receives HTTP commands from the backend to control classroom devices.

Expected device endpoints:

```text
/light/on
/light/off
/fan/on
/fan/off
```

The ESP32 firmware must implement these endpoints.

---

## Installation and Setup

### Prerequisites

Install the following software:

- Python 3.10 or compatible environment.
- Node.js and npm.
- MongoDB (recommended for extended features).
- NVIDIA GPU with compatible CUDA dependencies.
- Git.
- Raspberry Pi camera streaming service.
- ESP32 firmware for IoT functionality.

### 1. Clone the Repository

```bash
git clone https://github.com/rohanbangar2509/ai-powered-smart-classroom.git

cd ai-powered-smart-classroom
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```powershell
venv\Scripts\activate
```

**Linux / WSL:**

```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements-lock.txt
```

**GPU Configuration:** The dependency lock file specifies CUDA-enabled PyTorch packages. Ensure that your NVIDIA driver and CUDA runtime configuration are compatible with the installed dependencies.

### 3. Environment Configuration

Create a `.env` file inside the `backend/` directory.

```env
# Raspberry Pi Camera
PI_STREAM_URL=http://<RASPBERRY_PI_IP>:5000/video_feed

# ESP32 Configuration
ESP_IP=<ESP32_IP>

# IoT Automation
AUTO_OFF_DELAY=30

# Camera Configuration
CAMERA_FPS=30

# MongoDB Configuration
MONGO_URI=mongodb://localhost:27017
MONGO_DB=smart_classroom
```

Replace the IP placeholders with the actual IP addresses of your hardware devices.

### 4. MongoDB Setup

Start your MongoDB service and ensure it is accessible through the configured connection URI.

The application uses the database:

```text
smart_classroom
```

The MongoDB client initializes the required collections and indexes when a connection is established.

### 5. Frontend Setup

Open another terminal from the repository root.

Navigate to the frontend:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend:

```text
http://localhost:5173
```

---

## Running the Application

The following startup sequence assumes that the Raspberry Pi camera streaming service and ESP32 firmware have already been configured.

### Step 1: Start Raspberry Pi Camera Streaming

Connect the Raspberry Pi camera and start the camera streaming service on the Raspberry Pi.

The streaming service must expose:

```text
http://<RASPBERRY_PI_IP>:5000/video_feed
```

The camera streaming script is maintained separately and is not included in this repository.

Verify that the camera stream is accessible before starting the backend.

### Step 2: Start the Backend

Navigate to the backend directory:

```bash
cd backend
```

Activate the virtual environment.

Start the FastAPI application:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Backend:

```text
http://127.0.0.1:8000
```

Interactive API documentation:

```text
http://127.0.0.1:8000/docs
```

### Step 3: Start the Frontend

Navigate to the frontend directory:

```bash
cd frontend
```

Start the React development server:

```bash
npm run dev
```

Open:

```text
http://localhost:5173
```

**Important:** The frontend API service currently uses `http://127.0.0.1:8000` as its backend URL. If the frontend is accessed from another machine, update the API base URL accordingly.

### Step 4: Verify System Operation

1. Open the Smart Classroom Dashboard.
2. Check backend connectivity.
3. Verify camera availability.
4. Register students with their facial images.
5. Start a classroom session.
6. Allow the camera to detect registered students.
7. Verify attendance records.
8. Check live dashboard updates.
9. Test manual and automatic IoT controls.
10. Review session history and attendance reports.

---

## Frontend Modules

The frontend is built using React and provides a centralized interface for classroom management.

| Module | Purpose |
|---|---|
| Dashboard | Classroom statistics and live monitoring |
| Student Registration | Student profile and face enrollment management |
| Attendance | Attendance records and tracking |
| Settings | Application configuration |

Additional page components are present in the source tree for session management, analytics, history, and IoT control. Their availability through the frontend depends on the configured application routes.

### Real-Time Communication

The application uses WebSockets to exchange live events between the backend and frontend.

WebSocket endpoint:

```text
ws://127.0.0.1:8000/ws
```

The frontend uses a centralized WebSocket service and application context to manage live application state.

---

## Performance Optimizations

The backend incorporates several performance-oriented techniques:

- GPU-accelerated YOLOv8 inference.
- GPU-enabled face recognition configuration.
- Asynchronous background detection pipeline.
- Frame skipping to reduce unnecessary inference.
- Multi-person tracking.
- Background threading.
- Shared application state.
- WebSocket-based real-time updates.
- Indexed MongoDB collections.

---

## Future Enhancements

Potential improvements to the existing system include:

- Multi-camera classroom support.
- Advanced student attention analytics.
- Emotion recognition.
- Voice assistant integration.
- Mobile application.
- Cloud-based deployment.
- Automated email and SMS notifications.
- Role-based faculty and administrator access.
- Improved security and biometric-data protection.
- Historical classroom activity analytics.

---

## Troubleshooting

| Problem | Suggested Solution |
|---|---|
| Camera unavailable | Verify Raspberry Pi IP and streaming service |
| MongoDB connection failed | Check MongoDB service and connection URI |
| CUDA initialization error | Verify NVIDIA driver and CUDA compatibility |
| Face not recognized | Verify student registration and camera image quality |
| Frontend cannot connect | Check backend status and API base URL |
| ESP32 not responding | Verify ESP32 IP and hardware endpoint configuration |
| Attendance not updating | Verify session status and recognition pipeline |

---

## Security and Privacy

This project processes facial images and biometric embeddings. These are sensitive personal data and should be handled responsibly.

- Obtain appropriate consent before enrolling individuals.
- Do not publish real student facial images or biometric embeddings.
- Keep database credentials and hardware IP configurations out of public commits.
- Restrict access to attendance and student records.
- Configure CORS appropriately before deployment.
- Use authenticated communication and HTTPS in production.
- Avoid exposing classroom camera streams publicly.

---

## Applications

- Schools and educational institutions.
- Colleges and universities.
- Smart classrooms.
- Coaching institutes.
- Corporate training environments.

---

## Project Demonstration

**Smart Attendance System**

A demonstration video is available in the repository:

[Watch Smart Attendance System Demo](https://github.com/rohanbangar2509/ai-powered-smart-classroom/blob/main/Smart%20Attendance%20System.mp4)

**Hardware Setup**

- [Raspberry Pi Camera](https://github.com/rohanbangar2509/ai-powered-smart-classroom/blob/main/Rasp%20Pi%20cam.jpg)
- [Raspberry Pi Setup](https://github.com/rohanbangar2509/ai-powered-smart-classroom/blob/main/Raspberry%20Pi.jpg)
- [ESP32 and Light Automation](https://github.com/rohanbangar2509/ai-powered-smart-classroom/blob/main/ESP%20and%20light.jpeg)

---

## License

This project is licensed under the [MIT License](LICENSE).

You are free to use, modify, and distribute this project, subject to the terms and conditions of the MIT License.

---

**Developed as an AI-powered Smart Classroom project integrating Computer Vision, Deep Learning, Full-Stack Development, and Internet of Things (IoT).**
