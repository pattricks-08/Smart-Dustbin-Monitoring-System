# 🗑️ Smart Dustbin Monitoring System

An IoT-based smart waste management system that automatically opens a dustbin lid, monitors garbage levels in real time, and updates the status to a cloud database through Wi-Fi. The system includes a web dashboard for remote monitoring, helping improve waste collection efficiency.

---

## 📖 Overview

Traditional waste collection methods often rely on fixed schedules, which can lead to overflowing bins or unnecessary collection trips. This project addresses that problem by continuously monitoring the fill level of a dustbin and publishing the data to Firebase, allowing the bin status to be viewed remotely through a web dashboard.

The system is built around the **ESP8266 (NodeMCU)** and integrates multiple sensors for automation and monitoring.

---

## ✨ Features

- 🗑️ Automatic lid opening using an IR sensor
- 📏 Real-time garbage level measurement using an ultrasonic sensor
- ☁️ Cloud connectivity using Firebase Realtime Database
- 📊 Web dashboard for monitoring dustbin status
- 📶 Wi-Fi enabled IoT system
- 🚦 Automatic full-bin detection
- ⚡ Low-cost embedded solution

---

## 🛠️ Hardware Components

| Component | Purpose |
|-----------|---------|
| ESP8266 (NodeMCU) | Main controller |
| HC-SR04 Ultrasonic Sensor | Measures garbage level |
| IR Sensor | Detects user presence |
| Servo Motor | Opens and closes the lid |
| Wi-Fi | Cloud communication |
| Power Supply | System power |

---

## 💻 Software & Technologies

- Arduino IDE
- ESP8266 Arduino Core
- Firebase Realtime Database
- HTML
- CSS
- JavaScript
- Git & GitHub

---

## 🏗️ System Architecture

```
                 User
                   │
                   ▼
              IR Sensor
                   │
                   ▼
          ESP8266 (NodeMCU)
          │              │
          │              ├──────── Servo Motor
          │
          ├──────── Ultrasonic Sensor
          │
          ▼
      Wi-Fi Network
          │
          ▼
 Firebase Realtime Database
          │
          ▼
     Web Dashboard
```

---

## ⚙️ Working Principle

1. The IR sensor detects a user approaching the dustbin.
2. The ESP8266 rotates the servo motor to automatically open the lid.
3. After the lid closes, the ultrasonic sensor measures the garbage level.
4. The measured distance is converted into a fill percentage.
5. The ESP8266 uploads the garbage level and dustbin status to Firebase.
6. The dashboard displays the latest information in real time.

---

## 📁 Repository Structure

```
Smart-Dustbin-Monitoring-System/
│
├── Arduino_Code/
│   └── Arduino_Code.ino
│
├── Dashboard/
│   └── index.html
│
├── Documents/
│   ├── IEEE_Report.pdf
│   └── Project_Report.pdf
│
├── Images/
│   ├── Prototype.png
│   ├── Dashboard.png
│   └── Circuit.png
│
├── README.md
├── LICENSE
└── .gitignore
```

---

## 📸 Project Images

### Prototype

> Add an image of the hardware setup here.

```markdown
![Prototype](Images/Prototype.png)
```

### Dashboard

> Add a screenshot of the web dashboard.

```markdown
![Dashboard](Images/Dashboard.png)
```

---

## 🚀 Future Improvements

- Mobile application for monitoring
- GPS-based dustbin location tracking
- Route optimization for waste collection vehicles
- Email/SMS notifications when bins are full
- Solar-powered outdoor deployment
- Multiple dustbin monitoring using a single dashboard

---

## 👨‍💻 Author

**Pratik Vathare**

Embedded Systems | IoT | Firmware Development

- GitHub: https://github.com/pratik-095

---

## 📄 License

This project is licensed under the MIT License.
