# 🚗 Vehicle Accident Alert System

A smart embedded system designed to provide immediate emergency assistance during vehicle accidents or emergencies. The system uses an ESP32 microcontroller, GPS module, and LTE communication module to send the vehicle's live location via SMS to predefined emergency contacts with a single press of a panic button.

---

## 📌 Project Overview

The Vehicle Accident Alert System is a low-cost embedded solution that helps users quickly notify emergency contacts during accidents, medical emergencies, vehicle breakdowns, or security threats.

When the emergency button is pressed:

- 📍 Retrieves the current GPS coordinates
- 📨 Sends an SMS containing a Google Maps location link
- 🔔 Provides buzzer and LED confirmation
- 🚗 Operates independently without requiring a smartphone

---

## ✨ Features

- One-touch emergency SOS button
- Real-time GPS location tracking
- SMS alerts through LTE module
- Google Maps location sharing
- LED and buzzer status indication
- Low power consumption
- Standalone embedded system
- Expandable for automatic accident detection

---

## 🛠 Hardware Components

| Component | Purpose |
|-----------|----------|
| ESP32 Dev Board | Main controller |
| NEO-6M GPS Module | Location tracking |
| A7670 LTE Module | SMS communication |
| Emergency Push Button | SOS trigger |
| LM2596 Voltage Regulator | 12V to 5V conversion |
| MIC29302 Regulator | LTE module power supply |
| LED | Status indication |
| Buzzer | Audio feedback |
| Vehicle Battery (12V) | Power source |

---

## 💻 Software Requirements

- Arduino IDE 2.0 or PlatformIO
- ESP32 Board Package
- TinyGPS++ Library
- HardwareSerial Library

---

## 📂 Project Structure

```
Vehicle-Accident-Alert-System/
│
├── README.md
├── code/
│   └── accident_alert.ino
├── circuit/
│   └── Circuit_Diagram.png
├── images/
│   ├── BlockDiagram.png
│   └── Prototype.jpg
├── report/
│   └── Project_Report.pdf
└── libraries/
```

---

## ⚙ Working Principle

1. System powers ON.
2. ESP32 waits for the emergency button press.
3. GPS module acquires the current location.
4. ESP32 formats the Google Maps link.
5. LTE module sends an SMS to predefined contacts.
6. LED and buzzer confirm successful transmission.

---

## 📡 Communication Flow

```
Emergency Button
        │
        ▼
      ESP32
   ┌────┴────┐
   ▼         ▼
GPS Module  LTE Module
   │         │
   ▼         ▼
Location   Send SMS
      │
      ▼
Emergency Contacts
```

---

## 📱 Example SMS

```
SOS!

Vehicle emergency detected.

Location:
https://www.google.com/maps?q=17.3850,78.4867

Please reach immediately.
```

---

## 🚀 Installation

1. Clone this repository

```
git clone https://github.com/yourusername/Vehicle-Accident-Alert-System.git
```

2. Open the Arduino project.

3. Install required libraries.

4. Configure:
   - Emergency phone numbers
   - SIM card
   - GPS module

5. Upload the code to ESP32.

6. Connect all hardware.

7. Test the emergency button.

---

## 🧪 Testing

The system was tested under:

- Open sky
- Urban environment
- Underground parking
- LTE network failure
- Power cycling
- Multiple button presses

---

## 📊 Performance

| Parameter | Result |
|-----------|--------|
| GPS Fix Time | 22–41 seconds |
| SMS Success Rate | 90–100% |
| GPS Accuracy | 3–8 meters |
| Standby Current | 12 mA |
| Active Current | 600–700 mA |

---

## 💰 Estimated Cost

| Component | Cost |
|-----------|------|
| ESP32 | $12 |
| GPS Module | $15 |
| LTE Module | $30 |
| Other Components | $34.5 |
| **Total** | **≈ $91.5** |

---

## 🔮 Future Enhancements

- Automatic accident detection using ADXL345
- OLED status display
- Voice call support
- Cloud dashboard integration
- CAN Bus integration
- Battery backup
- Mobile application
- MQTT support

---

## 📷 Block Diagram

```
12V Battery
      │
      ▼
Voltage Regulator
      │
      ▼
     ESP32
 ┌────┼─────┐
 ▼          ▼
GPS       LTE Module
 │          │
 ▼          ▼
Location   SMS Alert
      │
      ▼
Emergency Contacts
```

---

## 📖 Applications

- Personal vehicle safety
- Fleet management
- Taxi services
- Women's safety
- Medical emergencies
- Remote area travel
- Elderly assistance

---

## 👨‍💻 Team Members

- Vamshi
- **Surendra**
- Rohit
- Naga Vamshi
- Vamshi Krishna

Guide:
**Mr. Abishek Shrivastava**

Department of Electronics and Communication Engineering

Koneru Lakshmaiah Education Foundation, Hyderabad

---

## 📚 References

- ESP32 Documentation
- TinyGPS++ Library
- NEO-6M Datasheet
- A7670 LTE Module Datasheet
- Arduino Documentation

---

## 📄 License

This project is developed for academic and educational purposes.

---

## ⭐ Acknowledgement

We sincerely thank our guide, the Department of Electronics and Communication Engineering, and Koneru Lakshmaiah Education Foundation for their guidance and support in successfully completing this project.# VEHICLE-ACCIDENT-ALERT-SYSTEM
