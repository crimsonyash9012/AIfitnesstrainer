# 🏋️ Fitness Trainer with AI Pose Estimation

An AI-powered web application that tracks your exercises using computer vision and provides real-time form feedback with scoring.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Flask](https://img.shields.io/badge/Flask-2.0+-green.svg)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Pose-orange.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

---

## 🏗️ System Architecture

```text
┌─────────────────────────────────────────────────────────────────────┐
│                        FRONTEND (Web UI)                             │
│         index.html ← video stream (MJPEG) ← form feedback            │
└────────────────────────────────┬────────────────────────────────────┘
                                 │ HTTP/WebSocket
┌────────────────────────────────▼────────────────────────────────────┐
│                         BACKEND (Flask)                              │
│                            app.py                                    │
│   • Video capture & streaming                                        │
│   • REST API endpoints                                               │
│   • Session management                                               │
└────────────────────────────────┬────────────────────────────────────┘
                                 │
┌────────────────────────────────▼────────────────────────────────────┐
│                      EXERCISE ENGINE                                 │
│  ┌────────────────┐  ┌────────────────┐  ┌────────────────┐         │
│  │  BaseExercise  │  │    Loader      │  │     Engine     │         │
│  │   (FSM Core)   │  │  (YAML→Obj)    │  │   (Wrapper)    │         │
│  │                │  │                │  │                │         │
│  │ • State Machine│  │ • Parse YAML   │  │ • process_frame│         │
│  │ • Rep Counter  │  │ • Validate     │  │ • draw_overlay │         │
│  │ • Form Score   │  │ • Create Obj   │  │ • draw_score   │         │
│  │ • Feedback     │  │                │  │                │         │
│  └────────────────┘  └────────────────┘  └────────────────┘         │
│         ▲                                                            │
│         │ inheritance                                                │
│  ┌──────┴───────┐  ┌────────────────┐                               │
│  │  Bilateral   │  │   Duration     │                               │
│  │  Exercise    │  │   Exercise     │                               │
│  │ (L/R sides)  │  │ (time-based)   │                               │
│  └──────────────┘  └────────────────┘                               │
└────────────────────────────────┬────────────────────────────────────┘
                                 │ loads
┌────────────────────────────────▼────────────────────────────────────┐
│                    YAML DEFINITIONS (18 exercises)                   │
│  squat.yaml │ push_up.yaml │ plank.yaml │ deadlift.yaml │ ...       │
│                                                                      │
│  Each YAML contains:                                                 │
│  • Angle definitions (landmarks, ranges)                             │
│  • State machine (states, transitions, conditions)                   │
│  • Counter rules (when to count a rep)                               │
│  • Form feedback rules (warnings, priorities)                        │
│  • Tempo guidance (up/down/hold timing)                              │
│  • Visualization config (colors, highlighted joints)                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Technologies

- **Flask** - Web framework
- **OpenCV** - Computer vision & video processing
- **MediaPipe** - Google's pose estimation model
- **imageio-ffmpeg** - H.264 video encoding for browser compatibility
- **PyYAML** - Exercise definition parsing
- **Chart.js** - Interactive charts for dashboard
- **HTML/CSS/JS** - Modern responsive frontend
