🚗 Smart Anti-Sleep Driving Alert System

An ESP32-Based Driver Safety Monitoring Project

📌 About the Project

The Smart Anti-Sleep Driving Alert System is an electronics-based safety project designed to help reduce accidents caused by driver drowsiness and lack of attention.

The system uses an ESP32 microcontroller along with three sensors to monitor the driver's condition. It checks eye blinking, head movement and heart rate to identify possible signs of sleepiness or unusual conditions.

The main goal of this project is to make driving safer by providing alerts when signs of drowsiness are detected.

🎯 Objectives

- To detect signs of driver sleepiness.
- To monitor eye blinking and eye closure.
- To detect unusual head movements and tilting.
- To monitor the driver's heart rate.
- To provide alerts when suspicious conditions are detected.
- To develop a low-cost driver safety monitoring system.

⚙️ Components Used

Component| Purpose
ESP32| Main microcontroller
Eye Blink Sensor| Detects eye blinking and closure
MPU6050| Monitors head movement and tilt
Heart Rate Sensor| Measures heart rate
Buzzer| Provides warning alerts
LEDs| Visual indication
Jumper Wires| Circuit connections
Breadboard| Circuit assembly

🔍 Working Principle

The system works through three main monitoring sections:

1. Eye Blink Detection

The eye blink sensor monitors the driver's eye activity. If the eyes remain closed for an unusually long time, the system can identify a possible sign of drowsiness.

2. Head Movement Detection

The MPU6050 sensor detects changes in head position and movement. It helps identify unusual head tilting that may indicate sleepiness.

3. Heart Rate Monitoring

The heart rate sensor measures the driver's pulse rate. The ESP32 receives the sensor readings and can be programmed to identify values outside the selected limits.

🧠 Role of ESP32

The ESP32 acts as the main controller of the project.

- Receives readings from all three sensors.
- Processes the sensor information.
- Checks the programmed conditions.
- Controls the alert system.
- Supports Wi-Fi connectivity for future monitoring features.

⭐ Key Features

- Eye blink monitoring.
- Head tilt detection.
- Heart rate monitoring.
- ESP32-based sensor integration.
- Driver warning system.
- Low-cost prototype design.
- Scope for future wireless monitoring.

🛠️ Technologies Used

- C++ (Arduino Programming)
- Arduino IDE
- ESP32
- Embedded Systems
- Sensor Integration
- Wi-Fi Technology

🔌 Circuit and Connections

The sensors are connected to the ESP32 using the required GPIO and communication pins.

The exact pin connections and circuit diagram will be added to this repository.

💻 Installation and Setup

1. Install Arduino IDE on your computer.
2. Install the ESP32 board package.
3. Connect the ESP32 to your computer.
4. Connect the sensors according to the circuit diagram.
5. Open the project ".ino" file in Arduino IDE.
6. Select the correct ESP32 board and port.
7. Upload the program to the ESP32.
8. Test the sensors and alert system.

🚀 Future Improvements

- Wireless monitoring through a web dashboard.
- Storing driver monitoring data.
- Sending emergency notifications.
- Improving drowsiness detection accuracy.
- Adding GPS-based location tracking.
- Developing a mobile application for monitoring.

⚠️ Disclaimer

This project is an educational prototype developed for learning and demonstration purposes. It is not a certified vehicle safety system and should not be relied upon as the only method of preventing driving accidents.

👨‍💻 Project Details

Project Name: Smart Anti-Sleep Driving Alert System

Platform: ESP32

Development Tool: Arduino IDE

Project Type: Embedded Systems / IoT

Developed By: B.Tech CSE Student Team

📚 Learning Outcomes

Through this project, we learned about:

- ESP32 programming.
- Working with different sensors.
- Hardware connections and circuit building.
- Reading and processing sensor data.
- Basic embedded system development.
- Testing and troubleshooting hardware projects.

---

⭐ If you find this project interesting, feel free to explore the repository!
