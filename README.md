# Smart Shop Crowd Monitoring & Alert System

## Overview

Smart Shop Crowd Monitoring & Alert System is an AI-powered computer vision project that monitors customer footfall in real time using CCTV cameras. The system detects and counts people inside a shop and sends instant alerts when the crowd exceeds a predefined threshold.

This project was developed to help shop owners monitor customer activity, identify peak business hours, and improve staff management without constantly watching CCTV feeds.

---

## Problem Statement

During busy hours, it becomes difficult for shop owners to continuously monitor customer traffic. This project provides an automated solution that tracks crowd levels and notifies the owner whenever the number of customers becomes unusually high.

---

## Features

* Real-time person detection using YOLOv8
* Live customer count display
* Automatic crowd threshold monitoring
* Instant Telegram alerts
* Adjustable crowd limit settings
* Alert cooldown mechanism to prevent spam notifications
* Support for USB cameras and IP/RTSP CCTV streams
* Lightweight and easy to deploy

---

## Tech Stack

| Technology           | Purpose              |
| -------------------- | -------------------- |
| YOLOv8 (Ultralytics) | Person Detection     |
| OpenCV               | Video Processing     |
| Python               | Application Logic    |
| Telegram Bot API     | Mobile Notifications |
| NumPy                | Frame Processing     |

---

## How It Works

1. Video feed is captured from CCTV or webcam.
2. YOLOv8 detects people in each frame.
3. The system calculates the total crowd count.
4. Current count is displayed on screen.
5. If the count exceeds the configured threshold, a Telegram alert is sent.
6. A cooldown period prevents duplicate alerts.

---

## Applications

* Retail Shops
* Supermarkets
* Medical Stores
* Service Centers
* Cyber Cafes
* Small Businesses
* Waiting Areas

---

## Installation

```bash
git clone https://github.com/YOUR_USERNAME/Smart-Shop-Crowd-Monitoring.git

cd Smart-Shop-Crowd-Monitoring

pip install -r requirements.txt

python detect.py
```

---

## Sample Alert

Crowd Alert!

Current Crowd Count: 11

The crowd threshold has been exceeded. Immediate attention may be required.

---

## Future Enhancements

* Customer entry/exit analytics
* Daily and monthly footfall reports
* Crowd trend visualization dashboard
* Theft and suspicious activity detection
* Multi-camera support
* Cloud-based monitoring system

---

## Author

Mohammed Asif Kupe

B.E. Computer Science & Engineering (Data Science)

M.G.M.'s College of Engineering & Technology, Navi Mumbai

GitHub: mohdkupe07
