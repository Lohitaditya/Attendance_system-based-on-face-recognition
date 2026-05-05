# Face Recognition Based Attendance System

## 📌 Overview

This project is a real-time face recognition-based attendance system built using Python, OpenCV, and the face_recognition library. It automates attendance marking by identifying individuals through webcam video feed and recording their presence in a CSV file.

---

## ⚙️ Features

* Real-time face detection and recognition
* Automatic attendance marking with timestamp
* Prevents duplicate entries
* Periodic reset of attendance data
* Automated email reporting of attendance
* Uses 128-dimensional facial encoding for accurate matching

---

## 🛠️ Tech Stack

* Python
* OpenCV
* face_recognition
* NumPy
* SMTP (Email automation)
* CSV (Data storage)

---

## 📂 Project Workflow

1. Load training images of known individuals
2. Convert faces into 128-dimensional encodings
3. Capture real-time video from webcam
4. Detect faces and generate encodings
5. Compare with known encodings
6. Mark attendance if match found
7. Send attendance report via email periodically
8. Reset attendance data

---

## 🔐 Security Note

Sensitive credentials have been removed and replaced with placeholders.

---

## ▶️ How to Run

```bash
pip install opencv-python face-recognition numpy
python MinorProject.py
```

---

## ⚠️ Limitations

* Sensitive to lighting conditions
* Accuracy decreases with similar faces
* Requires clear frontal images

---

## 🚀 Future Improvements

* Use deep learning models (CNN) for better accuracy
* Store data in database instead of CSV
* Add GUI interface
* Improve performance for large datasets
