# wifi-robot-car-esp8266

A **WiFi-based robot car** controlled using a custom **Android application**. This project demonstrates seamless hardware–software integration using **ESP8266 (NodeMCU)** and an **Android app built with MIT App Inventor**, enabling real-time control of motion parameters such as acceleration, braking, and steering over WiFi.

---

##  Project Overview

With the rapid growth of IoT and mobile robotics, this project bridges the gap between physical robotic systems and mobile applications. The robot connects to an Android phone via WiFi and responds to user commands in real time, offering improved flexibility and control range compared to traditional Bluetooth-based systems.

**Key features:**

* Wireless control via WiFi
* Android-based user interface
* Real-time motor control
* Modular and extensible design

---

##  Technologies Used

### Hardware

* NodeMCU **ESP8266**
* L298 Motor Driver
* DC Gear Motors
* Robot Car Chassis & Wheels
* 18650 Li-ion Batteries (2-cell holder)
* Breadboard & Jumper Wires
* BD139 NPN Transistor
* Resistors (1kΩ, 100Ω)
* LEDs (Red & White)

### Software

* **Arduino IDE** (ESP8266 programming)
* **MIT App Inventor** (Android app development)

---

##  System Architecture

1. Android app sends control commands over WiFi
2. ESP8266 receives commands via WiFi
3. Microcontroller processes commands
4. Motor driver controls the motors accordingly
5. Robot moves in desired direction

---

##  Circuit & Connections

* ESP8266 interfaces with the **L298 motor driver**
* Motor driver controls DC motors for movement
* Power supplied using 18650 Li-ion batteries
* LEDs used for status indication


---

##  Android Application

* Developed using **MIT App Inventor**
* Simple and intuitive UI
* Buttons/controls for:

  * Forward / Backward
  * Left / Right
  * Stop
* Real-time response over WiFi

---

##  How to Run the Project

### 1. Hardware Setup

* Assemble the robot chassis
* Connect motors to the L298 motor driver
* Interface motor driver with ESP8266
* Power the system using battery pack

### 2. ESP8266 Programming

* Open Arduino IDE
* Install ESP8266 board support
* Upload the provided firmware to NodeMCU

### 3. Android App Setup

* Import the MIT App Inventor project
* Build and install the APK on your Android phone
* Connect phone and ESP8266 to the same WiFi network

### 4. Control the Robot

* Launch the app
* Use on-screen controls to move the robot

---

##  Results

* Successful wireless control of robot car
* Stable WiFi communication
* Smooth motion control
* User-friendly Android interface

---

##  Future Improvements

* Obstacle avoidance using ultrasonic sensors
* Live sensor data display in app
* Camera module for video streaming
* Enhanced security & authentication
* Miniaturized PCB design

---

##  Contributors

* **Anik Paul** – Dept. of ETE, CUET
* **Maharab Hossain** – Dept. of ETE, CUET
* **Jisman Chowdhury** – Dept. of ETE, CUET

### Supervisor

* **Md. Farhad Hossain**
  Assistant Professor, Dept. of ETE, CUET


