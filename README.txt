FACE ATTENDANCE SYSTEM WITH LIVENESS DETECTION

A real-time Face Recognition–based Attendance System implemented using Python, OpenCV, and MediaPipe.
The system records attendance automatically after verifying identity and liveness (blink detection)
using a webcam.

--------------------------------------------------
FEATURES
--------------------------------------------------
- Face registration using webcam images
- Face recognition using pretrained face embeddings
- Automatic attendance logging (Punch In / Punch Out)
- Blink-based liveness detection to prevent photo spoofing
- CSV-based attendance storage
- Real-time performance using local webcam

--------------------------------------------------
TECH STACK
--------------------------------------------------
- Python 3
- OpenCV – Camera access & visualization
- face_recognition (dlib) – Face embeddings & matching
- MediaPipe – Facial landmarks & blink detection
- NumPy – Numerical computations

--------------------------------------------------
PROJECT STRUCTURE
--------------------------------------------------
face-attendance-system/
│
├── face_attendance_system.py
├── attendance_utils.py
├── requirements.txt
├── README.txt
│
└── face_attendance/
    └── data/
        ├── known_faces/
        │   ├── Person1/
        │   │   ├── 1.jpg
        │   │   └── ...
        │   └── Person2/
        │       └── ...
        └── attendance.csv

--------------------------------------------------
INSTALLATION & SETUP
--------------------------------------------------
1. Clone the repository
   git clone <your-github-repo-url>
   cd face-attendance-system

2. Create virtual environment (recommended)
   python -m venv venv
   venv\Scripts\activate   (Windows)

3. Install dependencies
   pip install -r requirements.txt

--------------------------------------------------
HOW TO RUN
--------------------------------------------------
python face_attendance_system.py

Runtime Behavior:
- Webcam opens
- Registered faces are identified
- User must blink to mark attendance
- Attendance is recorded in attendance.csv

--------------------------------------------------
WORKING PRINCIPLE
--------------------------------------------------
Face Recognition:
- Each registered face is converted into a 128-dimensional embedding
- Live face embeddings are compared using Euclidean distance
- A threshold decides known vs unknown identity

Attendance Logic:
- One record per person per day
- First recognition → Punch In
- Second recognition → Punch Out
- Stored in a CSV file

Liveness Detection:
- Eye Aspect Ratio (EAR) is computed using facial landmarks
- A blink is required to mark attendance
- Prevents static image spoofing

--------------------------------------------------
EXPECTED ACCURACY
--------------------------------------------------
- 85–95% in good lighting conditions
- Accuracy may reduce due to poor lighting, occlusion, or extreme head angles

--------------------------------------------------
LIMITATIONS
--------------------------------------------------
- Does not prevent video replay attacks
- Blink detection may fail in low light
- Requires local execution due to webcam dependency

--------------------------------------------------
NOTES
--------------------------------------------------
- Prototyped using Google Colab
- Final implementation tested in VS Code
- Code is kept simple for academic demonstration

--------------------------------------------------
AUTHOR
--------------------------------------------------
Name: Your Name
Branch: B.Tech Computer Science Engineering
Project Type: Academic / Mini Project
