# 🚨 VisionSentinel – Real-Time Suspicious Object Detection System

An **AI-powered**, **privacy-first**, and **web-based** surveillance solution for **exam proctoring**, **public safety**, and **human-centric monitoring**.

Built from scratch during **HackOrbit 2025** – MITS Gwalior  
Team: **AIvengers**  
Duration: 36 Hours | Repo: [ProctoVision](https://github.com/Anikesh0001/ProctoVision)

---

## 📌 Problem Statement

Manual proctoring and surveillance methods are inefficient, error-prone, and difficult to scale. In critical environments like **online exams**, **corporate interviews**, or **secure zones**, the need for **real-time, automated suspicious object detection** has never been more urgent.

---

## 🎯 Our Solution: VisionSentinel

A **Real-Time Object Detection** system that runs entirely in the browser using **Edge AI** with no data ever leaving the user's device. It detects predefined **suspicious objects** (e.g., phones, books, notes) and triggers instant **alerts**, while also logging each event for audit or review.

---

## ✨ Key Features

- ✅ **Real-Time Detection** using YOLO (via TensorFlow.js)
- 🔒 **Privacy-first**: 100% in-browser, no cloud upload
- 🔊 **Audio/Visual Alerts** for suspicious activity
- ⚙️ **Customizable Detection** (sensitivity & object classes)
- 📄 **Event Logging** with timestamps + export
- 📚 **YOLO Architecture Visualizer** for educational value

---

## 🧠 Tech Stack

| Layer       | Tools Used                     |
| ----------- | ------------------------------ |
| Frontend    | React, Vite, TailwindCSS       |
| AI Engine   | TensorFlow.js, COCO-SSD, YOLO  |
| UI Features | Canvas API, HTML5, Audio API   |
| Dev Tools   | Git, VS Code, draw.io, Netlify |

---

## 🛠️ Project Structure

```
src/
├── App.tsx
├── main.tsx
├── index.css
├── components/
│   ├── RealTimeDetection.tsx
│   ├── DetectionLogs.tsx
│   ├── DetectionSettings.tsx
│   ├── AlertBanner.tsx
│   ├── YOLOArchitecture.tsx
│   ├── ConceptsOverview.tsx
│   └── BoundingBoxDemo.tsx
```

---

## 🧪 How It Works

1. 📷 Access webcam using HTML5 API
2. 🧠 Load TensorFlow.js COCO-SSD model in-browser
3. 🎯 Detect suspicious object classes in real time
4. 🔊 Play audio + show alert banner if matched
5. 📄 Save event to log with timestamp + confidence

---

## 🧭 Checkpoint-wise Hackathon Progress

| Checkpoint | Milestone Achieved                     |
| ---------- | -------------------------------------- |
| ✅ CP1     | Project idea, repo initialized         |
| ✅ CP2     | UI base created (React + Tailwind)     |
| ✅ CP3     | Webcam feed + canvas overlay setup     |
| ✅ CP4     | YOLO model loaded, boxes drawn         |
| ✅ CP5     | Alert banner + audio alerts integrated |
| ✅ CP6     | Detection logs system implemented      |
| ✅ CP7     | YOLO explainer UI modules built        |
| ✅ CP8     | Export logs feature + filtering added  |
| ✅ CP9     | Final demo ready + PPT pitch completed |

---

## 📸 Demo Screenshots

> Add screenshots to `repo/images` folder:

- Live webcam detection
- Suspicious object alert banner
- Detection logs interface
- YOLO visualizer modules

---

## 🚀 Future Scope

- Integrate **YOLOv8** + **WebGPU acceleration**
- Add **Twilio/Slack alerts** for remote proctoring
- Enable **Firebase-based log dashboards**
- Convert into a **Progressive Web App (PWA)**
- Train custom models using **Roboflow**

---

## 📦 Installation Guide

```bash
git clone https://github.com/Anikesh0001/ProctoVision.git
cd ProctoVision
npm install
npm run dev
```

> Open `http://localhost:5173` in Chrome (camera permission required)

---

## 👥 Team AIvengers – HackOrbit 2025

- 👨‍💻 Anikesh Kumar – Full Stack & AI Developer
- 👩‍💻 Aishwarya G M – UI/UX & Testing Engineer

---

## 📃 License

This project was developed during HackOrbit 2025 and is open for non-commercial, educational use only.

---

## 📬 Contact

- Anikesh: anikesh@example.com
- Aishwarya: aishwarya@example.com
- GitHub: https://github.com/Anikesh0001/ProctoVision
