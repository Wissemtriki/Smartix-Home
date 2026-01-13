# 🏠 Smartix Home

Smartix Home is a **smart home automation system** that combines **Altium Designer**, **ESP8266**, **PZEM004T**, a **Flutter mobile application**, and a **Firebase backend** to provide intelligent monitoring and control of household electrical devices.

The system enables users to remotely manage home appliances while monitoring real-time energy consumption, offering a reliable and scalable IoT-based solution for modern smart homes.

---

## 🔧 System Overview
The hardware architecture is built around the **ESP8266 microcontroller**, which provides Wi-Fi connectivity and real-time communication with the cloud.  
The **PZEM004T power monitoring module** is used to measure voltage, current, power, and energy consumption for connected devices.

All electronic boards were **designed in Altium Designer**, ensuring electrical reliability, clean routing, and manufacturability.

The **Flutter mobile application** serves as the main user interface, while **Firebase** handles real-time data synchronization, authentication, and cloud storage.

---

## 🛠️ Technologies Used
- ESP8266 (ESP8266-V12 / ESP8266-V7)
- PZEM004T Energy Monitoring Module
- Altium Designer (Schematic & PCB Layout)
- Flutter (Mobile Application)
- Firebase Realtime Database
- Arduino IDE

---

## ⚡ Key Features
- Real-time energy monitoring
- Remote device control
- Secure cloud-based data synchronization
- Custom-designed PCB boards
- Cross-platform Flutter mobile app
- Scalable IoT architecture

---

## 📐 Altium Design

### Smart Controller Board
#### Schematic
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160630.png" width="1000"/>

#### PCB 3D View
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160015.png" width="1000"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160211.png" width="1000"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160114.png" width="1000"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/WhatsApp%20Image%202026-01-13%20at%2016.25.27hjyohjiol.jpeg" width="1000"/>

---

### Smart Energy Board
#### Schematic
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160401.png" width="1000"/>

#### PCB 3D View
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160318.png" width="1000"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160334.png" width="1000"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/Capture%20d'écran%202026-01-13%20160342.png" width="1000"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/WhatsApp%20Image%202026-01-13%20at%2016.17.24sdfsdf.jpeg" width="1000"/>

---

## 🔌 Embedded System
- Source code located in `EmbeddedSource`
- Uses ESP8266 with PZEM004T
- Programmed using Arduino IDE
- Required ESP8266 board package and libraries must be installed

---

## 📱 Mobile Application
The Smartix Home mobile app allows users to:
- Control smart devices remotely
- Monitor real-time energy consumption
- Visualize power usage with charts
- Manage rooms and favorite devices

### Features
- Fully developed using Flutter
- Firebase backend integration
- Designed for educational and real-world IoT applications

### APK Download
[Download Android APK](https://github.com/Wissemtriki/Smartix-Home/blob/main/InstallAPK/Smart%20Connect.apk)

---

## 📸 App Screenshots

### Intro & Login
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot1.png" width="400"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot2.png" width="400"/>

### Home Screen
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot3.png" width="400"/>

### Favorite Devices
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot4.png" width="400"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot5.png" width="400"/>

### Rooms
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot6.png" width="400"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot7.png" width="400"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot8.png" width="400"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot9.png" width="400"/>

### Power Monitoring
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot10.png" width="400"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/screenshot11.png" width="400"/>

---

## 🎥 Project Videos
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/WhatsApp%20Video%202026-01-13%20at%2016.25.27.mp4" width="1000"/>
<img src="https://github.com/Wissemtriki/Smartix-Home/blob/main/Images%20and%20Videos/WhatsApp%20Video%202026-01-13%20at%2016.25.29.mp4" width="1000"/>

---

## 📋 Prerequisites (Flutter)
- simple_animations
- supercharged
- toast
- fl_chart
- xlive_switch
- firebase_core
- firebase_database
- intl
- loading_animations
- flutter_launcher_icons

---

## 📱 Android Support
- Android 5.0 and above

---

## 👤 Author
**Wissem Triki**  
Electrical & Embedded Systems Engineer  
IoT • PCB Design • Embedded Systems • Mobile Development

---

## 📜 License
This project is shared for educational and development purposes.

