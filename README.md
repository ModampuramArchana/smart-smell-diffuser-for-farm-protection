
# 🌱 Smart Smell Diffuser for Farm Protection

### AI-Powered Animal Detection and Automated Farm Protection System

**Detect • Respond • Protect**

---

## 📌 Overview

The Smart Smell Diffuser for Farm Protection is an intelligent, camera-based system designed to protect agricultural fields from animal intrusion.

It uses YOLOv8n for animal detection and Raspberry Pi for processing and controlling relay-based mist units. When an animal is detected, the corresponding mist unit is activated to release repellent and deter animal intrusion.

## 🎯 Objectives

- Detect animals using a camera-based vision system.
- Identify animals using YOLOv8n.
- Process detection results using Raspberry Pi.
- Control multiple mist units through relay modules.
- Automate the farm protection process.

## 🛠️ Technologies Used

- Python
- YOLOv8n
- Raspberry Pi
- Computer Vision
- GPIO
- Relay Modules
- Camera Module
- Mist Makers

## 🏗️ System Architecture

```text
       CAMERA
          |
          v
       YOLOv8n
          |
          v
     RASPBERRY PI
          |
          v
     GPIO CONTROL
          |
          v
     RELAY MODULE
          |
          v
      MIST UNITS
          |
          v
  AUTOMATED RESPONSE
```

## ⚙️ Working Principle

1. Camera captures the live farm environment.
2. YOLOv8n analyzes the captured frames.
3. Raspberry Pi processes the detection results.
4. GPIO signals activate the required relay.
5. The corresponding mist unit is activated.
6. Repellent is released to deter animal intrusion.

## 🐾 Animal-Specific Detection

| Animal | Relay | Mist Unit |
|---|---|---|
| Dog | Relay 1 | Mist 1 |
| Cat | Relay 2 | Mist 2 |
| Cow | Relay 3 | Mist 3 |

## 🧪 Implementation & Testing

- Raspberry Pi setup and GPIO configuration.
- Camera integration and testing.
- YOLOv8n object detection testing.
- GPIO output verification.
- Relay switching testing.
- Mist activation testing.

## 📊 Results

- Camera-based animal detection demonstrated.
- Raspberry Pi processing integrated.
- Relay switching demonstrated.
- Mist activation integrated with the control system.

## ⭐ Key Features

- AI-based animal detection.
- Automated farm protection.
- Individual mist output control.
- Reduced manual monitoring.
- Embedded hardware integration.

## 🚀 Future Scope

- Improve detection accuracy.
- Integrate solar-powered operation.
- Expand coverage for larger farms.
- Support additional animal classes.
- Add IoT-based monitoring and mobile notifications.

## 📄 Project Presentation

[View Complete Project Presentation](file:///C:/Users/ASUS%20ROG/Documents/SMART%20SMELL%20DIFFUSER%20FOR%20FARM%20PROTECTION.pdf)

---

## 💡 Conclusion

This project demonstrates the integration of Artificial Intelligence, Computer Vision, and Embedded Systems to develop an automated farm protection solution.

By combining YOLOv8n, Raspberry Pi, GPIO control, relay modules, and mist units, the system provides an intelligent approach to detecting and responding to animal intrusion.

---

<p align="center">
  🌿 **Smart Technology for Safer Farms** 🌿

  **DETECT • RESPOND • PROTECT**
</p>
