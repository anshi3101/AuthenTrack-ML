# AuthenTrack
# 🔐 AuthenTrack – Face Verification Attendance System

## 📌 Problem

Students miss lectures due to events and later claim attendance for those classes, which can lead to misuse.

## 💡 Solution

AuthenTrack is an AI-based system that marks attendance only for genuine students through facial verification.

## ⚙️ How It Works

1. The student uploads a passport-size photograph during event registration.
2. After the event, the student fills out the attendance form.
3. The system captures a live photograph.
4. The DeepFace model compares both images to verify the student's identity.
5. If similarity score ≥ 70% → Verified
6. If similarity score < 70% → Unverified

## 🧠 Tech Stack

* Python
* OpenCV
* DeepFace
* Flask

## 🚀 How to Run

```bash
git clone https://github.com/your-username/AuthenTrack.git
cd AuthenTrack
pip install -r requirements.txt
python app.py
```

## 📊 Features

* Face verification based attendance
* Anti-cheating system
* Automated validation

## 🔮 Future Improvements

* Real-time face detection
* Mobile app integration
* Cloud deployment

